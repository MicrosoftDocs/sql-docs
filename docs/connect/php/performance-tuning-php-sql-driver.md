---
title: Performance Tuning for the Microsoft Drivers for PHP for SQL Server
description: Optimize connection management, query patterns, batching, and memory use in PHP applications that connect to SQL Server, Azure SQL, and SQL database in Microsoft Fabric.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
---

# Performance tuning for the Microsoft Drivers for PHP for SQL Server

[!INCLUDE [Driver_PHP_Download](../../includes/driver_php_download.md)]

This article covers how to write fast PHP code against SQL Server, Azure SQL Database, Azure SQL Managed Instance, Azure Synapse Analytics, and SQL database in Microsoft Fabric. The guidance applies to both SQLSRV and PDO_SQLSRV, which call the same Microsoft ODBC Driver for SQL Server. The examples use PDO_SQLSRV. Each section links to the SQLSRV equivalent where one exists.

## Start with the highest-impact changes

If you can only make three changes, make these changes:

- **Enable connection pooling.** Each new connection costs a Transmission Control Protocol (TCP) handshake, a Transport Layer Security (TLS) handshake, and a login before the first query runs. A pooled connection skips that work. For more information, see [Manage connections efficiently](#manage-connections-efficiently).
- **Fetch only the columns and rows you need.** Every extra column and row costs server reads, network transfer, and PHP memory. For more information, see [Query only what you need](#query-only-what-you-need).
- **Use table-valued parameters for bulk inserts.** A table-valued parameter (TVP) sends a set of rows in one round trip instead of one round trip per row. For more information, see [Insert data efficiently](#insert-data-efficiently).

## Manage connections efficiently

Opening a connection is one of the most expensive things the driver does, so connection handling is the first place to look when requests are slow.

### Enable connection pooling

Pooling keeps the ODBC connection open in the ODBC Driver Manager after your script closes it, and hands it to the next connection request that uses the same connection string. Pooling works the same way for both APIs, but it differs by platform.

**Windows**: The Windows ODBC Driver Manager pools connections by default. To force a new physical connection, set `ConnectionPooling` to `false` in SQLSRV, or add `ConnectionPooling=0` to the PDO_SQLSRV data source name (DSN). The driver resets the session state of a pooled connection before reuse.

**Linux and macOS**: unixODBC pools connections only when you turn it on, or when PHP loads the PDO_ODBC extension, which turns on pooling for the whole process. Set `Pooling=Yes` in the `[ODBC]` section of `odbcinst.ini`, and set a positive `CPTimeout` in the driver section:

```ini
[ODBC]
Pooling=Yes

[ODBC Driver 18 for SQL Server]
Description=Microsoft ODBC Driver 18 for SQL Server
Driver=/opt/microsoft/msodbcsql18/lib64/libmsodbcsql-18.<version>.so.1.1
CPTimeout=120
```

Find the library path with `odbcinst -q -d -n "ODBC Driver 18 for SQL Server"`. The file name includes the driver version and changes with each release.

`CPTimeout` is the number of seconds an idle connection stays in the pool. Set it long enough to cover the usual gap between requests, and short enough that connections to a server that failed over are retired.

With unixODBC pooling on, the `ConnectionPooling` option doesn't turn pooling off, and the session state of a pooled connection isn't reset. Temporary tables and `SET` options carry over to the next request. If SQLSRV closes a connection with a transaction open, the transaction rolls back, but the connection stays in manual-commit mode, so the next request's changes roll back when it closes the connection. Commit or roll back transactions and drop temporary tables before you close the connection. For the details and a sample that shows reuse on each platform, see [Connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md).

### Understand the first-query cost

Multiple Active Result Sets (MARS) is on by default in both extensions. With MARS and pooling both on, resetting the connection takes longer on the first query, and the driver might not apply the query timeout to that first query. Later queries use the timeout. If you set a short timeout on a pooled workload, allow for the first query, or turn MARS off with `MultipleActiveResultSets=false` if you don't need it. For more information, see [Connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md).

### Persistent PDO connections aren't supported

PDO_SQLSRV rejects `PDO::ATTR_PERSISTENT`. Setting it in the constructor throws:

```output
SQLSTATE[IMSSP]: An unsupported attribute was designated on the PDO object.
```

Use [ODBC connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md) for reuse across requests. It works for both PDO_SQLSRV and SQLSRV, and `CPTimeout` retires idle connections.

### Reuse the connection within a request

Getting a connection from the pool still costs work in the ODBC Driver Manager, and on Windows a session reset. Open one connection per request and pass it to every function that needs it.

> [!TIP]
> A dependency-injection container or a lazy accessor is enough. Avoid calling `new PDO(...)` or `sqlsrv_connect` in the middle of a request handler.

## Query only what you need

The less data a query returns, the less the server reads, the network carries, and PHP stores.

### Select only the columns you use

`SELECT *` returns every column, including **varchar(max)** and **varbinary(max)** columns that can be far larger than the data you use. Name the columns:

```php
<?php
// Slow: fetches all columns, including any large value columns
$stmt = $conn->query("SELECT * FROM dbo.Products");

// Fast: fetches only the two columns the caller uses
$stmt = $conn->query("SELECT ProductID, Name FROM dbo.Products");
```

### Fetch only the rows you need

Filter on the server. Don't fetch a full table into PHP to filter it in a loop.

```php
<?php
// Slow: transfers every row to PHP, then filters
$rows = $conn->query("SELECT * FROM dbo.Orders")->fetchAll(PDO::FETCH_ASSOC);
$recent = array_filter($rows, fn($r) => $r["OrderDate"] > "2026-01-01");

// Fast: filters on the server
$stmt = $conn->prepare("SELECT OrderID, CustomerID, Total FROM dbo.Orders WHERE OrderDate > ?");
$stmt->execute(["2026-01-01"]);
$recent = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

### Paginate large result sets

For a list view that shows a page of rows out of millions, return one page at a time with `OFFSET ... FETCH`:

```php
<?php
function fetchPage(PDO $conn, int $page, int $pageSize): array {
    $stmt = $conn->prepare(
        "SELECT OrderID, CustomerID, Total
         FROM dbo.Orders
         ORDER BY OrderID
         OFFSET ? ROWS FETCH NEXT ? ROWS ONLY"
    );
    // execute([...]) binds values as strings, and SQL Server rejects a string
    // row count for OFFSET and FETCH. Bind the values as integers.
    $stmt->bindValue(1, ($page - 1) * $pageSize, PDO::PARAM_INT);
    $stmt->bindValue(2, $pageSize, PDO::PARAM_INT);
    $stmt->execute();
    return $stmt->fetchAll(PDO::FETCH_ASSOC);
}
```

If you pass the values to `execute()` instead, SQL Server returns error 1060: `The number of rows provided for a TOP or FETCH clauses row count parameter must be an integer.`

### Choose the right fetch method

- Use `fetch(PDO::FETCH_ASSOC)` in a loop to process one row at a time without holding the whole set in memory.
- Use `fetchAll(PDO::FETCH_ASSOC)` when the caller needs the whole set, for example to render a full JSON response.
- Use `fetchColumn()` when you need a single value, such as the result of `COUNT`, `SUM`, or `MAX`.
- Use `PDO::FETCH_KEY_PAIR` or `PDO::FETCH_UNIQUE` to build lookup arrays without a second pass.

For SQLSRV, `sqlsrv_fetch_array` fetches one row per call. For more information, see [Retrieve data](retrieving-data.md).

### Prefer `SET NOCOUNT ON` in stored procedures and batches

By default, SQL Server sends the `DONE_IN_PROC` message with the row count after each statement in a stored procedure. `SET NOCOUNT ON` stops those messages. PHP code rarely reads them, so turning them off saves network traffic in procedures that run many statements. For more information, see [SET NOCOUNT](../../t-sql/statements/set-nocount-transact-sql.md).

```sql
CREATE OR ALTER PROCEDURE dbo.ProcessOrder
    @OrderID INT
AS
BEGIN
    SET NOCOUNT ON;

    UPDATE dbo.Inventory SET Stock = Stock - 1 WHERE ProductID IN (SELECT ProductID FROM dbo.OrderLines WHERE OrderID = @OrderID);
    UPDATE dbo.Orders SET Status = 'Processed' WHERE OrderID = @OrderID;
END;
```

## Insert data efficiently

Choose the insert method by how many rows you're moving.

### Fewer than about 100 rows: Prepared statement in a loop

For a small set of rows, execute one prepared statement in a loop:

```php
<?php
$stmt = $conn->prepare("INSERT INTO dbo.Products (Name, Price) VALUES (?, ?)");
foreach ($products as $p) {
    $stmt->execute([$p["name"], $p["price"]]);
}
```

Each `execute()` is one round trip. Wrap the loop in a transaction so the rows commit together. In autocommit mode, SQL Server commits and flushes the transaction log after every row.

```php
<?php
$conn->beginTransaction();
try {
    $stmt = $conn->prepare("INSERT INTO dbo.Products (Name, Price) VALUES (?, ?)");
    foreach ($products as $p) {
        $stmt->execute([$p["name"], $p["price"]]);
    }
    $conn->commit();
} catch (PDOException $e) {
    $conn->rollBack();
    throw $e;
}
```

### Hundreds to millions of rows: Table-valued parameters

A table-valued parameter sends the whole set of rows to SQL Server in one round trip, and SQL Server inserts the set with one statement.

First, create a table type on the server:

```sql
CREATE TYPE dbo.ProductTableType AS TABLE (
    Name  NVARCHAR(100),
    Price DECIMAL(10, 2)
);
```

PDO_SQLSRV takes the TVP as an associative array whose key is the type name and whose value is the rows. Bind it with `PDO::PARAM_LOB`:

```php
<?php
$rows = [];
foreach ($products as $p) {
    $rows[] = [$p["name"], $p["price"]];
}
$tvpInput = ["ProductTableType" => $rows];

$stmt = $conn->prepare(
    "INSERT INTO dbo.Products (Name, Price) SELECT Name, Price FROM ?"
);
$stmt->bindParam(1, $tvpInput, PDO::PARAM_LOB);
$stmt->execute();
```

For a type in another schema, add the schema name as the next array element: `["ProductTableType" => $rows, "Sales"]`. For the SQLSRV syntax and stored procedure examples, see [Use table-valued parameters](use-table-valued-parameters.md).

### Millions of rows: bcp or BULK INSERT

For bulk loads, such as data warehouse loads and initial migrations, use [bcp](../../tools/bcp/bcp-utility.md) or [BULK INSERT](../../t-sql/statements/bulk-insert-transact-sql.md) instead of PHP. Write the data to a delimited or native-format file, then run bcp or `BULK INSERT` from a scheduled job, an ETL step, or an admin script.

> [!CAUTION]
> If you run bcp from PHP with `shell_exec()` or `proc_open()`, never place untrusted input on the command line. Use `escapeshellarg()` on every argument, and run the load outside the web request path.

## Reduce round trips

Every round trip between PHP and SQL Server costs network latency. When you send five statements as one batch, you pay that latency once instead of five times.

### Combine related statements into a single batch

Place statements that run together into one batch, and consume every result set:

```php
<?php
$sql = "
    SELECT CustomerID, Name FROM dbo.Customers WHERE CustomerID = ?;
    SELECT OrderID, Total FROM dbo.Orders WHERE CustomerID = ?;
    SELECT AddressID, City FROM dbo.Addresses WHERE CustomerID = ?;
";
$stmt = $conn->prepare($sql);
$stmt->execute([$id, $id, $id]);

$customer = $stmt->fetch(PDO::FETCH_ASSOC);

$stmt->nextRowset();
$orders = $stmt->fetchAll(PDO::FETCH_ASSOC);

$stmt->nextRowset();
$addresses = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

For SQLSRV, use [`sqlsrv_next_result`](sqlsrv-next-result.md) to move to the next result set.

### Enable Multiple Active Result Sets when you need it

MARS lets one connection have more than one active statement. Both extensions turn MARS on by default. Fabric Data Warehouse doesn't support MARS, so turn it off with `MultipleActiveResultSets=false` for that target. For the defaults, errors, and target support, see [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md).

Finish reading one result set before you start the next one where you can. Use MARS when your code needs a second statement while the first one is still open.

## Tune prepared statements

Prepared statements let SQL Server reuse a query plan, and they keep untrusted input out of the SQL text.

### Prefer native prepares

PDO_SQLSRV prepares statements in one of two modes:

- *Native prepares* send the SQL text with parameter markers to SQL Server, and send the parameter values separately on each `execute()`. This mode is the default.
- *Emulated prepares* place the parameter values into the SQL text in PHP and send the result as a new batch on each execution.

Leave `PDO::ATTR_EMULATE_PREPARES` set to `false`, its default. With native prepares, SQL Server can reuse one plan for every set of values. Emulated prepares also aren't supported on a connection with Always Encrypted turned on.

```php
<?php
$conn = new PDO($dsn, $user, $password, [
    PDO::ATTR_EMULATE_PREPARES => false,
]);
```

SQLSRV always sends parameter values separately from the SQL text, in both [`sqlsrv_query`](sqlsrv-query.md) and [`sqlsrv_prepare`](sqlsrv-prepare.md).

### Reuse prepared statements

Prepare once, execute many. Each `prepare()` call allocates a new statement handle and makes SQL Server prepare the statement again. In a loop, keep the statement and call `execute()` inside the loop:

```php
<?php
// Fast: one prepare, many executes.
$stmt = $conn->prepare("UPDATE dbo.Inventory SET Stock = Stock - ? WHERE ProductID = ?");
foreach ($orderLines as $line) {
    $stmt->execute([$line["qty"], $line["productId"]]);
}

// Slow: re-prepares the same SQL on every iteration.
foreach ($orderLines as $line) {
    $stmt = $conn->prepare("UPDATE dbo.Inventory SET Stock = Stock - ? WHERE ProductID = ?");
    $stmt->execute([$line["qty"], $line["productId"]]);
}
```

For SQLSRV, call [`sqlsrv_prepare`](sqlsrv-prepare.md) once and [`sqlsrv_execute`](sqlsrv-execute.md) in the loop.

### Watch out for `TOP (?)` and `IN (?, ?, ...)`

`TOP` needs parentheses around a parameter marker, `SELECT TOP (?) ...`, and the value must be bound as an integer with `PDO::PARAM_INT`, the same as `OFFSET` and `FETCH`.

`IN (?, ?, ?, ?)` needs a fixed number of markers when you prepare the statement. For a list whose size changes, build the marker string from a validated integer count, or pass the list as a table-valued parameter.

> [!CAUTION]
> Never place raw user input into the SQL text, including the marker count. Cast the count with `(int)` before you build the marker string, and pass the values to `execute()` as parameters.

## Manage cursors and memory

The default cursor is forward-only. The driver reads rows from the network as you fetch them, so PHP memory holds the current row rather than the whole result set. Use it for most reads.

### Use buffered cursors only when you need to move backward or count rows

A client-side buffered cursor (`PDO::SQLSRV_CURSOR_BUFFERED`) reads the whole result set into PHP memory when the statement runs. It lets you call `rowCount()` after `SELECT`, move backward, and run another statement on the same connection without MARS.

The buffer is capped at 10,240 KB by default. A result set larger than the cap fails with SQLSTATE `IMSSP`, code -71 in PDO_SQLSRV and -59 in SQLSRV: `Memory limit of 10240 KB exceeded for buffered query`. Change the cap with the `PDO::SQLSRV_ATTR_CLIENT_BUFFER_MAX_KB_SIZE` attribute or the `pdo_sqlsrv.client_buffer_max_kb_size` setting, or `sqlsrv.ClientBufferMaxKBSize` for SQLSRV. A higher cap moves the failure to PHP's `memory_limit`, which ends the script with a fatal error.

Server-side scrollable cursors (`PDO::SQLSRV_CURSOR_STATIC`, `PDO::SQLSRV_CURSOR_DYNAMIC`, and `PDO::SQLSRV_CURSOR_KEYSET`) keep the result set on the server. They don't use PHP memory, but they hold server resources until you close the cursor, and each fetch is a round trip.

Use forward-only for reads you process in order. Use a buffered cursor for small result sets when you need `rowCount()` or to move backward.

```php
<?php
// Low memory: default forward-only, one row at a time
$stmt = $conn->prepare("SELECT OrderID, Total FROM dbo.Orders");
$stmt->execute();
while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
    // Process $row.
}

// Buffered: only when you need rowCount() or to move backward
$stmt = $conn->prepare("SELECT Code, Label FROM dbo.SmallLookup", [
    PDO::ATTR_CURSOR                    => PDO::CURSOR_SCROLL,
    PDO::SQLSRV_ATTR_CURSOR_SCROLL_TYPE => PDO::SQLSRV_CURSOR_BUFFERED,
]);
$stmt->execute();
$rowCount = $stmt->rowCount();
```

For more information, see [Cursor types (PDO_SQLSRV)](cursor-types-pdo-sqlsrv-driver.md) and [Cursor types (SQLSRV)](cursor-types-sqlsrv-driver.md).

### Stream large binary and character values

For **varbinary(max)**, **varchar(max)**, **nvarchar(max)**, and **xml** values, read the value as a PHP stream instead of a string:

```php
<?php
$stmt = $conn->prepare("SELECT Name, PhotoBlob FROM dbo.Products WHERE ProductID = ?");
$stmt->execute([$id]);
$stmt->bindColumn("PhotoBlob", $photo, PDO::PARAM_LOB);
$stmt->fetch(PDO::FETCH_BOUND);

// $photo is a stream. Copy it to a file in chunks.
$outFile = fopen(tempnam(sys_get_temp_dir(), "photo-"), "wb");
stream_copy_to_stream($photo, $outFile);
fclose($outFile);
```

To send a large value, bind a stream as the parameter. In SQLSRV, set `SendStreamParamsAtExec` to `0` and call `sqlsrv_send_stream_data` to send the data in chunks after `sqlsrv_execute`. For more information, see [Send data as a stream](how-to-send-data-as-a-stream.md).

## Set appropriate timeouts

A query that runs too long holds its connection and the PHP worker that's waiting for it. Timeouts limit that.

### Statement timeout

The default statement timeout is `0`, which means no limit. Set a limit so a runaway query doesn't hold the connection. For PDO_SQLSRV:

```php
<?php
$stmt = $conn->prepare("SELECT OrderID, Total FROM dbo.Orders");
$stmt->setAttribute(PDO::SQLSRV_ATTR_QUERY_TIMEOUT, 30); // seconds
$stmt->execute();
```

When the limit is reached, the query fails with SQLSTATE `HYT00` and the message `Query timeout expired`. You can also set `PDO::SQLSRV_ATTR_QUERY_TIMEOUT` on the connection to apply it to every statement.

For SQLSRV, pass `"QueryTimeout" => 30` in the options array to [`sqlsrv_query`](sqlsrv-query.md) or [`sqlsrv_prepare`](sqlsrv-prepare.md).

Choose a value that matches how long the caller can wait. A web request needs a shorter limit than a background job.

### Login timeout

`LoginTimeout` sets how many seconds the driver waits to connect. The ODBC driver default is 15 seconds. Set an explicit value for Azure SQL Database and Azure SQL Managed Instance, where a paused serverless database or a failover can make a connection take longer. For sizing `LoginTimeout` against `ConnectRetryCount` and `ConnectRetryInterval`, see [Connection timeout](troubleshooting-php-sql-driver.md#connection-timeout). For the option reference, see [Connection options](connection-options.md).

## Route read-only workloads to a replica

For read-only queries against a database in an [Always On availability group](../../database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server.md), Azure SQL Managed Instance, or Azure SQL Database with read scale-out or a geo-replica, add `ApplicationIntent=ReadOnly` to the connection string:

```php
<?php
$dsn = "sqlsrv:Server=<listener>;Database=<database>;" .
       "Encrypt=yes;ApplicationIntent=ReadOnly";
```

Read-only routing sends the connection to a readable secondary replica, which takes read work off the primary. For an availability group listener on more than one subnet, also set `MultiSubnetFailover=yes`. For per-target support and a sample, see [High availability and disaster recovery](php-driver-for-sql-server-support-for-high-availability-disaster-recovery.md).

## Observe performance from the server

Client-side timing tells you how long a query took end to end. To find out why it was slow, use the server's diagnostics.

### Query Store

Query Store captures execution plans, runtime statistics, and wait statistics for each query in a database. It's on by default for new databases in SQL Server 2022 and later versions, Azure SQL Database, and Azure SQL Managed Instance. To turn it on for another database:

```sql
ALTER DATABASE <database_name> SET QUERY_STORE = ON;
```

Then use the **Query Store** reports in SQL Server Management Studio to find your slowest and most frequent queries. For more information, see [Monitor performance by using the Query Store](../../relational-databases/performance/monitoring-performance-by-using-the-query-store.md).

### Azure SQL Query Performance Insight

For Azure SQL Database, Query Performance Insight in the Azure portal shows the queries that use the most resources, with no setup. For more information, see [Query Performance Insight for Azure SQL Database](/azure/azure-sql/database/query-performance-insight-use).

### SET STATISTICS for one-time investigation

To profile a single query, run it in SQL Server Management Studio with statistics turned on:

```sql
SET STATISTICS TIME ON;
SET STATISTICS IO ON;

-- your query here
```

High logical reads often point to a missing or unusable index. High CPU time with low logical reads often points to a poor plan, for example from parameter sniffing, an implicit conversion that prevents an index seek, or a scalar function that prevents parallelism.

### Extended Events for driver-level tracing

To see the statements and parameter values that SQL Server receives from the driver, capture the `rpc_completed` and `sql_batch_completed` events in an [Extended Events](../../relational-databases/extended-events/extended-events.md) session. For client-side logging and ODBC tracing, see [Log activity](logging-activity.md).

## Performance checklist

Use this checklist to review a PHP application that connects to SQL Server before you deploy it:

| Area | Check | Reference |
| --- | --- | --- |
| Connection | Connection pooling is on and configured for the platform. | [Manage connections efficiently](#manage-connections-efficiently) |
| Connection | The application opens one connection per request, not one per query. | [Reuse the connection within a request](#reuse-the-connection-within-a-request) |
| Connection | `LoginTimeout` is set for Azure SQL targets. | [Login timeout](#login-timeout) |
| Query | Queries name the columns they need instead of `SELECT *`. | [Select only the columns you use](#select-only-the-columns-you-use) |
| Query | Filtering happens in SQL, not in PHP with `array_filter`. | [Fetch only the rows you need](#fetch-only-the-rows-you-need) |
| Query | Large result sets are paginated with `OFFSET ... FETCH`. | [Paginate large result sets](#paginate-large-result-sets) |
| Query | Stored procedures set `SET NOCOUNT ON`. | [Prefer `SET NOCOUNT ON`](#prefer-set-nocount-on-in-stored-procedures-and-batches) |
| Inserts | Bulk inserts use table-valued parameters, not one `INSERT` per row. | [Insert data efficiently](#insert-data-efficiently) |
| Statements | `PDO::ATTR_EMULATE_PREPARES` stays `false`, the default. | [Prefer native prepares](#prefer-native-prepares) |
| Statements | The application reuses prepared statements across executions. | [Reuse prepared statements](#reuse-prepared-statements) |
| Cursors | Reads use the default forward-only cursor unless buffering is needed. | [Manage cursors and memory](#manage-cursors-and-memory) |
| Memory | Large binary and character values are streamed. | [Stream large binary and character values](#stream-large-binary-and-character-values) |
| Timeouts | User-facing queries have a statement timeout. | [Statement timeout](#statement-timeout) |
| Routing | Read-only workloads set `ApplicationIntent=ReadOnly` where a replica exists. | [Route read-only workloads](#route-read-only-workloads-to-a-replica) |
| Observability | Query Store is on and reviewed. | [Query Store](#query-store) |

## Related content

- [Connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md)
- [Connection options](connection-options.md)
- [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md)
- [Cursor types (PDO_SQLSRV)](cursor-types-pdo-sqlsrv-driver.md)
- [Cursor types (SQLSRV)](cursor-types-sqlsrv-driver.md)
- [Use table-valued parameters](use-table-valued-parameters.md)
- [Log activity](logging-activity.md)
- [Troubleshoot the Microsoft Drivers for PHP for SQL Server](troubleshooting-php-sql-driver.md)
- [Monitor performance by using the Query Store](../../relational-databases/performance/monitoring-performance-by-using-the-query-store.md)
