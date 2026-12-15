---
title: Framework Feature Support Matrix
description: Learn which Microsoft SQL driver capabilities Entity Framework Core, EF6, Dapper, Hibernate, GORM, sqlx, Prisma, Sequelize, TypeORM, Laravel, Doctrine, mssql-django, SQLAlchemy, and Active Record support.
author: mhyon
ms.author: mahyon
ms.reviewer: dlevy, davidengel
ms.date: 12/08/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
---
# Framework feature support matrix for Microsoft SQL

A framework, such as an object-relational mapper (ORM), runs on top of a driver. Your application can't always use every capability of that driver through the framework. This article shows, for each common framework, which driver capabilities it supports, supports under a condition, or doesn't expose.

To find the driver that a framework uses, see [Choose a framework or data access library](sql-connection-libraries.md#choose-a-framework-or-data-access-library). To check what the driver itself supports, see [Driver feature support matrix for Microsoft SQL](driver-feature-matrix.md).

## How to read the matrix

Each language has one table. Rows are driver capabilities and columns are frameworks. Every cell has one of these values:

- **Yes** means you can use the capability through the framework's normal API.
- **Partial** means you can use the capability only under a condition, for example through raw SQL, an extra package, or a custom type handler.
- **No** means the driver supports the capability but the framework doesn't expose it. You can usually still call the driver directly from the same application.
- **Driver doesn't support** means the driver under the framework doesn't support the capability and the framework doesn't work around it. See the [driver feature support matrix](driver-feature-matrix.md).

When a cell value is a link, select it to go to the note for that capability. The note has one entry for each framework and tells you how to use the capability or what to do instead.

Frameworks change often. Each section lists the versions checked. A newer version might support more.

## .NET

Versions checked: Entity Framework Core 10, Entity Framework 6.5.2, and Dapper 2.1.100, all with Microsoft.Data.SqlClient. For driver support, see the [.NET drivers table](driver-feature-matrix.md#table1).

| Capability | Entity Framework Core | Entity Framework 6 | Dapper |
| --- | --- | --- | --- |
| Bulk copy | [No](#net-bulk-copy) | [No](#net-bulk-copy) | [No](#net-bulk-copy) |
| Table-valued parameters (TVP) | [Partial](#net-tvp) | [Partial](#net-tvp) | [Yes](#net-tvp) |
| JSON data type | [Partial](#net-json) | No | [Partial](#net-json) |
| Vector (float32) data type | [Yes](#net-vector-float32) | No | [Partial](#net-vector-float32) |
| Vector (float16) data type | [No](#net-vector-float16) | No | [Partial](#net-vector-float16) |
| Always Encrypted | [Partial](#net-always-encrypted) | [Partial](#net-always-encrypted) | [Yes](#net-always-encrypted) |
| Multiple Active Result Sets (MARS) | Yes | Yes | Yes |
| Spatial data types | [Partial](#net-spatial) | [Partial](#net-spatial) | [Partial](#net-spatial) |
| Asynchronous programming | Yes | Yes | Yes |
| Microsoft Entra authentication | Yes | Yes | Yes |
| Retry logic | [Yes](#net-retry) | [Yes](#net-retry) | [No](#net-retry) |

### .NET notes

<a id="net-bulk-copy"></a>

**Bulk copy**

- **Entity Framework Core:** `SaveChanges` sends batched SQL statements. See [Efficient updating](/ef/core/performance/efficient-updating).
- **Entity Framework 6:** `SaveChanges` sends one statement for each row.
- **Dapper:** Passing a collection to `Execute` runs the command once for each item. See [Execute a command multiple times](https://github.com/DapperLib/Dapper#execute-a-command-multiple-times).
- **All three:** For bulk loads, call [SqlBulkCopy](ado-net/sql/bulk-copy-operations-sql-server.md) directly.

<a id="net-tvp"></a>

**Table-valued parameters (TVP)**

- **Entity Framework Core and Entity Framework 6:** Neither maps TVPs. Pass a `SqlParameter` with `SqlDbType.Structured` through a raw SQL query. See [SQL queries in EF Core](/ef/core/querying/sql-queries) and [Raw SQL queries in EF6](/ef/ef6/querying/raw-sql).
- **Dapper:** Pass the table with `AsTableValuedParameter`.

<a id="net-json"></a>

**JSON data type**

- **Entity Framework Core:** EF Core 10 maps JSON to the **json** type when you configure the provider with `UseAzureSql`, or with compatibility level 170 and later. Otherwise the default is **nvarchar(max)**. `HasColumnType` overrides the default for a property. See [What's new in EF Core 10](/ef/core/what-is-new/ef-core-10.0/whatsnew).
- **Dapper:** Register a [type handler](https://github.com/DapperLib/Dapper#type-handlers) that sets `SqlDbType.Json` on the parameter.

<a id="net-vector-float32"></a>

**Vector (float32) data type**

- **Entity Framework Core:** Map properties as `SqlVector<float>` and query with `EF.Functions.VectorDistance`. See [Vector search in the SQL Server provider](/ef/core/providers/sql-server/vector-search).
- **Dapper:** Register a type handler for `SqlVector<float>`.

> [!CAUTION]
> In Dapper without a type handler, a `SqlVector<float>` parameter throws an exception, but reading a **vector** column into a `SqlVector<float>` property silently returns an empty vector. Register the type handler before you read vector columns.

<a id="net-vector-float16"></a>

**Vector (float16) data type**

- **Entity Framework Core:** EF Core 10 references Microsoft.Data.SqlClient 6.1, which doesn't support float16 vectors. Track [dotnet/efcore issue 37775](https://github.com/dotnet/efcore/issues/37775).
- **Dapper:** Register a type handler for `SqlVector<Half>`. This requires Microsoft.Data.SqlClient 8.0 on .NET 10. See the [Microsoft.Data.SqlClient release notes](ado-net/microsoft-data-sql-client-release-notes.md).

<a id="net-always-encrypted"></a>

**Always Encrypted**

- **Entity Framework Core and Entity Framework 6:** Both inline constants from LINQ queries as literals, which fail against encrypted columns. Use variables instead of constants so the query sends parameters. Migrations can't configure encrypted columns, so add them with raw SQL in the migration. For EF Core, track [dotnet/efcore issue 37037](https://github.com/dotnet/efcore/issues/37037). For EF6, see [Using Always Encrypted with Entity Framework 6](https://techcommunity.microsoft.com/blog/sqlserver/using-always-encrypted-with-entity-framework-6/384433).
- **Dapper:** Pass string parameters as `DbString` with a `Length` that exactly matches the column. Set `IsAnsi` to `true` for **char** and **varchar** columns, and set `IsFixedLength` to `true` for **char** and **nchar** columns. Otherwise the parameter type doesn't match the encrypted column.

<a id="net-spatial"></a>

**Spatial data types**

- **Entity Framework Core:** Install the `Microsoft.EntityFrameworkCore.SqlServer.NetTopologySuite` package and call `UseNetTopologySuite`. See [Spatial data in the SQL Server provider](/ef/core/providers/sql-server/spatial).
- **Entity Framework 6 and Dapper:** Install the `Microsoft.SqlServer.Types` package. See [Spatial support in EF6](/ef/ef6/fundamentals/providers/spatial-support).

<a id="net-retry"></a>

**Retry logic**

- **Entity Framework Core:** `UseAzureSql` turns on the retrying execution strategy by default. With `UseSqlServer`, call `EnableRetryOnFailure`. See [Connection resiliency](/ef/core/miscellaneous/connection-resiliency).
- **Entity Framework 6:** Use `SqlAzureExecutionStrategy`. See [Connection resiliency and retry logic](/ef/ef6/fundamentals/connection-resiliency/retry-logic).
- **Dapper:** Dapper doesn't retry. Use [SqlClient configurable retry logic](ado-net/configurable-retry-logic-sqlclient-introduction.md) on the connection, or a library such as Polly.

## Java

Versions checked: Hibernate ORM 7.4.18 with Microsoft JDBC Driver for SQL Server. For driver support, see the [ODBC, JDBC, and OLE DB drivers table](driver-feature-matrix.md#table2).

| Capability | Hibernate ORM |
| --- | --- |
| Bulk copy | [Partial](#java-bulk-copy) |
| Table-valued parameters (TVP) | [No](#java-tvp) |
| JSON data type | [No](#java-json) |
| Vector (float32) data type | [Partial](#java-vector-float32) |
| Vector (float16) data type | No |
| Always Encrypted | Yes |
| Multiple Active Result Sets (MARS) | Driver doesn't support |
| Spatial data types | [Partial](#java-spatial) |
| Asynchronous programming | Driver doesn't support |
| Microsoft Entra authentication | Yes |
| Retry logic | [Partial](#java-retry) |

### Java notes

<a id="java-bulk-copy"></a>

**Bulk copy**

- **Hibernate ORM:** Set `useBulkCopyForBatchInsert=true` in the connection URL and set `hibernate.jdbc.batch_size`. The driver then sends batched inserts with the bulk copy API. See [Use bulk copy API for batch insert operation](jdbc/use-bulk-copy-api-batch-insert-operation.md). By default, these inserts skip CHECK constraints and insert triggers, and replace explicit nulls with column defaults. To check constraints, fire triggers, and keep nulls, also set [`bulkCopyForBatchInsertCheckConstraints`](jdbc/setting-the-connection-properties.md#bulkcopyforbatchinsertcheckconstraints), [`bulkCopyForBatchInsertFireTriggers`](jdbc/setting-the-connection-properties.md#bulkcopyforbatchinsertfiretriggers), and [`bulkCopyForBatchInsertKeepNulls`](jdbc/setting-the-connection-properties.md#bulkcopyforbatchinsertkeepnulls) to `true`.

<a id="java-tvp"></a>

**Table-valued parameters (TVP)**

- **Hibernate ORM:** Hibernate doesn't map TVPs. Call the driver from `Session.doWork`. See [Use table-valued parameters](jdbc/using-table-valued-parameters.md).

<a id="java-json"></a>

**JSON data type**

- **Hibernate ORM:** Hibernate maps JSON attributes to **nvarchar(max)**, not the **json** type.

<a id="java-vector-float32"></a>

**Vector (float32) data type**

- **Hibernate ORM:** Add the `hibernate-vector` module and use the SQL Server dialect for version 17 or later.

<a id="java-spatial"></a>

**Spatial data types**

- **Hibernate ORM:** Add the `hibernate-spatial` module.

<a id="java-retry"></a>

**Retry logic**

- **Hibernate ORM:** Hibernate doesn't retry. Use the driver's `connectRetryCount` for connections, and `retryExec` and `retryConn` for configurable retry rules. See [Configurable retry logic](jdbc/configurable-retry-logic.md).

## Go

Versions checked: GORM 1.31.2 with the `gorm.io/driver/sqlserver` 1.6.4 dialect, and sqlx 1.4.0, both with go-mssqldb 1.9.6. For driver support, see the [PHP, Node.js, Python, and Go drivers table](driver-feature-matrix.md#table3).

| Capability | GORM | sqlx |
| --- | --- | --- |
| Bulk copy | [No](#go-bulk-copy) | [Yes](#go-bulk-copy) |
| Table-valued parameters (TVP) | [Partial](#go-tvp) | Yes |
| JSON data type | Driver doesn't support | Driver doesn't support |
| Vector (float32) data type | Driver doesn't support | Driver doesn't support |
| Vector (float16) data type | Driver doesn't support | Driver doesn't support |
| Always Encrypted | [Yes](#go-always-encrypted) | [Yes](#go-always-encrypted) |
| Multiple Active Result Sets (MARS) | Driver doesn't support | Driver doesn't support |
| Spatial data types | [Partial](#go-spatial) | [Partial](#go-spatial) |
| Asynchronous programming | [Yes](#go-async) | [Yes](#go-async) |
| Microsoft Entra authentication | [Yes](#go-entra) | Yes |
| Retry logic | [No](#go-retry) | [No](#go-retry) |

### Go notes

<a id="go-bulk-copy"></a>

**Bulk copy**

- **GORM:** GORM doesn't use bulk copy. Get the `*sql.DB` with `db.DB()` and call `mssql.CopyIn`. See [Bulk operations](golang/bulk-operations.md).
- **sqlx:** Prepare `mssql.CopyIn` with `Preparex`.

<a id="go-tvp"></a>

**Table-valued parameters (TVP)**

- **GORM:** Pass an `mssql.TVP` value through raw SQL with `db.Exec` or `db.Raw`. See [Table-valued parameters](golang/table-valued-parameters.md).

<a id="go-always-encrypted"></a>

**Always Encrypted**

- **GORM and sqlx:** Both pass the driver's connection settings through. See [Always Encrypted](golang/always-encrypted.md).

<a id="go-spatial"></a>

**Spatial data types**

- **GORM and sqlx:** Neither maps spatial types. Read and write values as Well-Known Text (WKT) with `STGeomFromText` and `STAsText` in SQL.

<a id="go-async"></a>

**Asynchronous programming**

- **GORM and sqlx:** Go uses goroutines and `context.Context` instead of an async API. Use `WithContext` in GORM and the context methods in sqlx.

<a id="go-entra"></a>

**Microsoft Entra authentication**

- **GORM:** Set `DriverName` to `azuresql` in the dialect config, or pass an existing connection in `Conn`. See [Microsoft Entra authentication](golang/entra-authentication.md).

<a id="go-retry"></a>

**Retry logic**

- **GORM and sqlx:** Neither GORM, sqlx, nor go-mssqldb retries transient errors. Add retry in your application. See [Error handling](golang/error-handling.md).

## Node.js

Versions checked: Prisma ORM 7.10.1, Sequelize 7.0.0-alpha.48, and TypeORM 1.1.3, with node-mssql 12.8.3 and Tedious 20.4. Sequelize 7 is in alpha. The stable Sequelize release is version 6. For driver support, see the [PHP, Node.js, Python, and Go drivers table](driver-feature-matrix.md#table3).

| Capability | Prisma ORM | Sequelize | TypeORM |
| --- | --- | --- | --- |
| Bulk copy | [No](#node-bulk-copy) | [No](#node-bulk-copy) | [No](#node-bulk-copy) |
| Table-valued parameters (TVP) | [No](#node-tvp) | [No](#node-tvp) | [Partial](#node-tvp) |
| JSON data type | Driver doesn't support | Driver doesn't support | Driver doesn't support |
| Vector (float32) data type | Driver doesn't support | Driver doesn't support | [Yes](#node-vector-float32) |
| Vector (float16) data type | Driver doesn't support | Driver doesn't support | Driver doesn't support |
| Always Encrypted | Driver doesn't support | Driver doesn't support | Driver doesn't support |
| Multiple Active Result Sets (MARS) | Driver doesn't support | Driver doesn't support | Driver doesn't support |
| Spatial data types | [No](#node-spatial) | [No](#node-spatial) | [Yes](#node-spatial) |
| Asynchronous programming | Yes | Yes | Yes |
| Microsoft Entra authentication | Yes | Yes | Yes |
| Retry logic | [No](#node-retry) | [Partial](#node-retry) | [No](#node-retry) |

### Node.js notes

<a id="node-bulk-copy"></a>

**Bulk copy**

- **Prisma ORM, Sequelize, and TypeORM:** None of the three uses the Tedious bulk load API. Create a Tedious or node-mssql connection and use its bulk load for large inserts. See [Node.js driver for Microsoft SQL - Tedious](node-js/tedious/node-js-driver-for-sql-server.md).

<a id="node-tvp"></a>

**Table-valued parameters (TVP)**

- **Prisma ORM and Sequelize:** Neither maps TVPs. Call node-mssql or Tedious directly.
- **TypeORM:** Pass an `mssql.Table` through `dataSource.query`.

<a id="node-vector-float32"></a>

**Vector (float32) data type**

- **TypeORM:** Declare the column with type `vector` and a `length` for the number of dimensions. TypeORM sends number arrays as JSON text and parses the JSON it reads back, so it doesn't need driver vector support. TypeORM can't declare float16 vector columns.

<a id="node-spatial"></a>

**Spatial data types**

- **Prisma ORM and Sequelize:** Neither maps **geometry** or **geography** columns.
- **TypeORM:** TypeORM reads and writes **geometry** and **geography** values as WKT. See the [TypeORM SQL Server driver](https://typeorm.io/docs/drivers/microsoft-sqlserver).

<a id="node-retry"></a>

**Retry logic**

- **Prisma ORM and TypeORM:** Neither retries transient errors. Add retry in your application. See [Prisma SQL Server support](https://www.prisma.io/docs/orm/v7/core-concepts/supported-databases/sql-server).
- **Sequelize:** Sequelize has a `retry` option, but the default `retry.match` list only covers SQLite errors, and numeric error codes in the list never match. Add an arrow function to `retry.match` that returns `true` when `err.cause?.number` is a SQL Server transient error number. Use an arrow function, because the retry library treats a regular function as an error class. See [Sequelize for SQL Server](https://sequelize.org/docs/v7/databases/mssql/).

## PHP

Versions checked: Laravel `illuminate/database` 13.45.0, Doctrine DBAL 4.6.0, and Doctrine ORM 3.8.0, with Microsoft Drivers for PHP for SQL Server 5.14.0. For driver support, see the [PHP, Node.js, Python, and Go drivers table](driver-feature-matrix.md#table3).

| Capability | Laravel Eloquent | Doctrine DBAL and ORM |
| --- | --- | --- |
| Bulk copy | Driver doesn't support | Driver doesn't support |
| Table-valued parameters (TVP) | [Partial](#php-tvp) | [Partial](#php-tvp) |
| JSON data type | Driver doesn't support | Driver doesn't support |
| Vector (float32) data type | [Driver doesn't support](#php-vector) | Driver doesn't support |
| Vector (float16) data type | [Driver doesn't support](#php-vector) | Driver doesn't support |
| Always Encrypted | [Yes](#php-always-encrypted) | [Partial](#php-always-encrypted) |
| Multiple Active Result Sets (MARS) | [Yes](#php-mars) | [Yes](#php-mars) |
| Spatial data types | [Partial](#php-spatial) | [Partial](#php-spatial) |
| Asynchronous programming | Driver doesn't support | Driver doesn't support |
| Microsoft Entra authentication | [Partial](#php-entra) | [Partial](#php-entra) |
| Retry logic | [Partial](#php-retry) | [No](#php-retry) |

### PHP notes

<a id="php-tvp"></a>

**Table-valued parameters (TVP)**

- **Laravel Eloquent:** Get the PDO object with `DB::connection()->getPdo()` and bind the TVP with `PDO::PARAM_LOB`. See [Use table-valued parameters](php/use-table-valued-parameters.md).
- **Doctrine DBAL and ORM:** With the `pdo_sqlsrv` driver, get the PDO object with `getNativeConnection()` and bind with `PDO::PARAM_LOB`. With the `sqlsrv` driver, binding a TVP array works, but Doctrine doesn't document it.

<a id="php-vector"></a>

**Vector data types**

- **Laravel Eloquent:** The schema builder's `vector()` column throws an exception on SQL Server.

<a id="php-always-encrypted"></a>

**Always Encrypted**

- **Laravel Eloquent:** Set `column_encryption` and the `key_store_*` keys in the connection config. Laravel passes them to the driver, although the Laravel docs don't list them. See [SqlServerConnector](https://github.com/laravel/framework/blob/v13.45.0/src/Illuminate/Database/Connectors/SqlServerConnector.php).
- **Doctrine DBAL and ORM:** Pass the driver's Always Encrypted connection options in `driverOptions`. See [Doctrine DBAL configuration](https://www.doctrine-project.org/projects/doctrine-dbal/en/4.6/reference/configuration.html#pdo-sqlsrv-sqlsrv).

<a id="php-mars"></a>

**Multiple Active Result Sets (MARS)**

- **Laravel Eloquent and Doctrine DBAL and ORM:** The driver turns on MARS by default, and both frameworks keep the default.

<a id="php-spatial"></a>

**Spatial data types**

- **Laravel Eloquent:** Laravel creates **geometry** and **geography** columns, but you read and write values with raw `STGeomFromText` and `STAsText`. See [Laravel column types](https://laravel.com/docs/13.x/migrations#available-column-types).
- **Doctrine DBAL and ORM:** Doctrine has no built-in spatial type. Read and write values with raw `STGeomFromText` and `STAsText`. See [Doctrine DBAL types](https://www.doctrine-project.org/projects/doctrine-dbal/en/4.6/reference/types.html).

<a id="php-entra"></a>

**Microsoft Entra authentication**

- **Laravel Eloquent:** Laravel passes the `authentication` config key to the driver, but it has no config key for an access token.
- **Doctrine DBAL and ORM:** Access token authentication works only with the `sqlsrv` driver. Other methods work through `driverOptions`.

<a id="php-retry"></a>

**Retry logic**

- **Laravel Eloquent:** Laravel reconnects once after a lost connection, and retries deadlocks when you pass `attempts` to `DB::transaction`. It doesn't recognize Azure SQL transient error numbers. See [Database transactions](https://laravel.com/docs/13.x/database#database-transactions).
- **Doctrine DBAL and ORM:** Doctrine doesn't retry. Add retry in your application.

## Python

Versions checked: mssql-django 2.0.0 and SQLAlchemy 2.1.10, each with mssql-python 1.19.0 and with pyodbc 5.5.0. Both frameworks can run on either driver, so each has two columns. For mssql-python support, see the [PHP, Node.js, Python, and Go drivers table](driver-feature-matrix.md#table3). pyodbc uses the [Microsoft ODBC Driver for SQL Server](driver-feature-matrix.md#table2).

| Capability | mssql-django with mssql-python | mssql-django with pyodbc | SQLAlchemy with mssql-python | SQLAlchemy with pyodbc |
| --- | --- | --- | --- | --- |
| Bulk copy | [No](#python-bulk-copy) | [Driver doesn't support](#python-bulk-copy) | [No](#python-bulk-copy) | [Driver doesn't support](#python-bulk-copy) |
| Table-valued parameters (TVP) | [Partial](#python-tvp) | [Partial](#python-tvp) | [Partial](#python-tvp) | [Partial](#python-tvp) |
| JSON data type | [Driver doesn't support](#python-json) | [Driver doesn't support](#python-json) | [Driver doesn't support](#python-json) | [Driver doesn't support](#python-json) |
| Vector (float32) data type | [Partial](#python-vector) | [Partial](#python-vector) | [Partial](#python-vector) | [Partial](#python-vector) |
| Vector (float16) data type | [Driver doesn't support](#python-vector) | [Partial](#python-vector) | [Driver doesn't support](#python-vector) | [Partial](#python-vector) |
| Always Encrypted | Driver doesn't support | [Yes](#python-always-encrypted) | Driver doesn't support | [Partial](#python-always-encrypted) |
| Multiple Active Result Sets (MARS) | Driver doesn't support | Yes | Driver doesn't support | [Partial](#python-mars) |
| Spatial data types | [Partial](#python-spatial) | [Partial](#python-spatial) | [Partial](#python-spatial) | [Partial](#python-spatial) |
| Asynchronous programming | [Partial](#python-async) | [Partial](#python-async) | Driver doesn't support | [Partial](#python-async) |
| Microsoft Entra authentication | [Yes](#python-entra) | [Yes](#python-entra) | [Yes](#python-entra) | [Yes](#python-entra) |
| Retry logic | [Partial](#python-retry) | [Partial](#python-retry) | [No](#python-retry) | [No](#python-retry) |

### Python notes

<a id="python-bulk-copy"></a>

**Bulk copy**

- **mssql-django and SQLAlchemy:** Neither framework uses the driver's bulk copy. Django's `bulk_create` and SQLAlchemy's `insert` with many rows send batched `INSERT` statements. See [Bulk operations in mssql-django](python/mssql-django/bulk-operations.md).
- **With mssql-python:** For bulk loads, call the driver's bulk copy directly.
- **With pyodbc:** pyodbc doesn't expose the ODBC bulk copy API. Set `fast_executemany` on the pyodbc cursor to send inserts as parameter arrays.

<a id="python-tvp"></a>

**Table-valued parameters (TVP)**

- **mssql-django:** Django doesn't map TVPs. Use a raw cursor and pass the driver's TVP value. See [Raw SQL in mssql-django](python/mssql-django/raw-sql.md).
- **SQLAlchemy:** SQLAlchemy doesn't map TVPs. Use `exec_driver_sql` and pass the driver's TVP value.
- **With mssql-python:** The driver's TVP value is a `TableValuedParameter`. See [Table-valued parameters](python/mssql-python/stored-procedures.md#table-valued-parameters).

<a id="python-json"></a>

**JSON data type**

- **mssql-django and SQLAlchemy:** Neither driver supports the **json** type. Django's `JSONField` and SQLAlchemy's `JSON` type store JSON in **nvarchar(max)**. See [JSONField in mssql-django](python/mssql-django/json-field.md).

<a id="python-vector"></a>

**Vector data types**

- **With mssql-python:** mssql-python 1.19.0 and later versions support float32 vectors with the `Vector` class, but neither framework maps them. Pass a `Vector` value through a raw cursor in Django, or through `exec_driver_sql` in SQLAlchemy. Add `VectorTypeSupport=v1` to the connection string. Float16 vectors require ODBC Driver 18.7.1.1 or later, and mssql-python 1.19.0 bundles ODBC Driver 18.6.2.2. See [Enable vector support](odbc/vector-data-type.md#enable-vector-support).
- **With pyodbc:** The ODBC driver supports vectors, but neither framework maps them. Pass vector values as JSON text in raw SQL.

<a id="python-always-encrypted"></a>

**Always Encrypted**

- **mssql-django with pyodbc:** mssql-django passes `ColumnEncryption=Enabled` from its options. See [Always Encrypted in mssql-django](python/mssql-django/always-encrypted.md).
- **SQLAlchemy with pyodbc:** Add `ColumnEncryption=Enabled` to the connection URL, which passes it to the ODBC connection string.

<a id="python-mars"></a>

**Multiple Active Result Sets (MARS)**

- **SQLAlchemy with pyodbc:** Add `MARS_Connection=Yes` to the connection URL.

<a id="python-spatial"></a>

**Spatial data types**

- **mssql-django and SQLAlchemy:** Neither framework maps **geometry** or **geography** columns. Read and write values as WKT with `STGeomFromText` and `STAsText` in SQL. See [Data type mappings in mssql-django](python/mssql-django/data-type-mappings.md).

<a id="python-async"></a>

**Asynchronous programming**

- **mssql-django:** On either driver, Django's async ORM calls run in a thread with `sync_to_async`.
- **SQLAlchemy with pyodbc:** The `mssql+aioodbc` dialect runs pyodbc calls in a thread pool.

<a id="python-entra"></a>

**Microsoft Entra authentication**

- **mssql-django:** Pass a token in the `TOKEN` option or set the `Authentication` keyword. See [Microsoft Entra authentication in mssql-django](python/mssql-django/microsoft-entra-authentication.md).
- **SQLAlchemy:** Pass the `Authentication` keyword or a token through the connection. See [SQLAlchemy integration](python/mssql-python/sqlalchemy-integration.md).

<a id="python-retry"></a>

**Retry logic**

- **mssql-django:** mssql-django retries only when it opens a connection. `connection_retries` defaults to 5. It doesn't retry queries. See [Retry logic in mssql-django](python/mssql-django/retry-logic.md).
- **SQLAlchemy:** SQLAlchemy doesn't retry. `pool_pre_ping` checks a pooled connection before use, but it doesn't retry a failed query.

## Ruby

Versions checked: Active Record SQL Server Adapter 8.1.5 with Rails 8.1.1 and TinyTDS 3.4.1. TinyTDS isn't in the driver feature support matrix, so **Driver doesn't support** cells in this table come from the TinyTDS and FreeTDS source. See [Ruby driver for SQL Server](ruby/ruby-driver-for-sql-server.md).

| Capability | Active Record SQL Server Adapter |
| --- | --- |
| Bulk copy | Driver doesn't support |
| Table-valued parameters (TVP) | Driver doesn't support |
| JSON data type | Driver doesn't support |
| Vector (float32) data type | Driver doesn't support |
| Vector (float16) data type | Driver doesn't support |
| Always Encrypted | Driver doesn't support |
| Multiple Active Result Sets (MARS) | Driver doesn't support |
| Spatial data types | [Partial](#ruby-spatial) |
| Asynchronous programming | [Partial](#ruby-async) |
| Microsoft Entra authentication | [Driver doesn't support](#ruby-entra) |
| Retry logic | [Partial](#ruby-retry) |

### Ruby notes

<a id="ruby-spatial"></a>

**Spatial data types**

- **Active Record SQL Server Adapter:** The adapter doesn't map **geometry** or **geography** columns. Read and write values as WKT with `STGeomFromText` and `STAsText` in SQL.

<a id="ruby-async"></a>

**Asynchronous programming**

- **Active Record SQL Server Adapter:** `load_async` runs a query on a background thread. TinyTDS has no async API.

<a id="ruby-entra"></a>

**Microsoft Entra authentication**

- **Active Record SQL Server Adapter:** TinyTDS doesn't support Microsoft Entra authentication. Use SQL authentication.

<a id="ruby-retry"></a>

**Retry logic**

- **Active Record SQL Server Adapter:** Rails reconnects and retries with `connection_retries`, but the adapter doesn't treat Azure SQL error 40613 as retryable. See the [Active Record SQL Server Adapter](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter).

## Related content

- [Driver feature support matrix for Microsoft SQL](driver-feature-matrix.md)
- [Microsoft SQL drivers and frameworks](sql-connection-libraries.md)
