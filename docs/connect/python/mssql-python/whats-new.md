---
title: What's New in mssql-python Driver
description: Learn about new features and changes in each version of the mssql-python driver for SQL Server.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: sumitsar, spaitandi
ms.date: 12/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: whats-new
ai-usage: ai-assisted
---

# What's new in mssql-python

This article lists what changed in each release of the mssql-python driver, newest first. Each section covers new features, behavior changes, and bug fixes for one version.

For the versions that Microsoft currently supports, see [Support lifecycle](support-lifecycle.md).

## mssql-python 1.20.0

**Release date**: December 18, 2026

### Enhancements

#### Built-in statement retry

Pass a `RetryPolicy` to `cursor()` or to `execute()` to retry statements that fail with a transient error, such as a lock timeout. The driver retries statements only in autocommit mode. It can't see a transaction that you open in SQL with `BEGIN TRANSACTION` or `SET IMPLICIT_TRANSACTIONS ON`, so don't use a retry policy with those transactions. The connection's retry policy doesn't apply to cursors. Set it on each cursor or call.

During `connect()`, a `RetryPolicy` with the default SQLSTATE set now also retries Azure SQL errors that report an unavailable or throttled database, by native error number.

For more information, see [Built-in statement retry](retry-logic.md#built-in-statement-retry).

#### Skip to the first query result

Pass `skip_non_query_results=True` to `execute()` to move past the row counts from leading `INSERT`, `UPDATE`, and `DELETE` statements to the first result that has columns. The skipped counts are in `cursor.skipped_rowcounts`.

For more information, see [Skip to the first query result](cursor-management.md#skip-to-the-first-query-result).

#### float16 vectors

Connect with `VectorTypeSupport=v2` to read and write **vector** columns with the **float16** base type as `mssql_python.Vector`. `v1` still covers only **float32**. The preview `mssql-odbc` provider now supports `Vector` too.

For more information, see [Vectors](data-type-mappings.md#vectors).

#### Vector bulk copy

`bulkcopy()` loads `Vector` values into **vector** columns. `bulkcopy_arrow()` loads Arrow `fixed_size_list` columns of `float32`, and the `mssql.vector.base_type` field metadata selects **float16**.

For more information, see [Vector columns](bulk-copy.md#vector-columns).

#### Updated runtimes

`mssql-python-odbc` moves to 18.7.2.1 and `mssql-python-rs` moves to 0.6.0.

For more information, see [Support lifecycle](support-lifecycle.md).

#### Lower memory use and faster repeated statements

Fetching short values from wide text columns uses less resident memory. Running the same parameterized statement again with parameters of the same shape reuses the existing parameter bindings.

### Bug fixes

#### Access token validation

The driver checks the structure and length of an access token buffer before it passes the buffer to ODBC or takes a connection from the pool. A malformed buffer raises an error instead of crashing the process. The check doesn't test whether the token itself is valid.

#### Connection pool race

Closing or resetting a pool while connections open or fail no longer releases pool capacity early, so the pool doesn't admit more connections than its limit.

#### macOS reliability

The newer ODBC runtime fixes OpenSSL lookup failures and failures during concurrent fetches over encrypted connections on macOS.

#### Bulk copy decimals and source errors

Bulk copy rounds `Decimal` values to the destination column's scale, half away from zero. When the source iterator raises an exception, `bulkcopy()` raises that exception, and rows in the batch that was being built aren't stored.

For more information, see [Decimal scale](bulk-copy.md#decimal-scale) and [Handle errors](bulk-copy.md#handle-errors).

#### Strict UTF-8 decoding in the Rust runtime

The `mssql-python-rs` runtime, which bulk copy, the native async API, and the `mssql-odbc` provider use, raises a decoding error for malformed UTF-8 instead of returning replacement characters. Queries through the default `msodbcsql18` provider don't change.

For the complete release details, see the [mssql-python 1.20.0 release](https://github.com/microsoft/mssql-python/releases/tag/v1.20.0).

## mssql-python 1.19.0

**Release date**: November 27, 2026

### Enhancements

#### Built-in connection retry

Pass a `RetryPolicy` to `connect()` to retry transient connection failures, such as network errors, login timeouts, and deadlocks during login. The policy sets the number of attempts, fixed or exponential backoff, the delay limits, jitter, and the SQLSTATE values to retry. Only the initial connection is retried. Queries aren't retried.

For more information, see [Built-in connection retry](retry-logic.md#built-in-connection-retry).

#### Table-valued parameters

Pass a `TableValuedParameter` to `execute()` to send many rows to a stored procedure or query in one call. Rows can be a sequence or an iterator. The driver reads iterator rows during `execute()` and holds one row at a time in its binding buffers. Table-valued parameters require the default `msodbcsql18` provider. They aren't supported with `executemany()`, `setinputsizes()`, the native async API, or the `mssql-odbc` provider.

For more information, see [Table-valued parameters](stored-procedures.md#table-valued-parameters).

#### callproc()

Call `cursor.callproc()` with a procedure name and a sequence of parameter values. It returns the parameter values as a list, and you read the procedure's result sets with the fetch methods and `nextset()`. To get **vector** output parameters, connect with `VectorTypeSupport=v1` and pass `OutputParameter` or `InputOutputParameter` objects. `callproc()` returns scalar output parameters, such as **int**, unchanged. Use T-SQL variables for those parameters.

For more information, see [Call procedures with callproc()](stored-procedures.md#call-procedures-with-callproc).

#### SQLSTATE and native error number on exceptions

Driver exceptions now have `sqlstate` and `native_error` attributes, taken from the first diagnostic record. For example, a query against a missing table raises `ProgrammingError` with `sqlstate` set to `42S02` and `native_error` set to `208`. Both attributes are `None` when the driver has no diagnostic record, and on errors from the native async API.

For more information, see [SQLSTATE and native error number](error-handling.md#sqlstate-and-native-error-number).

#### Query cancellation

Call `cursor.cancel()` from another thread to stop a running `execute()`, `executemany()`, fetch, or `nextset()` call. The canceled call raises `OperationalError`. Calling `cancel()` during an operation that can't be canceled, such as a catalog method or `bulkcopy()`, raises `NotSupportedError`.

For more information, see [Cancel a running query](executing-queries.md#cancel-a-running-query).

#### Hardened native binaries on Linux and macOS

The native extension on Linux and macOS is now built with stack protection and source fortification. On Linux, it's also built with full RELRO, immediate symbol binding, and a non-executable stack. Windows builds don't change.

### Bug fixes

#### executemany() type inference

`executemany()` now chooses one parameter type per column that fits every row in the batch:

- Text with non-ASCII characters in any row binds as **nvarchar**, so the characters aren't replaced.
- Embedded `NUL` characters in strings are preserved.
- `Decimal` values, including values in the **money** range, bind as **numeric** with a precision and scale that fit the whole batch.
- When a column mixes types that can't share one SQL type, the driver runs that batch one row at a time instead of failing.

#### Korean text on manylinux

The manylinux wheels now require the CP949 conversion modules. Before this fix, Korean **varchar** data could be converted incorrectly on those builds because the modules were missing.

For the complete release details, see the [mssql-python 1.19.0 release](https://github.com/microsoft/mssql-python/releases/tag/v1.19.0).

## mssql-python 1.18.0

**Release date**: November 18, 2026

### Enhancements

#### Custom application names

Set `APP` or `Application Name` in your connection string to identify your workload in server-side monitoring. For example, `APP=orders-api` appears as `MSSQL-Python|orders-api` in `APP_NAME()` and `sys.dm_exec_sessions.program_name`. Synchronous connections, the experimental native async path, and bulk copy all send the same name.

The default name is `MSSQL-Python`. Before this version, the native async and bulk-copy paths sent `mssql-python`. If a monitoring filter matches `mssql-python` exactly, update it.

For more information, see [Application name](connection-strings.md#application-name).

#### Faster row fetching and conversion

Common fetch patterns do less repeated work:

- `dict(row._mapping)` no longer rebuilds the column-name lookup each time you call it.
- `fetchone()`, `fetchmany(1)`, `fetchval()`, and iterating over a cursor reuse setup from the previous fetch on that cursor.
- `fetchall()` and `fetchmany()` with output converters skip an internal text conversion before they call your converter. Converters still run in the same order and receive SQL `NULL` the same way.
- Repeated `fetchmany(1)` calls on text results keep their setup after each row. The driver still doesn't read rows ahead.

When a fetch can't use the faster path, the driver uses the existing Python code. No application change is required.

#### Faster repeated parameterized queries

The driver converts `pyformat` placeholders in one pass and caches the result, so running the same statement again skips the conversion. When you run the same statement again on the same cursor, and each parameter has the same type and size as the previous run, the driver reuses the prepared statement instead of preparing it again.

For more information, see [Build parameterized queries](parameterized-queries.md).

#### Updated Rust runtime

The driver requires `mssql-python-rs==0.5.0`. This version spends less time processing SQL text and sending parameters when you use the opt-in `mssql-odbc` provider or the native async path.

The `mssql-odbc` provider now applies `SQL_ATTR_CONNECTION_TIMEOUT` to the request that resets a pooled connection. Before this version, the timeout applied only to cleanup after a canceled request.

On macOS, `Encrypt=Strict` connections over TCP that go through the Rust runtime, such as the `mssql-odbc` provider and the native async path, now use Apple's Network.framework for TLS. These connections can negotiate TLS 1.3. Other `Encrypt` settings don't change.

The `mssql-odbc` provider now supports table-valued parameters at the ODBC level, including `NULL` cells and cell values sent with data-at-execution streaming. The `mssql-python` cursor doesn't have an API for passing table-valued parameters.

The `msodbcsql18` provider remains the default. For more information, see [Use the mssql-odbc driver (Preview)](mssql-odbc-provider.md) and [Dependency requirements](support-lifecycle.md#dependency-requirements).

### Bug fixes

#### Synapse pooled connection close

Closing a pooled connection with autocommit on no longer fails on Azure Synapse dedicated SQL pools. When the driver returned the connection to the pool, it sent `SET TRANSACTION ISOLATION LEVEL READ COMMITTED`, which dedicated SQL pools don't support. The driver no longer sends that statement.

#### Explicit pooled checkout timeouts

If you set `SQL_ATTR_CONNECTION_TIMEOUT` shorter than the login timeout, the check that runs before the pool reuses a connection now keeps your value. Before this fix, the check replaced it with the longer login timeout. After the check succeeds, the driver restores your original value.

For more information, see [Connection health checks](connection-pooling.md#connection-health-checks).

#### Arrow reader shutdown

Before this fix, closing an Arrow reader from another thread sent a cancel request even when no fetch was running. That request closed the cursor, and the reading thread's next fetch raised `ProgrammingError`. Now `close()` cancels only a fetch that's running, and it returns after the fetch stops. A reader from an earlier query can't close or read a later result on the same cursor. Errors that the close didn't cause still reach your code.

For more information, see [Apache Arrow integration](arrow-integration.md).

#### Pyformat placeholder handling

The driver no longer replaces `%(name)s` text inside string literals, quoted or bracketed identifiers, or comments. An escaped percent sign (`%%`) now always becomes a single `%` and no longer causes a mismatch between placeholders and parameter values.

#### Rust runtime fixes

These fixes are in `mssql-python-rs` 0.5.0. They apply to the `mssql-odbc` provider and the native async path.

- The connection timeout now limits each connection-level request, including the requests that check a pooled connection before reuse.
- Prepared statements no longer fail when the driver frees a statement descriptor at the same time it invalidates a prepared plan.
- The driver now cleans up prepared statement handles after a canceled request.
- Changing the transaction isolation level no longer discards valid cursor state.
- Opening a connection on a thread with a small stack no longer overflows the stack.
- An oversized length in a scalar `sql_variant` value now raises a protocol error. Before this fix, the length wrapped around and unread bytes were left in the stream. Valid values aren't affected.

In the `mssql-odbc` provider, values sent with data-at-execution streaming now go in their bound parameter positions. Before this fix, the provider moved them after the other parameters. When you ran streamed parameters and then a parameter array on the same prepared statement, values could reach the wrong parameters.

For the complete release details, see the [mssql-python 1.18.0 release](https://github.com/microsoft/mssql-python/releases/tag/v1.18.0).

## mssql-python 1.17.0

**Release date**: November 2, 2026

### Enhancements

#### Updated preview native provider

The opt-in `mssql-odbc` provider in `mssql-python-rs` 0.4.0 adds Microsoft Entra ID integrated authentication, cancellation of running statements, and streaming of large Extensible Markup Language (XML) and user-defined type parameters. It also negotiates server-assisted Domain Name System (DNS) caching and enhanced routing when the server supports them. Its default multi-subnet failover behavior now enables parallel connection attempts for applicable Transmission Control Protocol (TCP) connections.

The provider remains in preview. `msodbcsql18` remains the default provider. For current capabilities and limitations, see [Using the mssql-odbc driver (Preview)](mssql-odbc-provider.md).

#### Faster connection pool reuse

The driver skips redundant cleanup when it can confirm that a pooled connection is already clean. Connections with uncommitted work or changed session state still require cleanup before reuse. Checkout still validates the connection with a server round trip.

For more information, see [Connection lifecycle](connection-pooling.md#connection-lifecycle).

### Bug fixes

#### Bulk copy after package upgrades

The driver requires `mssql-python-rs==0.4.0`. The updated runtime fixes bulk copy failures caused by the native module layout after an upgrade. Installing or upgrading `mssql-python` with dependencies installs the matching runtime automatically.

For more information, see [Dependency requirements](support-lifecycle.md#dependency-requirements).

#### Bulk copy Unicode, destination names, and datetime precision

`bulkcopy()` and `bulkcopy_arrow()` handle UTF-8 text correctly and fix loss of fractional seconds when loading **datetime2** values. For example, Arrow nanosecond timestamps can retain the seventh fractional digit in a **datetime2(7)** destination, rather than being truncated to microseconds. Python `datetime` objects remain limited to microsecond precision.

A destination name with more than three parts now raises `RuntimeError` during metadata lookup, before rows are sent, instead of reaching a server-side error.

For more information, see [Bulk copy](bulk-copy.md) and [Apache Arrow integration](arrow-integration.md).

#### Bounded recovery from unresponsive pooled connections

With the default `msodbcsql18` provider, checkout applies a temporary native connection-operation timeout during pooled validation. It uses a positive login timeout, or 15 seconds if the login timeout is zero or unspecified. After validation fails, the driver discards that connection and attempts a replacement login instead of validating each remaining idle connection.

Multiple validation operations, cleanup, and a replacement login can exceed the temporary timeout. It isn't a total validation or `connect()` deadline. Microsoft Entra ID token acquisition isn't bounded by the login timeout.

The opt-in `mssql-odbc` provider doesn't guarantee the same validation bounds. For more information, see [Connection health checks](connection-pooling.md#connection-health-checks) and [Native provider limitations](mssql-odbc-provider.md#known-issues).

#### Accurate row counts after nextset()

`Cursor.nextset()` refreshes `rowcount` for each subsequent data-modification result in a batch, stored procedure, or Transact-SQL (T-SQL) loop. A row-producing result starts with `rowcount == -1` before fetching. Earlier releases retained the first statement's count when advancing to another result.

For more information, see [Row count](cursor-management.md#row-count).

#### DB-API Timestamp() compatibility

The `microsecond` argument to `Timestamp()` is optional and defaults to zero. The six-argument `Timestamp(year, month, day, hour, minute, second)` call now works as specified by [PEP 249](https://peps.python.org/pep-0249/).

For more information, see [DB-API timestamp constructor](datetime-handling.md#db-api-timestamp-constructor).

For the complete release details, see the [mssql-python 1.17.0 release](https://github.com/microsoft/mssql-python/releases/tag/v1.17.0).

## mssql-python 1.16.0

**Release date**: October 2026

### Enhancements

#### Python 3.15 support

The Python Package Index (PyPI) now has wheels for Python 3.15 on Windows, Linux, and macOS. The release ships 41 wheels that cover Python 3.10 through 3.15.

For more information, see [Support lifecycle](support-lifecycle.md#python-version-compatibility).

#### Conda packages

The driver is now published to the `microsoft` channel on Anaconda.org. The conda package is one self-contained package that includes the ODBC driver binaries and the Rust runtime:

```bash
conda install -c microsoft mssql-python
```

On Linux, the conda package requires glibc 2.34 and later versions. On macOS, it requires macOS 15 and later versions. For the full list of platforms and requirements, see [Install from conda](installation.md#install-from-conda).

#### Opt-in `mssql-odbc` native provider

You can now select a Rust-based ODBC provider named `mssql-odbc`. Microsoft ODBC Driver 18 (`msodbcsql18`) remains the default. Select the provider before the first connection with the `MSSQL_PYTHON_NATIVE_PROVIDER` environment variable or the `mssql_python.native_provider` attribute. Your application code doesn't change.

For more information, see [Using the mssql-odbc driver (Preview)](mssql-odbc-provider.md).

#### Dictionary-style row access with `row._mapping`

Each `Row` now has a read-only `_mapping` property that maps column names to values. Use `dict(row._mapping)` to convert a row to a dictionary without combining values with `cursor.description`.

For more information, see [Row objects](row-objects.md#convert-to-dictionary).

#### Rust runtime ships in the `mssql-python-rs` package

The Rust runtime that powers bulk copy now ships in a separate, version-matched `mssql-python-rs` package instead of inside the `mssql-python` wheel. The `pip install mssql-python` command installs it automatically. Version 0.3.0 of the package uses CPython stable application binary interface (ABI) wheels, so each wheel serves Python 3.10 and later versions.

For more information, see [Dependency requirements](support-lifecycle.md#dependency-requirements).

#### Updated `mssql-python-odbc` companion package

The driver now requires `mssql-python-odbc` version 18.6.2.2. Linux wheels are split by C library, so glibc and musl (Alpine Linux) environments each install only the matching ODBC Driver 18.6 binaries.

#### Faster fetch operations

Fetch operations spend less time in Python:

- `fetchmany()` and `fetchall()` build `Row` objects in the native fetch path when the connection has no output converters and no **uniqueidentifier** values are converted to strings.
- `date`, `time`, and `datetime` values are constructed with less overhead.
- Column metadata is reused for the current result set instead of being described again on each fetch.
- Clean fetches skip repeated diagnostic scans.
- Integer indexes such as `row[0]` use a direct lookup path.
- `fetchval()` skips debug logging calls when debug logging is off.

No application change is needed.

### Bug fixes

#### Windows processes could crash at shutdown

The driver could release its ODBC environment handle after Python finalization, which risked an access violation when a Windows process exited. The handle is no longer released after finalization.

#### Leading U+FEFF and U+FFFE characters were dropped from fetched text

When a fetched string began with U+FEFF or U+FFFE, the driver treated that code point as a byte-order mark and removed it. The driver now returns the complete value for bounded types such as `nvarchar(n)` and `varchar(n)`. Large-value types such as `nvarchar(max)` aren't covered by this fix: a leading U+FEFF is still removed, and a leading U+FFFE causes the value to be decoded with the wrong byte order.

#### Pooled connections could keep an empty transaction open

A pooled connection could return to the pool with an open empty transaction or with autocommit off. The driver now rolls back the physical connection and turns autocommit on before it returns the connection to the pool. If that cleanup fails, the driver discards the connection instead of pooling it.

For more information, see [Connection pooling](connection-pooling.md#connection-lifecycle).

#### User-defined type parameters lacked type metadata

Parameters that you declare as SQL Server user-defined types with `setinputsizes()` and `SQL_SS_UDT` (`-151`), such as **geography** and **geometry**, now get their type metadata from the server before binding. The fix covers `None` values and reused statements for declared parameters. An undeclared `None` passed to a user-defined type column in a reused statement still fails.

#### `setencoding()` ignored unsupported requests without warning

The driver always sends Transact-SQL (T-SQL) statements and `str` parameters as UTF-16LE. Calling `setencoding()` with an encoding or `ctype` that differs from UTF-16LE with `SQL_WCHAR` now emits `UserWarning` instead of being silently ignored. Calling `setencoding()` with no arguments restores the defaults without a warning.

For more information, see [Manage connections](connection-management.md#encoding-and-decoding).

#### Native logging could interpret metadata as format directives

When native logging was enabled, server-supplied values such as Arrow column metadata were passed to the native logger as format strings. The driver now logs those values as literal text.

#### Bulk copy didn't consistently quote destination identifiers

Bulk copy now quotes and escapes destination table names, column names, and collations consistently. Multipart names and bracket-quoted names that contain spaces or `]` characters work. A malformed name, such as an unclosed bracket or a missing table name, raises an error before any rows are sent.

For more information, see [Bulk copy](bulk-copy.md).

## mssql-python 1.15.0

**Release date**: September 2026

### Enhancements

#### `setinputsizes()` parameter handling runs in native code

Parameter handling for `setinputsizes()` now runs through the native C++ execution pipeline instead of per-parameter Python calls. Wide, batched, and frequently executed parameterized statements spend less time in Python-side parameter processing. No application change is needed.

For more information, see [Data type mappings](data-type-mappings.md#use-setinputsizes).

#### `Binary()` accepts `memoryview` objects

`Binary()` now accepts a `memoryview` as a binary input, so you can pass a zero-copy view of a buffer without converting it to `bytes` first.

For more information, see [Binary data](binary-data.md).

#### SQL Server type constants are available from the `mssql_python` module

The SQL Server type constants are now exposed directly from the `mssql_python` module, which makes them easier to find when you declare parameter types or read type metadata.

For more information, see [Data type mappings](data-type-mappings.md).

### Bug fixes

#### Concurrent logging could hang the process

The native logging paths acquired the GIL and internal mutexes in an inconsistent order, so a multithreaded application with driver logging enabled could deadlock. The lock ordering is corrected.

#### Windows ARM64 wheels didn't include an ARM64 native core

The Windows ARM64 wheel didn't vendor a matching ARM64 `mssql_py_core` binary, which affected bulk copy on that platform. The wheel now ships the ARM64 build.

For more information, see [Bulk copy](bulk-copy.md).

#### Bundled Windows DLLs relied on the process search path

The driver and authentication DLLs that ship in the package are now loaded from package-local directories. Native dependencies resolve without depending on process-wide search-path configuration, which was unreliable in some deployment environments.

#### `Decimal` parameters were bound differently depending on their value

A `Decimal` parameter is now bound as `SQL_NUMERIC` regardless of its runtime value, so decimal parameter typing stays the same across values and execution paths.

For more information, see [Decimal and money data](decimal-money.md).

#### Parameter binding used obsolete ODBC 2.x type identifiers

Typed parameters now use ODBC 3.x type identifiers in place of their ODBC 2.x equivalents, which avoids mismatches against current driver configurations.

#### `Connection.getinfo(SQL_DATABASE_NAME)` returned an undecoded value

The value returned for `SQL_DATABASE_NAME` is now decoded, so the database name comes back as Python text.

For more information, see [Connection management](connection-management.md).

#### Cursor cleanup crashed at interpreter shutdown

A connection holding cursors in mixed lifecycle states cleaned them up in an order that could crash the process when some of that cleanup ran during interpreter shutdown. Shutdown now completes normally.

For more information, see [Cursor management](cursor-management.md).

## mssql-python 1.14.0

**Release date**: August 2026

### Enhancements

#### Parameter detection and binding run in native code

Parameter type detection and binding now run in a single native pipeline instead of per-parameter Python calls. This change fixes a significant performance bottleneck, with higher end-to-end throughput improvements in larger operations like bulk inserts. No application change is needed.

### Bug fixes

#### The `timeout` argument to `connect()` set the query timeout instead of the authentication timeout

The `timeout` argument now sets `SQL_ATTR_LOGIN_TIMEOUT` and bounds the authentication attempt, which is what the argument name and the documentation describe. In earlier versions it became the per-statement query timeout, so `connect(timeout=30)` didn't limit how long a connection attempt could run, and it aborted queries after 30 seconds. The per-statement query timeout remains available as the `Connection.timeout` property.

> [!IMPORTANT]
> If you passed `timeout` to `connect()` to abort long-running queries, that behavior no longer happens. Set `Connection.timeout` instead. The same applies if you relied on `connect(timeout=)` to widen the connect timeout that `bulkcopy()` uses for its internal connection: set `Connection.timeout` before you create the cursor.

For more information, see [Connection timeout](connection-management.md#connection-timeout).

#### `bulkcopy()` rejected `timeout=0`

A `timeout` of `0` raised a validation error, even though `0` means no timeout in the underlying bulk copy API. The method now accepts `0` and disables the operation timeout. Negative, non-integer, and boolean values are still rejected.

For more information, see [Bulk copy](bulk-copy.md).

#### Cleanup replaced the original Arrow fetch exception

When a fetch from an Arrow reader failed, the driver's cleanup path raised a second error that replaced the original one, so callers saw a cleanup failure instead of the reason the fetch failed. Cleanup now checks cursor state first and preserves the original exception.

#### `executemany()` decimal conversion errors included parameter values

A **decimal** conversion failure in `executemany()` reported the offending value through the chained exception, which could place customer data in application logs and monitoring systems. The error now reports the row index, the column index, and the value type only.

For more information, see [Error handling](error-handling.md).

#### Bulk copy rejected Arrow View types

`bulkcopy_arrow()` couldn't consume variable-length Arrow View arrays, so Polars `string_view` columns had to be converted with `DataFrame.to_arrow()` first. String View values and NULLs now pass through the Arrow C Data Interface directly.

For more information, see [Polars integration](polars-integration.md).

#### Windows extension loading used the host CPU architecture

On Windows, the driver picked its native extension based on the host CPU rather than the running interpreter, so x64 Python on an ARM64 host loaded through a fallback path and wrote notices to stdout. The loader now derives the architecture from the interpreter and reports fallbacks as warnings.

## mssql-python 1.13.0

**Release date**: August 2026

### Enhancements

#### The ODBC driver binaries ship only in `mssql-python-odbc`

Version 1.13.0 removes the `libs/` fallback from the `mssql-python` wheel and declares `mssql-python-odbc==18.6.2.1` in `install_requires`. The command `pip install mssql-python` still produces a working driver. Install `mssql-python-odbc` explicitly when you install with `--no-deps`, or from a private index that doesn't mirror it.

For more information, see [Installation](installation.md).

#### Bulk copy from Apache Arrow sources

The new `cursor.bulkcopy_arrow()` method loads data that's already in Apache Arrow format, without converting each row into Python objects first. Passing an Arrow source to `bulkcopy()` now raises `TypeError`.

For more information, see [Apache Arrow integration](arrow-integration.md) and [Bulk copy](bulk-copy.md).

#### `token_provider` parameter for Microsoft Entra credentials

The `connect()` function and the `Connection` class accept a `token_provider` argument, so you can pass a credential object such as `DefaultAzureCredential` instead of naming an authentication mode in the connection string. The argument is mutually exclusive with the `Authentication` keyword and with tokens passed through `attrs_before`, and it supports only the Azure commercial cloud scope.

For more information, see [Microsoft Entra authentication](entra-authentication.md).

#### Identity-aware connection pooling

The connection pool now separates connections by Microsoft Entra identity. In earlier versions, the pool keyed only on the connection string, so the pool could hand a connection authenticated as one user to a request made by another. The driver also acquires a token only when a connection request misses the pool, and refreshes a pooled connection when its token is within 5 minutes of expiry.

For more information, see [Connection pooling](connection-pooling.md).

### Bug fixes

#### `executemany()` inserted zero rows when NULLs appeared after the first row

An `executemany()` call that mixed non-NULL and NULL numeric values inserted zero rows and raised no exception, when the first NULL appeared after the first row. This behavior affected **tinyint**, **smallint**, **int**, and **float** parameters. The driver now initializes ODBC indicators for every fixed-width numeric parameter before array execution.

#### An `SQL_WVARCHAR` output converter transformed non-string columns

Registering a single string converter also transformed **int**, **decimal**, and **date** values, because the driver fell back to the `SQL_WVARCHAR` converter for any column without its own converter. The driver now uses that fallback only when the column's mapped Python type is `str` or `bytes`.

#### Output converters registered by integer SQL type code never ran

Converters registered with an integer SQL type code, such as `SQL_DECIMAL`, were stored but never invoked, because the driver dispatched only on the Python type in `cursor.description`. The driver now dispatches on the integer code first, then the Python type, and then the `SQL_WVARCHAR` fallback.

> [!IMPORTANT]
> If you registered converters by integer SQL type code in an earlier version, those converters begin running when you upgrade. Review them before you deploy, because column values that previously passed through unchanged are now transformed.

For more information, see [Custom type converters](custom-type-converters.md).

#### Closing an Arrow reader didn't release the server-side cursor

Closing an Arrow reader left the server-side cursor allocated and the parent `Cursor` in an inconsistent state, because `cursor.arrow_reader()` returned a raw `pyarrow.RecordBatchReader`. The method now returns a wrapper whose `close()` method releases the server-side cursor and resets cursor state, and the wrapper works as a context manager.

For more information, see [Apache Arrow integration](arrow-integration.md).

#### A partially initialized cursor raised `AttributeError` in `Cursor.__del__`

A cursor whose initializer failed raised an `AttributeError` as an unraisable exception during garbage collection.

`Cursor.__init__` raised before it set the `closed` and `hstmt` attributes, which `__del__` then tried to read. The initializer now sets both attributes before any code that can raise, and `__del__` guards its logging call so that it stays safe during interpreter shutdown.

## mssql-python 1.12.0

**Release date**: July 2026

### Enhancements

#### Standalone `mssql-python-odbc` companion package

The ODBC driver binaries are now published separately as [mssql-python-odbc](https://pypi.org/project/mssql-python-odbc/), a data-only companion package pinned to version `18.6.2`. You don't need to change any code, because `pip install mssql-python` installs the companion package with it. The native loader prefers the companion package and falls back to the binaries bundled inside the `mssql-python` wheel when it isn't present.

For more information, see [Installation](installation.md).

### Bug fixes

#### `cursor.bulkcopy()` now uses the parent connection's connect timeout

`bulkcopy()` now uses the connect timeout of its parent connection, which you set with `connect(..., timeout=<seconds>)`. Previously, the separate connection that bulk copy opens used a hardcoded 15-second connect timeout that you couldn't override from Python. A parent connection created with `timeout=0` still gets the 15-second default.

For more information, see [Bulk copy](bulk-copy.md).

#### `cursor.bulkcopy()` supports CLR user-defined type columns

`cursor.bulkcopy()` previously failed with `Protocol Error: Unsupported TDS type for bulk copy: 0xF0` for any destination column that used a common language runtime (CLR) user-defined type, including the built-in **geography**, **geometry**, and **hierarchyid** types. The driver now maps CLR UDT columns to **varbinary(max)** on the wire and streams the bytes you supply as the UDT's `IBinarySerialize` payload. The fix ships in `mssql_py_core` 0.1.7.

For more information, see [Bulk copy](bulk-copy.md) and [Data type mappings](data-type-mappings.md).

## mssql-python 1.11.0

**Release date**: July 2026

### Enhancements

#### Improved context manager semantics

`with connection:` now commits the transaction when the block exits cleanly, and rolls it back when an exception leaves the block.

For more information, see [Transaction management](transaction-management.md).

### Bug fixes

- Fixed a GIL-deadlock in the ODBC teardown path (`conn.close()` and `cursor.close()`) and in `SQLDescribeParam` for `None`-valued parameters in SSH-tunnel and in-process forwarder setups.
- Fixed `BINARY` and `VARBINARY` NULL parameters in temp tables and table variables. When automatic type resolution fails, the driver now emits a Python warning with explicit `cursor.setinputsizes()` guidance.
- Fixed `import mssql_python` failing on Apple Silicon with a clean install (regression in 1.8.0). The bundled ODBC dylib dependencies are now rewritten for both `arm64` and `x86_64` architectures.
- Fixed a GIL-deadlock in the Rust core that froze bulk copy operations when authenticating with `Authentication=ActiveDirectoryServicePrincipal`.

## mssql-python 1.10.0

**Release date**: June 2026

### Enhancements

#### ActiveDirectoryServicePrincipal support for bulk copy

`cursor.bulkcopy()` now supports `Authentication=ActiveDirectoryServicePrincipal`, so you can bulk insert with service principal credentials.

For more information, see [Bulk copy](bulk-copy.md) and [Microsoft Entra authentication](entra-authentication.md).

### Bug fixes

- Fixed non-ASCII `VARCHAR` and `CHAR` data in the Arrow fetch path.
- Fixed connection timeouts during bulk load operations.

## mssql-python 1.9.0

**Release date**: June 2026

### Enhancements

#### Row objects in bulk copy

`cursor.bulkcopy()` now accepts fetched `Row` objects directly instead of requiring manual tuple conversion.

For more information, see [Bulk copy](bulk-copy.md) and [Row objects](row-objects.md).

### Bug fixes

- Fixed wheel packaging so `simdutf` is always statically linked.
- Fixed large `DECIMAL` inserts in `executemany()`.
- Fixed incorrect type fallback for NULL parameters.
- Fixed exception pickle and unpickle round-trips.
- Fixed `nextset()` so it preserves `PRINT` messages across result sets.
- Fixed `Row` handling in the `executemany()` data-at-execution fallback path.
- Fixed fetch method type checking for static analysis tools.

## mssql-python 1.8.0

**Release date**: May 2026

### Enhancements

#### ActiveDirectoryMSI support for bulk copy

`cursor.bulkcopy()` now supports `Authentication=ActiveDirectoryMSI` for system-assigned and user-assigned managed identities.

For more information, see [Bulk copy](bulk-copy.md) and [Microsoft Entra authentication](entra-authentication.md).

#### Row string-key indexing

You can now access row values by column name, for example `row["col"]`, in addition to positional indexing and attribute access.

For more information, see [Row objects](row-objects.md).

#### Bundled ODBC driver upgrade

The bundled Microsoft ODBC Driver for SQL Server was updated to 18.6.2.1.

### Bug fixes

- Fixed deferred connect-attribute lifetime problems in token-based authentication.
- Fixed repeated connection string parsing in the authentication path.
- Fixed `executemany()` type annotations for sequence inputs.

## mssql-python 1.7.1

**Release date**: May 2026

### Enhancements

#### Expanded wheel coverage and performance improvements

This release includes:

- RHEL 8-compatible wheels.
- Restored macOS Python 3.10 `universal2` wheels.
- Improved UTF-16 handling through `simdutf`.
- Optimized `execute()` hot path.

**Performance impact**: Batch execution throughput improves because of hot path optimizations in the `execute()` method.

For more information, see [Installation](installation.md).

### Bug fixes

- Fixed authentication failures so they raise `mssql_python` DB-API exceptions instead of `RuntimeError`.
- Extended GIL release across blocking ODBC execution, fetch, transaction, and connection attribute calls.
- Fixed `executemany()` failures when decimal values change sign.
- Fixed inconsistent CP1252 `VARCHAR` decoding across platforms.
- Fixed `cursor.bulkcopy()` failures for empty strings in `NVARCHAR(MAX)` and `VARCHAR(MAX)` columns.

> [!NOTE]
> Version 1.7.0 was withdrawn due to publication issues. Use version 1.7.1 or later.

## mssql-python 1.6.0

**Release date**: April 2026

### Enhancements

#### Parser-based connection string sanitization

Connection string sanitization now uses a parser instead of regular expressions, so connection strings that contain special characters in password fields and braced values parse correctly.

For more information, see [Connection strings](connection-strings.md).

### Bug fixes

- Fixed GIL release during blocking ODBC connect and disconnect operations.
- Fixed `setinputsizes()` crashes with `SQL_DECIMAL` and `SQL_NUMERIC` hints.
- Fixed incorrect `fetchone()` behavior for ODBC catalog methods.
- Fixed invalid cursor state errors when `reset_cursor=False` is used.
- Fixed `executemany()` type hints for mapping-based parameter sequences.
- Added a path traversal guard for `setup_logging(log_file_path=...)`.

## mssql-python 1.5.0

**Release date**: April 2026

### New features

#### Apache Arrow fetch support

Three new cursor methods provide high-performance columnar data retrieval through the Arrow C Data Interface:

- `cursor.arrow()` returns a complete `pyarrow.Table`.
- `cursor.arrow_batch()` returns a single `pyarrow.RecordBatch`.
- `cursor.arrow_reader()` returns a `pyarrow.RecordBatchReader` for streaming.

These methods don't create a Python object for each value. For complete documentation, see [Apache Arrow integration](arrow-integration.md).

#### sql_variant type support

The driver now detects `sql_variant` columns at fetch time, resolves their underlying base type, and returns correctly typed Python values instead of raw bytes.

> [!NOTE]
> `sql_variant` columns use a streaming fetch path, which might have a slight performance impact compared to fixed-type columns.

For more information, see [Data type mappings](data-type-mappings.md).

#### Native UUID support

A new `native_uuid` setting controls whether `UNIQUEIDENTIFIER` columns are returned as `uuid.UUID` objects (default) or as pyodbc-compatible uppercase strings. Configure it at the module level or per connection.

For more information, see [Module configuration](module-configuration.md#native_uuid).

#### Row class public export

The `Row` class is now exported at the top level for type annotations.

For more information, see [Row objects](row-objects.md).

### Bug fixes

- Fixed false positive `?` detection inside bracketed identifiers, string literals, and comments.
- Fixed NULL parameter binding for `VARBINARY` columns (no longer raises implicit conversion errors).
- Fixed `datetime.time` values losing microseconds on round-trips for `TIME(1)` through `TIME(7)` columns.
- Fixed Arrow fetch path to correctly include fractional seconds for `TIME` columns.
- Fixed bulk copy with Microsoft Entra ID authentication methods (stale credential fields no longer cause validation errors).
- Cached Azure Identity credential instances at module level for improved authentication performance.

## mssql-python 1.4.0

**Release date**: February 2026

### New features

#### Bulk copy support

High-performance bulk data loading is now available through `cursor.bulkcopy()`. The method accepts options for `batch_size`, `timeout`, `column_mappings`, `keep_identity`, `check_constraints`, `table_lock`, `keep_nulls`, `fire_triggers`, and `use_internal_transaction`.

For more information, see [Bulk copy](bulk-copy.md).

### Improvements

- Performance optimizations for large result sets.
- Reduced memory usage during batch operations.
- Enhanced error messages for bulk copy failures.

<!-- markdownlint-disable MD024 -->

## mssql-python 1.3.0

**Release date**: January 2026

### New features

#### Settings class

Configure module-wide behavior through the new `Settings` class, which includes the `lowercase` setting for column names in `cursor.description`.

For more information, see [Module configuration](module-configuration.md).

### Improvements

- Better handling of connection timeout during Azure SQL failover.
- Improved compatibility with Python 3.13.

## mssql-python 1.2.0

**Release date**: January 2026

### New features

#### Schema discovery methods

New cursor methods explore database metadata: `tables()`, `columns()`, `primaryKeys()`, `foreignKeys()`, `procedures()`, `statistics()`, and `getTypeInfo()`.

For more information, see [Schema discovery](schema-discovery.md).

### Improvements

- Enhanced metadata caching for repeated schema queries.
- Better handling of computed columns in `columns()` results.

## mssql-python 1.1.0

**Release date**: December 2025

### New features

#### Custom output converters

Register custom functions to transform column values during fetch, with `add_output_converter()`, `get_output_converter()`, `remove_output_converter()`, and `clear_output_converters()`.

For more information, see [Custom type converters](custom-type-converters.md).

### Improvements

- Better error messages for type conversion failures.
- Support for converter functions that return `None`.

## mssql-python 1.0.0

**Release date**: November 2025

### Initial GA release

The first general availability release of mssql-python, Microsoft's native Python driver for SQL Server.

For more information, see [mssql-python driver](python-sql-driver-mssql-python.md).

#### Core features

- **DDBC architecture**: Direct Database Connectivity without requiring ODBC driver installation.
- **DB-API 2.0 compliance**: Standard Python database interface.
- **Connection pooling**: Built-in connection pool management.
- **Microsoft Entra authentication**: Full support for Azure identity-based authentication.
- **TLS encryption**: Secure connections with certificate validation.

#### Connection features

- 21 connection string keywords.
- 9 authentication modes (SQL, Windows, and 7 Microsoft Entra ID methods).
- Autocommit control.
- Execution methods: `execute()`, `executemany()`, and `batch_execute()`.
- Connection attributes through `set_attr()` and `getinfo()`.
- Context manager support.

#### Cursor features

- Standard fetch methods: `fetchone()`, `fetchmany()`, `fetchall()`.
- Extended methods: `fetchval()`, `skip()`.
- Execution methods: `execute()` and `executemany()`.
- Row objects with attribute and index access.
- Multiple result set navigation with `nextset()`.

#### Data type support

- All SQL Server native types.
- Python↔SQL type mappings.
- SQL type constants for explicit typing (for example, `mssql_python.SQL_DECIMAL`).
- NULL handling as Python `None`.

#### Transaction support

- Manual commit and rollback.
- Autocommit mode.
- Isolation level control.
- Deadlock detection and handling.

#### Authentication modes

| Mode | Description |
| ------ | ------------- |
| SQL Server authentication | Username and password |
| Windows authentication | `Trusted_Connection` |
| ActiveDirectoryDefault | `DefaultAzureCredential` |
| ActiveDirectoryInteractive | Browser-based sign-in |
| ActiveDirectoryDeviceCode | Device code flow |
| ActiveDirectoryPassword | Microsoft Entra username and password (deprecated; [uses ROPC](/entra/identity-platform/v2-oauth-ropc)) |
| ActiveDirectoryMSI | Managed identity |
| ActiveDirectoryServicePrincipal | Service principal |
| ActiveDirectoryIntegrated | Windows Kerberos |

## Upgrade

### From pyodbc

For detailed migration guidance, see [Migrate from pyodbc](migrate-from-pyodbc.md).  

Key differences:

- Both `?` (qmark) and `%(name)s` (pyformat) parameter styles are supported. Your existing `?` queries work without changes.
- No `callproc()` method. Use `EXECUTE` statements instead.
- Built-in connection pooling.
- No external ODBC driver dependency.

### From pymssql

For detailed migration guidance, see [Migrate from pymssql](migrate-from-pymssql.md).  

Key differences:

- Replace `%s` and `%d` parameter markers with `?` or `%(name)s`.
- Use a connection string instead of positional arguments.
- No FreeTDS dependency.
- Multiple concurrent cursors per connection.
- Row objects with attribute access replace `as_dict=True`.

### Between mssql-python versions

Upgrade the driver to get new features and fixes.  

```bash
pip install --upgrade mssql-python
```

Check the release notes for any breaking changes before upgrading production systems.

## Roadmap

For upcoming features and the development roadmap, see the [GitHub repository](https://github.com/microsoft/mssql-python).

## Related content

- [Microsoft Python Driver for SQL Server - mssql-python](python-sql-driver-mssql-python.md)
- [Support lifecycle for mssql-python](support-lifecycle.md)
- [Install mssql-python](installation.md)
- [GitHub releases](https://github.com/microsoft/mssql-python/releases)
