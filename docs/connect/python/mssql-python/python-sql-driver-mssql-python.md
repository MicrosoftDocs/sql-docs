---
title: Microsoft Python Driver for SQL Server - mssql-python
description: mssql-python is Microsoft's Python driver for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: sumitsar, spaitandi
ms.date: 12/17/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: get-started
ms.custom:
  - ignite-2025
ai-usage: ai-assisted
---

# Microsoft Python Driver for SQL Server - mssql-python

`mssql-python` is Microsoft's Python driver for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. It uses Direct Database Connectivity (DDBC), so you can connect without installing an external driver manager. The driver supports Python 3.11 or later and complies with the [Python Database API Specification 2.0](https://peps.python.org/pep-0249/) while adding Python-friendly improvements for day-to-day development.

## Choose your starting point

- To connect to SQL Server, Azure SQL Database, or SQL database in Microsoft Fabric and run your first query, start with [Quickstart: Connect with the mssql-python driver](python-sql-driver-mssql-python-quickstart.md).
- To create a local SQL Server container, start with [Container and local development](container-local-development.md).
- To connect to Azure SQL with passwordless authentication, start with [Microsoft Entra authentication](entra-authentication.md) and [Connection strings](connection-strings.md).
- To explore data interactively, start with [Connect from a Jupyter Notebook](python-sql-driver-mssql-python-connect-jupyter-notebook.md) or [Rapid prototyping](python-sql-driver-mssql-python-rapid-prototyping-quickstart.md).
- To move large volumes of data efficiently, go to [Bulk copy operations](bulk-copy.md) or the [Bulk copy quickstart](python-sql-driver-mssql-python-bulk-copy-quickstart.md).
- To migrate from another driver, go to [Migrate from pyodbc](migrate-from-pyodbc.md), [Migrate from pymssql](migrate-from-pymssql.md), [Migrate from SQLite](migrate-from-sqlite.md), or [Migrate from PostgreSQL](migrate-from-postgresql.md).

## Production baseline for Azure SQL

This sample connects to Azure SQL with managed identity and Tabular Data Stream (TDS) 8.0 encryption. It reads connection settings from environment variables and sets separate login and query timeouts. Each retry calls `connect()` again instead of reusing a failed connection object. Context managers release the connection and cursor after each attempt.

Use this helper only for idempotent read queries that are safe to repeat. Don't use it to replay individual writes or partially completed transactions.

The `ConnectRetryCount` and `ConnectRetryInterval` keywords in the connection string enable SQL Server *idle connection resiliency*: the driver transparently reconnects a dropped idle connection. That's distinct from the application-level retry in this sample, which retries a *query* that fails with a transient error such as a deadlock or query timeout. The two are complementary, so keep both.

The Azure error check uses the engine error number in the exception's `native_error` attribute. When `native_error` isn't set, it falls back to the message text: it matches the standard English error 40501 message even when the diagnostic omits the error number, and checks `ddbc_error` for known numbers. The text fallback is best-effort: localized or differently formatted messages might not match. For more information, see [Transient connection errors](retry-logic.md#azure-sql-specific-handling).

```python
import logging
import os
import re
import time

import mssql_python

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger("app")

TRANSIENT_DRIVER_ERRORS = frozenset({
    "Timeout expired",
    "Connection timeout expired",
    "Client unable to establish connection",
    "Communication link failure",
    "Connection failure during transaction",
    "Serialization failure",
    "Statement completion unknown",
})

AZURE_THROTTLING_ERRORS = frozenset({
    40197, 40501, 40540, 40613, 40680, 49918, 49919, 49920, 10928, 10929,
})

_ERROR_NUMBER_RE = re.compile(r"\b(?:Error|Msg)\s+(\d+)\b")
_AZURE_40501_MESSAGE = "The service is currently busy. Retry the request after 10 seconds."


def is_azure_throttling(error: BaseException) -> bool:
    """Detect Azure SQL throttling by error number, with a best-effort text fallback."""
    if not isinstance(error, mssql_python.ProgrammingError):
        return False
    native_error = getattr(error, "native_error", None)
    if native_error is not None:
        return native_error in AZURE_THROTTLING_ERRORS
    ddbc_text = getattr(error, "ddbc_error", "") or ""
    return (
        _AZURE_40501_MESSAGE in ddbc_text
        or any(int(m) in AZURE_THROTTLING_ERRORS for m in _ERROR_NUMBER_RE.findall(ddbc_text))
    )


def query_with_retry(
    conn_str: str,
    sql: str,
    *params,
    max_attempts: int = 3,
    login_timeout_s: int = 5,
    query_timeout_s: int = 10,
) -> list:
    """Fetch an idempotent read query, reconnecting before each retry."""
    for attempt in range(1, max_attempts + 1):
        try:
            with mssql_python.connect(conn_str, timeout=login_timeout_s) as conn:
                conn.timeout = query_timeout_s
                with conn.cursor() as cursor:
                    cursor.execute(sql, *params)
                    rows = cursor.fetchall()
                    # Errors from later statements in a batch surface only on nextset()
                    while cursor.nextset():
                        pass
            logger.info("query succeeded on attempt %d/%d", attempt, max_attempts)
            return rows
        except mssql_python.Error as exc:
            azure_throttling = is_azure_throttling(exc)
            transient = (
                isinstance(exc, mssql_python.OperationalError)
                and exc.driver_error in TRANSIENT_DRIVER_ERRORS
            )
            if not (transient or azure_throttling) or attempt == max_attempts:
                logger.error("query failed on attempt %d/%d: %s", attempt, max_attempts, exc.driver_error)
                raise
            delay = (10 if azure_throttling else 1) * (2 ** (attempt - 1))
            logger.warning(
                "query attempt %d/%d hit transient error %r; retrying in %ds",
                attempt, max_attempts, exc.driver_error, delay,
            )
            time.sleep(delay)
    raise ValueError("max_attempts must be at least 1")


def main() -> None:
    # Read configuration from the environment; never hard-code secrets.
    server = os.environ["SQL_SERVER"]      # for example, <server>.database.windows.net
    database = os.environ["SQL_DATABASE"]  # for example, AdventureWorks
    client_id = os.getenv("AZURE_CLIENT_ID")  # set for a user-assigned managed identity

    # Authenticate with the workload's managed identity over TDS 8.0 encryption.
    # ConnectRetryCount/ConnectRetryInterval transparently reconnect a dropped
    # idle connection; they don't replay a failed query.
    conn_str = (
        f"Server={server};"
        f"Database={database};"
        "Authentication=ActiveDirectoryMsi;"
        "Encrypt=strict;"
        "ConnectRetryCount=3;"
        "ConnectRetryInterval=10;"
        # Parallel dials to all resolved IPs; safe on single-IP targets.
        "MultiSubnetFailover=Yes;"
    )
    if client_id:
        conn_str += f"UID={client_id};"

    query = """
        SELECT TOP 10
            p.BusinessEntityID,
            p.FirstName,
            p.LastName
        FROM Person.Person AS p
        ORDER BY p.BusinessEntityID;
    """

    try:
        rows = query_with_retry(conn_str, query)
        for business_entity_id, first_name, last_name in rows:
            print(f"{business_entity_id}\t{first_name}\t{last_name}")
    except mssql_python.Error:
        logger.exception("query failed")
        raise


if __name__ == "__main__":
    main()
```

Against the `AdventureWorks` sample database, the sample prints the first 10 people:

```output
1	Ken	Sánchez
2	Terri	Duffy
3	Roberto	Tamburello
...
```

For more about each technique in this sample, see [Microsoft Entra authentication](entra-authentication.md), [Connection pooling](connection-pooling.md), [Encryption and certificates](encryption-certificates.md), [Retry logic](retry-logic.md), and [Error handling](error-handling.md).

## Key features

- **PEP 249 compliance**: Standard `connect`, `cursor`, `execute`, and `fetch*` interfaces, plus Pythonic extensions.
- **Direct Database Connectivity (DDBC)**: No external driver manager required. Install `mssql-python` and you're ready to connect.
- **Microsoft Entra ID authentication**: Built-in support for [authentication modes](entra-authentication.md), including managed identities and service principals.
- **SQL Server and Windows authentication**: SQL logins, Kerberos, and Windows single sign-on (SSO) on supported platforms.
- **Bulk copy**: [High-performance bulk insert](bulk-copy.md) for large data loads with native TDS protocol support.
- **Native data type support**: [JSON, XML, spatial, sparse columns, datetimeoffset, and decimal/money](data-type-mappings.md) with precise handling.
- **Apache Arrow integration**: [Arrow result sets](arrow-integration.md) for fast columnar data interchange with pandas, Polars, and DuckDB.
- **Async patterns**: Use the driver with `asyncio`-based applications and FastAPI through ThreadPoolExecutor workarounds. For more information about integration patterns, see [Async patterns](asynchronous-patterns.md).
- **TLS by default**: [TLS encryption and certificate validation](encryption-certificates.md) on by default with either [native ODBC provider](mssql-odbc-provider.md). TDS 8.0 encryption available when you set `Encrypt=strict`.

## Get started

| Article | Description |
| --- | --- |
| [Installation](installation.md) | Install `mssql-python` and verify your Python environment. |
| [Quickstart: Connect with mssql-python](python-sql-driver-mssql-python-quickstart.md) | Connect to a local or test SQL Server instance and run your first query. |
| [Quickstart: Connect from a Jupyter Notebook](python-sql-driver-mssql-python-connect-jupyter-notebook.md) | Use mssql-python inside a notebook for interactive data exploration. |
| [Quickstart: Bulk copy](python-sql-driver-mssql-python-bulk-copy-quickstart.md) | Move large data sets into SQL Server with the bulk copy API. |
| [Quickstart: Rapid prototyping](python-sql-driver-mssql-python-rapid-prototyping-quickstart.md) | Build small scripts and proofs of concept quickly. |
| [Quickstart: Repeatable deployments](python-sql-driver-mssql-python-repeatable-deployments-quickstart.md) | Package, configure, and ship Python applications that talk to SQL. |
| [Apache Arrow quickstart](python-sql-driver-mssql-python-arrow-quickstart.md) | Fetch query results as Apache Arrow tables for analytics workflows. |

## Configure and authenticate

| Article | Description |
| --- | --- |
| [mssql-odbc provider (Preview)](mssql-odbc-provider.md) | Select the preview native provider and review supported features and known issues. |
| [Connection strings](connection-strings.md) | Connection string syntax, common keywords, and examples. |
| [Build connection strings programmatically](build-connection-strings.md) | Compose connection strings safely from configuration and secrets. |
| [Connection management](connection-management.md) | Open, reuse, and close connections cleanly. |
| [Connection pooling](connection-pooling.md) | Pool tuning, lifetimes, and reuse patterns. |
| [Encryption and certificates](encryption-certificates.md) | TLS encryption modes, certificate validation, and TDS 8.0. |
| [Microsoft Entra authentication](entra-authentication.md) | Passwordless authentication for Azure SQL with managed identity, service principal, interactive, and device code flows. |
| [Security best practices](security-best-practices.md) | Parameterization, secrets management, least privilege, and encryption. |
| [Availability groups](availability-groups.md) | Connect to Always On availability groups and read-only replicas. |

## Work with data

| Article | Description |
| --- | --- |
| [Execute queries](executing-queries.md) | `execute`, `executemany`, multi-statement batches, and result sets. |
| [Retrieve data](retrieving-data.md) | `fetchone`, `fetchmany`, `fetchall`, and streaming patterns. |
| [Parameterized queries](parameterized-queries.md) | Bind parameters safely to prevent SQL injection. |
| [Stored procedures](stored-procedures.md) | Call procedures, read output parameters, and process result sets. |
| [Cursor management](cursor-management.md) | Cursor lifetimes, fetch strategies, multiple result sets, and column metadata. |
| [Row objects](row-objects.md) | Access rows by index, name, or as mappings. |
| [Transaction management](transaction-management.md) | Commit, rollback, savepoints, and isolation levels. |
| [Pagination](pagination.md) | Keyset and offset pagination patterns over large result sets. |
| [Error handling](error-handling.md) | `mssql_python.Error`, `DatabaseError`, and SQL Server error structure. |
| [Retry logic](retry-logic.md) | Detect transient errors and retry with exponential backoff. |

## SQL Server data types and features

| Article | Description |
| --- | --- |
| [Data type mappings](data-type-mappings.md) | SQL Server-to-Python type table and conversion rules. |
| [Datetime handling](datetime-handling.md) | `datetime`, `datetime2`, `datetimeoffset`, and time zone considerations. |
| [Decimal and money types](decimal-money.md) | Exact numeric types and `decimal.Decimal` precision. |
| [String and Unicode data](string-unicode.md) | `varchar`, `nvarchar`, collations, and code pages. |
| [NULL handling](null-handling.md) | Three-valued logic, sentinels, and pandas interop. |
| [Binary data](binary-data.md) | `binary`, `varbinary`, `image`, and large binary values. |
| [Custom type converters](custom-type-converters.md) | Register output converters that transform fetched values. |
| [Bulk copy operations](bulk-copy.md) | High-throughput inserts with the bulk copy API. |
| [JSON data](json-data.md) | Store, query, and shred JSON with `FOR JSON` and `OPENJSON`. |
| [XML data](xml-data.md) | Work with the `xml` data type, XPath, and XQuery. |
| [Spatial data](spatial-data.md) | `geometry` and `geography` types from Python. |
| [Sparse columns](sparse-columns.md) | Sparse columns and column sets for wide tables. |
| [Schema discovery](schema-discovery.md) | Inspect databases, tables, columns, and indexes. |

## Integrate with Python tools and frameworks

| Article | Description |
| --- | --- |
| [Apache Arrow integration](arrow-integration.md) | Fetch results as Arrow tables for columnar analytics. |
| [pandas integration](pandas-integration.md) | Load query results into DataFrames and write them back. |
| [Polars integration](polars-integration.md) | Use Polars with mssql-python for columnar workloads. |
| [DuckDB integration](duckdb-integration.md) | Query SQL Server data alongside local DuckDB tables. |
| [FastAPI integration](fastapi-integration.md) | Wire mssql-python into FastAPI services. |
| [Test and deploy FastAPI applications](fastapi-testing-deployment.md) | Configure pooling, errors, authentication, tests, and deployment settings for FastAPI services. |
| [Flask integration](flask-integration.md) | Use mssql-python in Flask applications. |
| [Async patterns](asynchronous-patterns.md) | Combine mssql-python with `asyncio` and thread pools. |
| [Data access and analytics patterns](data-access-analytics-patterns.md) | Choose the right read path for cursor access, Arrow extraction, pandas, Polars, and DuckDB analytics over SQL data. |
| [Data loading and movement patterns](data-loading-movement-patterns.md) | Choose the right write path for row inserts, bulk copy, MERGE upserts, DataFrame loading, and CSV ingest. |

## Deploy and operate

| Article | Description |
| --- | --- |
| [Container and local development](container-local-development.md) | Set up Docker containers, devcontainers, and CI pipelines for Python applications that connect to SQL. |
| [Performance tuning](performance-tuning.md) | Pool tuning, query optimization, insert methods, and bulk copy. |
| [Troubleshooting](troubleshooting.md) | Find guidance by symptom or error message. |
| [Installation and connection troubleshooting](troubleshoot-installation-connection.md) | Resolve installation, connection, container, and CI issues. |
| [Query, data, and operation troubleshooting](troubleshoot-query-data-and-operations.md) | Resolve query, data type, performance, transaction, and bulk copy issues. |
| [Module configuration](module-configuration.md) | Module-level settings, DB API constants, and native provider selection. |

## Migrate to mssql-python

| Article | Description |
| --- | --- |
| [Migrate from pyodbc](migrate-from-pyodbc.md) | Map pyodbc APIs and connection strings to mssql-python. |
| [Migrate from pymssql](migrate-from-pymssql.md) | Replace pymssql with mssql-python while preserving behavior. |
| [Migrate from SQLite](migrate-from-sqlite.md) | Move local SQLite workloads to SQL Server or Azure SQL. |
| [Migrate from PostgreSQL](migrate-from-postgresql.md) | One-stop guide for Python developers moving from PostgreSQL to SQL Server with mssql-python. |

## Request a feature

To request a feature, open an issue in the [mssql-python GitHub repository](https://github.com/microsoft/mssql-python/issues/new/choose).

## Related content

- [Support lifecycle for mssql-python](support-lifecycle.md)
- [What's new in mssql-python](whats-new.md)
- [mssql-python on GitHub](https://github.com/microsoft/mssql-python)
- [mssql-python on PyPI](https://pypi.org/project/mssql-python/)
- [Release notes](https://github.com/microsoft/mssql-python/releases)
- [Roadmap](https://github.com/microsoft/mssql-python/blob/main/ROADMAP.md)
- [Azure Python Developer Center](https://azure.microsoft.com/develop/python/)
- [Python Database API Specification 2.0](https://peps.python.org/pep-0249/)
