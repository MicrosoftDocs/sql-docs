---
title: "Performance Tuning for Tedious"
titleSuffix: Microsoft SQL
description: Tune parameter declarations for plan reuse, pool size, packet size, bulk load, streaming, and row shape in Node.js applications that use the Tedious driver for Microsoft SQL.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Performance tuning for Tedious

Common causes of a slow Tedious application are opening a connection for each operation, declaring parameters in a way that defeats plan reuse, holding a whole result set in memory, and inserting rows one statement at a time. This article shows how to find and fix each one:

- Declare parameter lengths so the server reuses one plan.
- Size the connection pool.
- Choose a packet size and check what the server negotiated.
- Choose between `execSql` and prepared statements.
- Load many rows with bulk load or a table-valued parameter instead of a loop of `INSERT` statements.
- Stream rows instead of collecting them.
- Reduce what each statement sends back.
- Set timeouts and route read-only work.

Measure your own workload before and after each change.

The snippets in this article assume an open `connection` and the `Connection`, `Request`, and `TYPES` exports from `tedious`. To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The queries read the AdventureWorksLT and AdventureWorks2025 sample databases. For more information, see [AdventureWorks sample databases](../../../samples/adventureworks-install-configure.md).

## Permissions

- The plan cache query reads [sys.dm_exec_cached_plans](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-cached-plans-transact-sql.md) and [sys.dm_exec_sql_text](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-sql-text-transact-sql.md). On SQL Server 2019 (15.x) and earlier versions, these views require `VIEW SERVER STATE`. On SQL Server 2022 (16.x) and later versions, they require `VIEW SERVER PERFORMANCE STATE`.
- The packet size query reads [sys.dm_exec_connections](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-connections-transact-sql.md), which requires `VIEW SERVER STATE` on SQL Server 2019 (15.x) and earlier versions, and `VIEW SERVER PERFORMANCE STATE` on SQL Server 2022 (16.x) and later versions. Azure SQL Database has different requirements, listed in that article.
- The plan reuse snippet needs `SELECT` on `SalesLT.Product`, and the column names snippet needs `SELECT` on `Sales.SalesOrderDetail`.
- The bulk load snippet loads a temporary table, which any user can create.

On SQL Server 2025, every snippet in this article ran with a login that had only these permissions.

## Declare parameter lengths for plan reuse

`execSql` sends each statement to `sp_executesql` with the statement text and a parameter declaration string. The server caches one plan for each distinct combination of the two. When you don't pass the `length` option for a **nvarchar** parameter, Tedious declares the parameter with the length of the current value, so the same query with values of different lengths produces different declarations and different plans. For the rules for each string type, see [Set parameter lengths](queries-statements.md#set-parameter-lengths).

Pass `length` with a value that matches the column, so every value produces the same declaration:

```javascript
const sql = 'SELECT ProductID, ListPrice FROM SalesLT.Product WHERE Name = @name';
const request = new Request(sql, (err, rowCount) => {
  console.log(err ? err.message : `${rowCount} row(s)`);
});
request.addParameter('name', TYPES.NVarChar, 'AWC Logo Cap', { length: 50 });
connection.execSql(request);
```

To see the declarations the server cached, query the plan cache:

```sql
SELECT LEFT(st.text, CHARINDEX(N')SELECT', st.text)) AS declaration,
       cp.usecounts
FROM sys.dm_exec_cached_plans AS cp
CROSS APPLY sys.dm_exec_sql_text(cp.plan_handle) AS st
WHERE st.text LIKE N'%FROM SalesLT.Product WHERE Name = @name%'
  AND st.text NOT LIKE N'%dm_exec_cached_plans%';
```

In a test that ran the query for four product names of 12, 21, 21, and 25 characters, the calls without the `length` option produced three declarations, `nvarchar(12)`, `nvarchar(21)`, and `nvarchar(25)`, and three plans. With `length: 50`, all four calls used one plan with the declaration `nvarchar(50)`. On a busy server, the version without a length can add a plan for every distinct value length, which costs compilations and plan cache memory. For more information, see [Query processing architecture guide](../../../relational-databases/query-processing-architecture-guide.md).

Declare `precision` and `scale` for **decimal** and **numeric** parameters for the same reason, and because the default scale can round your values. For the defaults of each type, see [Data type mappings](data-type-mappings.md).

## Size the connection pool

Opening a connection takes a Transmission Control Protocol (TCP) handshake, a Transport Layer Security (TLS) handshake, a login round trip, and a batch of session `SET` statements that Tedious sends after login. An application that opens a connection for each HTTP request pays all of that on every request.

Tedious doesn't include a pool, and a connection runs one request at a time. The [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) uses a pool with a maximum of 10 connections by default, set by `SQL_POOL_MAX`. To choose `max` and `maxPending` and to watch for callers that wait, see [Size the pool](connection-pooling.md#size-the-pool).

A pool larger than the number of operations the database can run at the same time moves the queue from your app to the server, where it shows up as blocking and waits. Raise `max` only when the server has capacity.

## Choose a packet size

The `packetSize` option sets the Tabular Data Stream (TDS) packet size that Tedious requests at login. The default is 4,096 bytes. Tedious doesn't set a maximum. The server negotiates the final size and can return a smaller one. A larger packet can move large result sets and bulk loads in fewer packets, at the cost of a larger buffer for each connection.

Set `packetSize` in the connection options. This snippet starts from the `config` object that the quickstart's `config.js` exports:

```javascript
const connection = new Connection({
  ...config,
  options: { ...config.options, packetSize: 16384 }
});
```

To see the size the server negotiated, read `net_packet_size` for the current session:

```sql
SELECT net_packet_size
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
```

In a test against SQL Server 2025, requests for 512, 4,096, 8,192, 16,384, 32,767, and 65,536 bytes produced these results:

- On the encrypted connections, `net_packet_size` was 58 bytes larger than the TDS packet size Tedious used. With `encrypt: false`, the two values matched.
- On the encrypted connections, a request for 8,192 bytes negotiated 8,000 bytes, a request for 16,384 bytes negotiated 16,192 bytes, and larger requests negotiated 16,384 bytes. Without encryption, the same server negotiated up to 32,764 bytes.
- The server didn't reject any requested size. It negotiated a size it supports.

Raise `packetSize` only on connections that move large amounts of data, such as an export or a bulk load, and measure the change on your own network. Azure SQL Database connections are always encrypted, so if it applies the same cap, a value of more than 16,384 doesn't help there. That behavior wasn't tested on Azure SQL Database. For more information about the server side, see [Configure the network packet size server configuration option](../../../database-engine/configure-windows/configure-the-network-packet-size-server-configuration-option.md).

## Choose between execSql and prepared statements

`execSql` sends the statement text with every call, and the server finds the cached plan when the text and declarations match. `prepare` sends the text once to `sp_prepare` and returns a handle. Each `execute` then sends only the handle and the values to `sp_execute`.

A prepared statement saves sending the statement text, but the handle belongs to one connection. With a pool, each call can get a different connection, so you'd prepare on each one and call `unprepare` before you release it. For most pooled applications, `execSql` with fixed parameter lengths is the better fit. Prepare a statement when you run it many times in a row on one connection that you hold, for example in a batch job. For an example, see [Prepare and execute a statement](queries-statements.md#prepare-and-execute-a-statement).

## Load many rows with bulk load

Create the target table first. A session temporary table, such as `#PerfTuningLoad (Id int NOT NULL PRIMARY KEY, Name nvarchar(50) NOT NULL, Price decimal(10, 2) NOT NULL)`, must be created with `execSqlBatch`. A temporary table created through `execSql` exists only inside the `sp_executesql` call, so the next statement fails to find it. For more information about the difference, see [Choose a method](queries-statements.md#choose-a-method). Start the load after the `execSqlBatch` callback runs.

Create a bulk load for the target table, add each column, and pass the rows to `execBulkLoad`:

```javascript
const load = connection.newBulkLoad('#PerfTuningLoad', (err, rowCount) => {
  console.log(err ? err.message : `Inserted ${rowCount} rows`);
});
load.addColumn('Id', TYPES.Int, { nullable: false });
load.addColumn('Name', TYPES.NVarChar, { length: 50, nullable: false });
load.addColumn('Price', TYPES.Decimal, { precision: 10, scale: 2, nullable: false });
connection.execBulkLoad(load, rows);
```

`rows` is an array of objects. Each object has the `Id`, `Name`, and `Price` properties that match the column names.

A loop that runs one `INSERT` for each row waits for one network round trip and one statement execution for each row, so its cost grows with network latency. Bulk load sends the rows in one operation.

For bulk load options, such as `checkConstraints`, `fireTriggers`, `keepNulls`, and `lockTable`, and for streaming rows from a file, see [Bulk operations](bulk-operations.md).

### Use a table-valued parameter for set-based logic

Use a table-valued parameter when you pass a set of rows to a stored procedure or a statement that joins, merges, or validates them on the server. Use bulk load when you insert rows into a table without other logic. For samples, see [Table-valued parameters](table-valued-parameters.md).

## Stream rows instead of collecting them

The connection option `rowCollectionOnRequestCompletion` makes Tedious keep every row in an array until the request completes. The `rowCollectionOnDone` option keeps the rows of each statement until its `done`, `doneInProc`, or `doneProc` event. Leave both options off for large result sets, handle each row as it arrives, and call `request.pause()` when your consumer falls behind. For more information, see [Apply backpressure with pause and resume](streaming-results.md#apply-backpressure-with-pause-and-resume).

## Reduce what each statement returns

Select only the columns you need. `SELECT *` sends every column for every row, including **nvarchar(max)**, **varchar(max)**, and **varbinary(max)** columns. Tedious holds each of these values fully in memory when its row arrives, and the `textsize` option defaults to 2,147,483,647 bytes, so nothing limits them. For more information, see [Handle large values](streaming-results.md#handle-large-values).

Add `SET NOCOUNT ON` to stored procedures and batches that run many statements. The server then doesn't send a row count message for each statement. For more information, see [SET NOCOUNT](../../../t-sql/statements/set-nocount-transact-sql.md). With `NOCOUNT ON`, the `rowCount` that Tedious reports is `0`, so don't turn it on where your code reads affected row counts. For more information, see [Count affected rows](queries-statements.md#count-affected-rows).

### Row shape with useColumnNames

With `useColumnNames: true`, Tedious builds an object keyed by column name for each row instead of passing the array it already built. If two columns share a name, the first one wins. The production sample turns this option on. The option changes how you read a value in the `row` event. Register only the handler that matches your setting.

With `useColumnNames: false`, the default, `columns` is an array in `SELECT` order:

```javascript
// SELECT ProductID, LineTotal FROM Sales.SalesOrderDetail
request.on('row', (columns) => console.log(columns[1].value));
```

With `useColumnNames: true`, `columns` is an object keyed by column name:

```javascript
// SELECT ProductID, LineTotal FROM Sales.SalesOrderDetail
request.on('row', (columns) => console.log(columns.LineTotal.value));
```

Choose the row shape that makes your code clearer. If a hot path reads millions of rows, measure both settings on your own workload.

## Set timeouts and route read-only work

- `requestTimeout` defaults to 15,000 milliseconds and covers only the wait for the first response. Raising it for every connection to hide one slow query lets other requests hold a pooled connection longer when the server stalls. Call `request.setTimeout()` to change the timeout for one request. For more information, see [Choose request timeouts](connection-options.md#choose-request-timeouts).
- Set `readOnlyIntent: true` to request a readable secondary replica in an availability group or with Azure SQL Database read scale-out. Use a separate pool for read-only connections, so a write never lands on one. For more information, see [Azure SQL Database](azure-sql.md).
- Leave the `debug.packet`, `debug.data`, `debug.payload`, and `debug.token` options off in production. Each one emits the `debug` event for every packet or token. Turn them on to diagnose a protocol problem. For more information, see [Logging and diagnostics](logging-diagnostics.md).

## Failure modes

| Error | Cause | What to do |
| --- | --- | --- |
| `AggregateError` with no `code`. Its `errors` array holds two `RequestError` objects with code `EREQUEST`, number `208`, and message `Invalid object name '#PerfTuningLoad'.` | The temporary table was created with `execSql`, so it was dropped when the `sp_executesql` call ended. | Create session temporary tables with `execSqlBatch`. |
| `RequestError`, code `EREQUEST`, permission error from `sys.dm_exec_*` views | The login doesn't have `VIEW SERVER STATE` or `VIEW SERVER PERFORMANCE STATE`. | Grant the permission to a monitoring login, or run the plan cache query from a tool that uses one. |
| `RequestError`, code `ETIMEOUT` | The first response didn't arrive within `requestTimeout` or `request.setTimeout()`. | Fix the slow statement, or raise the timeout for that request. |
| `EPOOLFULL` from the production sample's pool | `maxPending` callers were already waiting for a connection. | Return an overloaded response, or raise `max` if the server has capacity. For more information, see [Size the pool](connection-pooling.md#size-the-pool). |

For retry decisions and error classification, see [Error handling and retry patterns](error-handling.md).

## Limitations

- The packet size results come from SQL Server 2025. Other versions and Azure SQL Database might negotiate different sizes.
- Tedious doesn't expose the negotiated packet size through a public property. Read `net_packet_size` from `sys.dm_exec_connections` instead. In the test, that value was 58 bytes larger than the TDS packet size on encrypted connections.
- A plan cache count shows plans at one moment. Memory pressure, `DBCC FREEPROCCACHE`, and server restarts remove plans.

## Related content

- [Queries and statements](queries-statements.md)
- [Stream large result sets](streaming-results.md)
- [Connection pooling](connection-pooling.md)
- [Bulk operations](bulk-operations.md)
- [Table-valued parameters](table-valued-parameters.md)
- [Data type mappings](data-type-mappings.md)
- [Connection options](connection-options.md)
- [Node.js driver for Microsoft SQL - Tedious](node-js-driver-for-sql-server.md)
