---
title: "Queries and Statements with Tedious"
titleSuffix: Microsoft SQL
description: "Run Transact-SQL statements with Tedious by using Request, typed parameters, row events, output parameters, prepared statements, and cancellation."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Queries and statements with Tedious

A Tedious `Request` holds one Transact-SQL (T-SQL) batch, its parameters, and a completion callback. The `Connection` method you call determines how Tedious sends it to the server. Rows arrive as events while the request runs, and the completion callback runs once after the last row.

This article covers the raw `Connection` and `Request` API: how to choose between `execSql` and `execSqlBatch`, read rows, type parameters, read output parameters, reuse a prepared statement, and cancel a request. It ends with the same kind of query run through the pooled `query()` helper from the production baseline.

The examples query the `SalesLT` tables in the AdventureWorksLT sample database. To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). Each snippet assumes an open `connection`, which is a Tedious `Connection` connected as in the quickstart, and `Request` and `TYPES` from `require('tedious')`. The last section uses the `query` helper from `app.js` in [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). Snippets that use `await` run inside an async function.

## Permissions

The examples need `SELECT` on `SalesLT.Product` and `SalesLT.ProductCategory`. Temporary tables and table variables don't need extra permissions. For more information, see [GRANT object permissions](../../../t-sql/statements/grant-object-permissions-transact-sql.md).

## Choose a method

A Tedious `Connection` sends a request in one of four ways. Each method takes a Tedious `Request`.

| Method | What Tedious sends | Parameters | Use it for |
| --- | --- | --- | --- |
| `execSql` | A remote procedure call (RPC) to `sp_executesql` | Yes | Most queries and statements |
| `execSqlBatch` | A T-SQL batch without parameters | No | Statements without parameters that must change session state, such as creating a temporary table for later requests |
| `prepare`, `execute`, and `unprepare` | RPCs to `sp_prepare`, `sp_execute`, and `sp_unprepare` | Yes | One statement that you run many times on the same connection |
| `callProcedure` | An RPC with the procedure name | Yes | Stored procedures. For more information, see [Stored procedures](stored-procedures.md). |

`execSql` runs your text inside `sp_executesql`, so the text runs in its own scope. A local temporary table that the text creates is dropped when `sp_executesql` returns, and the next request fails with error 208, `Invalid object name`. `execSqlBatch` runs in the session scope, so a temporary table it creates lasts until the session ends or a statement drops it. For more information, see [sp_executesql](../../../relational-databases/system-stored-procedures/sp-executesql-transact-sql.md).

The following snippet creates a temporary table with `execSqlBatch` and reads it with `execSql` from the completion callback:

```javascript
const create = new Request(
  'CREATE TABLE #session (id int); INSERT INTO #session (id) VALUES (1), (2);',
  (err) => {
    if (err) {
      console.error(err.message);
      return;
    }
    const select = new Request('SELECT id FROM #session;', (err, rowCount) => {
      console.log(err ? err.message : `${rowCount} rows`);
    });
    connection.execSql(select);
  }
);
connection.execSqlBatch(create);
```

```output
2 rows
```

Use `execSqlBatch` only for text without user input. It doesn't accept parameters, so any value you place in the batch is part of the T-SQL text. Use `execSql` with parameters for values that come from users or other systems.

## Read rows with events

Tedious emits events on the `Request` while the server streams results:

| Event | Arguments | When it fires |
| --- | --- | --- |
| `columnMetadata` | `columns` | Once per result set, before its first row. An array, or an object keyed by column name when `useColumnNames` is `true`. |
| `row` | `columns` | Once per row. Each column has `value` and `metadata`. |
| `done`, `doneInProc` | `rowCount`, `more`, `rows` | After a statement in a batch or in `sp_executesql` finishes. |
| `doneProc` | `rowCount`, `more`, `returnStatus`, `rows` | After a stored procedure or `sp_executesql` finishes. |
| `returnValue` | `parameterName`, `value`, `metadata` | Once for each output parameter. |
| `error` | `err` | When `prepare` fails. Other request failures go to the completion callback. |
| `requestCompleted` | None | After the completion callback runs. |

The completion callback receives `(err, rowCount, rows)`. Close the connection or start the next request from the completion callback, not after `execSql` returns, because `execSql` returns before the server responds.

```javascript
const request = new Request(
  'SELECT TOP (5) ProductID, Name, Color, ListPrice FROM SalesLT.Product WHERE Color = @color ORDER BY ProductID;',
  (err, rowCount) => {
    console.log(err ? err.message : `${rowCount} rows returned`);
  }
);
request.addParameter('color', TYPES.NVarChar, 'Black', { length: 15 });

request.on('columnMetadata', (columns) => {
  console.log(columns.map((column) => `${column.colName} (${column.type.name})`).join(', '));
});
request.on('row', (columns) => {
  console.log(columns.map((column) => column.value).join(' | '));
});

connection.execSql(request);
```

```output
ProductID (Int), Name (NVarChar), Color (NVarChar), ListPrice (Money)
680 | HL Road Frame - Black, 58 | Black | 1431.5
708 | Sport-100 Helmet, Black | Black | 34.99
722 | LL Road Frame - Black, 58 | Black | 337.22
723 | LL Road Frame - Black, 60 | Black | 337.22
724 | LL Road Frame - Black, 62 | Black | 337.22
5 rows returned
```

Tedious doesn't keep rows after it emits the `row` event, unless you turn on row collection. For more information about backpressure with `pause()` and `resume()`, see [Stream large result sets](streaming-results.md).

### Collect rows by column name

Two connection options change the shape of the row data:

- `useColumnNames: true` passes each row as an object keyed by column name instead of an array.
- `rowCollectionOnRequestCompletion: true` keeps every row and passes them to the completion callback as `rows`. Without this option, `rows` is an empty array.

Set both options in the `options` object of the connection configuration. Collecting rows holds the full result in memory, so use it only for results with a known small size. For more information, see [Connection options](connection-options.md).

With both options set to `true`, the completion callback can read the collected rows by column name:

```javascript
const request = new Request(
  'SELECT ProductCategoryID, Name FROM SalesLT.ProductCategory WHERE ParentProductCategoryID = @parentId ORDER BY ProductCategoryID;',
  (err, rowCount, rows) => {
    if (err) {
      console.error(err.message);
      return;
    }
    for (const row of rows) {
      console.log(`${row.ProductCategoryID.value}: ${row.Name.value}`);
    }
  }
);
request.addParameter('parentId', TYPES.Int, 1);
connection.execSql(request);
```

```output
5: Mountain Bikes
6: Road Bikes
7: Touring Bikes
```

Each property in the row object is still a column object, so read `row.Name.value`, not `row.Name`.

## Use typed parameters

Call `addParameter(name, type, value, options)` for each parameter. Pass the name without the `@` prefix, and pass a constant from `TYPES` as the type. Tedious declares the parameter with that type in the `sp_executesql` call, so the server doesn't infer it from the value. For the full list of types and the JavaScript values each one accepts, see [Data type mappings](data-type-mappings.md).

Parameters keep values out of the T-SQL text. Don't build T-SQL by concatenating or interpolating values into the string.

### Set parameter lengths

When you don't pass the `length` option for a **nvarchar** parameter, Tedious declares the parameter with the length of the current value: `nvarchar(3)` for `'Red'` and `nvarchar(5)` for `'Black'`. Each distinct declaration is a different statement to the server, so the same query can fill the plan cache with one plan per value length. Pass a fixed `length` that matches the column to get one declaration. **varchar** and **varbinary** parameters follow the same rule. A length over 4,000 for **nvarchar**, or over 8,000 for **varchar** and **varbinary**, declares the `(max)` type.

`SalesLT.Product.Color` is **nvarchar(15)**, so the following parameter declares `@color nvarchar(15)` for every value:

```javascript
const request = new Request(
  'SELECT COUNT(*) AS products FROM SalesLT.Product WHERE Color = @color;',
  (err) => {
    if (err) {
      console.error(err.message);
    }
  }
);
request.addParameter('color', TYPES.NVarChar, 'Red', { length: 15 });
request.on('row', (columns) => {
  console.log(`${columns[0].value} red products`);
});
connection.execSql(request);
```

```output
38 red products
```

For more parameter typing guidance, see [Performance tuning](performance-tuning.md).

## Count affected rows

The `rowCount` argument of the completion callback is the sum of the row counts that the server reports for every statement in the request. With `SET NOCOUNT ON`, the server doesn't report counts, and `rowCount` is `0` even though rows still arrive. The `doneInProc` event reports the count for each statement in `execSql` text.

```javascript
const sql = `
  DECLARE @items TABLE (id int);
  INSERT INTO @items (id) VALUES (1), (2);
  SELECT id FROM @items;
  UPDATE @items SET id = id + 10;`;

let returned = 0;
const request = new Request(sql, (err, rowCount) => {
  console.log(err ? err.message : `rowCount: ${rowCount}, rows returned: ${returned}`);
});
request.on('row', () => {
  returned += 1;
});
request.on('doneInProc', (rowCount) => {
  console.log(`statement: ${rowCount}`);
});
connection.execSql(request);
```

```output
statement: 2
statement: 2
statement: 2
rowCount: 6, rows returned: 2
```

The total of `6` combines the `INSERT`, the `SELECT`, and the `UPDATE`, so it isn't the number of rows returned. Count `row` events when you need the number of rows the query returned. For more information, see [SET NOCOUNT](../../../t-sql/statements/set-nocount-transact-sql.md).

## Run one request at a time

One `Connection` runs one request at a time. If you call `execSql` while another request is still running, Tedious doesn't queue the second request. It calls the second request's completion callback with an error of type `RequestError` that has the code `EINVALIDSTATE`, and the first request continues.

Start each request from the previous request's completion callback, as in [Choose a method](#choose-a-method), or wrap each request in a promise and `await` it:

```javascript
const run = (sql) => new Promise((resolve, reject) => {
  const request = new Request(sql, (err, rowCount) => (err ? reject(err) : resolve(rowCount)));
  connection.execSql(request);
});

await run("WAITFOR DELAY '00:00:01'; SELECT 1 AS value;");
await run('SELECT 2 AS value;');
```

To run requests concurrently, use one connection per request from a pool. For more information, see [Connection pooling](connection-pooling.md).

## Read output parameters

Call `addOutputParameter(name, type)` for each value the statement assigns, and handle the `returnValue` event. `execSql` declares output parameters in `sp_executesql`, so you can assign them in ordinary T-SQL without a stored procedure.

```javascript
const request = new Request(
  'SELECT @productCount = COUNT(*), @maxPrice = MAX(ListPrice) FROM SalesLT.Product WHERE Color = @color;',
  (err) => {
    if (err) {
      console.error(err.message);
    }
  }
);
request.addParameter('color', TYPES.NVarChar, 'Black', { length: 15 });
request.addOutputParameter('productCount', TYPES.Int);
request.addOutputParameter('maxPrice', TYPES.Money);

request.on('returnValue', (parameterName, value) => {
  console.log(`${parameterName}: ${value}`);
});
connection.execSql(request);
```

```output
productCount: 89
maxPrice: 3374.99
```

## Prepare and execute a statement

`prepare` sends the statement text and parameter declarations to `sp_prepare` once. Later `execute` calls send only the handle and the parameter values to `sp_execute`. `unprepare` releases the handle on the server.

Follow this call order:

1. Declare parameters with `addParameter` before you call `prepare`. Tedious ignores the values during `prepare`, so pass `undefined`.
1. Wait for the `prepared` event before you call `execute`. When `prepare` fails, the request emits `error` instead, and the completion callback doesn't run.
1. Pass the values to `execute(request, { name: value })`. The completion callback runs after each `execute`, and again after `unprepare`.
1. Call `unprepare(request)` on the same connection when you're finished, and also after an `execute` fails. The handle belongs to that connection and stays on the server until you release it or the connection closes.

```javascript
const colors = ['Black', 'Red', 'Silver'];
let next = 0;
let unprepared = false;

const request = new Request('SELECT COUNT(*) FROM SalesLT.Product WHERE Color = @color;', (err) => {
  if (err) {
    console.error(err.message);
  }
  if (unprepared) {
    return;
  }
  if (!err && next < colors.length) {
    connection.execute(request, { color: colors[next++] });
  } else {
    unprepared = true;
    connection.unprepare(request);
  }
});
request.addParameter('color', TYPES.NVarChar, undefined, { length: 15 });

request.on('prepared', () => connection.execute(request, { color: colors[next++] }));
request.on('error', (err) => console.error(`Prepare failed: ${err.message}`));
request.on('row', (columns) => console.log(`${colors[next - 1]}: ${columns[0].value} products`));

connection.prepare(request);
```

```output
Black: 89 products
Red: 38 products
Silver: 36 products
```

`execSql` already parameterizes through `sp_executesql`, and the server reuses its plan when the declarations match. Prepare a statement when you run it many times in a row on one connection. With a connection pool, each call might get a different connection, so `execSql` with fixed parameter lengths is usually the better choice. For more information, see [sp_prepare](../../../relational-databases/system-stored-procedures/sp-prepare-transact-sql.md).

## Cancel a request or set a timeout

Call `request.cancel()` or `connection.cancel()` to stop the running request. Tedious sends an attention signal to the server and calls the completion callback with an error of type `RequestError` that has the code `ECANCEL`. `connection.cancel()` returns `false` when no request is running or the request is already canceled.

```javascript
const request = new Request("WAITFOR DELAY '00:00:10';", (err) => {
  console.log(`${err.code} ${err.message}`);
});
setTimeout(() => request.cancel(), 500);
connection.execSql(request);
```

```output
ECANCEL Canceled.
```

A request also stops when its timeout expires. The connection option `requestTimeout` sets the default, which is 15,000 milliseconds. Call `request.setTimeout(milliseconds)` to override it for one request, and pass `0` for no timeout. When the timeout expires, the completion callback receives `ETIMEOUT`.

```javascript
const request = new Request("WAITFOR DELAY '00:00:10';", (err) => {
  console.log(`${err.code} ${err.message}`);
});
request.setTimeout(3000);
connection.execSql(request);
```

```output
ETIMEOUT Timeout: Request failed to complete in 3000ms
```

After either error, the connection accepts the next request, unless the server doesn't confirm the cancel within `cancelTimeout`. Then Tedious closes the connection, and you need a new one.

> [!CAUTION]
> Canceling a request doesn't roll back a transaction that the request opened. When you cancel a batch that runs `BEGIN TRANSACTION` and then `WAITFOR`, the completion callback receives `ECANCEL`, and `@@TRANCOUNT` on the same connection is still `1`. Roll back explicitly after a cancel or timeout inside a transaction. For more information, see [Transactions](transactions.md).

If you call `cancel()` before you pass the request to `execSql`, Tedious doesn't send it and calls the completion callback with `ECANCEL`.

## Run the query through the pool

In an application, run queries through the `query()` helper from [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). The helper acquires a pooled connection, runs the request with `execSql`, and returns rows as plain objects. Pass the same `TYPES` constant and `options` object you pass to `addParameter`.

```javascript
const { rows } = await query(
  'products-by-color',
  'SELECT TOP (3) ProductID, Name FROM SalesLT.Product WHERE Color = @color ORDER BY ProductID;',
  [{ name: 'color', type: TYPES.NVarChar, value: 'Black', options: { length: 15 } }],
  { safeToRepeat: true }
);

for (const row of rows) {
  console.log(`${row.ProductID}: ${row.Name}`);
}
```

```output
680: HL Road Frame - Black, 58
708: Sport-100 Helmet, Black
722: LL Road Frame - Black, 58
```

After a request reaches the server, the helper retries a transient failure only when you set `safeToRepeat: true`. Set it only for statements that can run twice without harm, such as reads. For more information about retries, see [Error handling and retry patterns](error-handling.md).

## Failure modes

| Code | Class | Cause |
| --- | --- | --- |
| `EREQUEST` | `RequestError` | The server rejected the statement. Read `err.number`, such as `208` for an invalid object name. |
| `EINVALIDSTATE` | `RequestError` | You started a request while another request was running on the same connection, or before the connection finished logging in. |
| `ECANCEL` | `RequestError` | You called `cancel()`. |
| `ETIMEOUT` | `RequestError` | The request timeout expired. |
| `EPARAM` | `RequestError` | Tedious can't convert a parameter value to its `TYPES` constant, for example `'abc'` or a value larger than 2,147,483,647 for `TYPES.Int`. Tedious doesn't send the request. |
| None | `InputError` | Tedious can't write a parameter value while it sends the request, for example a stream that yields the wrong chunk type. The message is `Input parameter '<name>' could not be validated`. `InputError` extends `TypeError`. |

Check errors with `err instanceof RequestError`, not `err.name`, because `err.name` is `'Error'` for these classes. For more information about error classes and retry decisions, see [Error handling and retry patterns](error-handling.md).

## Limitations

- One `Connection` runs one request at a time. Tedious doesn't queue requests.
- `execSqlBatch` doesn't accept parameters.
- `execSql` text runs in a nested scope, so temporary tables it creates aren't visible to later requests.
- A prepared statement handle belongs to one connection.
- Canceling a request doesn't roll back an open transaction.

## Related content

- [Stored procedures](stored-procedures.md)
- [Data type mappings](data-type-mappings.md)
- [Transactions](transactions.md)
- [Stream large result sets](streaming-results.md)
- [Error handling and retry patterns](error-handling.md)
- [Connection options](connection-options.md)
- [Performance tuning](performance-tuning.md)
