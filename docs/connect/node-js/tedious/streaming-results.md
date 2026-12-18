---
title: "Stream Large Result Sets with Tedious"
titleSuffix: Microsoft SQL
description: Read large result sets row by row, apply backpressure with pause and resume, pipe rows into Node.js streams, cancel mid-stream, and stream parameter values with the Tedious driver for Node.js.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Stream large result sets with Tedious

Tedious emits each row as the driver parses it from the network. By default, it doesn't keep rows after it emits them, so your app decides how much of a result set it holds in memory. This article shows how to:

- Process rows one at a time with the `row` event.
- Slow the server down with `request.pause()` and `request.resume()` when your consumer can't keep up.
- Pipe rows into a Node.js stream, such as a file, with real backpressure.
- Stream rows through the `query` helper in the production sample.
- Stop a large query early with `request.cancel()` and keep using the connection.
- Read several result sets from one batch.
- Handle large **varchar(max)** and **varbinary(max)** values.
- Send a large parameter value from a stream instead of a buffer.

Most examples read `Sales.SalesOrderDetail` in the AdventureWorks2025 sample database, which has 121,317 rows. The multiple result set example uses AdventureWorksLT. For more information, see [AdventureWorks sample databases](../../../samples/adventureworks-install-configure.md). To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md).

The snippets assume an open Tedious `Connection` named `connection`, connected as in the quickstart, and `Request` and `TYPES` from `require('tedious')`. The pooled example assumes `query` from `app.js` in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). Run snippets that use `await` inside an async function.

## Permissions

The examples only read data. They need `SELECT` permission on `Sales.SalesOrderDetail` in AdventureWorks2025 and on `SalesLT.Product` and `SalesLT.ProductCategory` in AdventureWorksLT. For more information, see [SELECT](../../../t-sql/queries/select-transact-sql.md#permissions).

The stream parameter example inserts into a table variable, which any user can declare. The large value example builds its value with `REPLICATE` and reads no table.

## How Tedious delivers rows

A Tedious `Request` emits the `row` event for each row, in order. The event argument is an array of column objects, or an object keyed by column name when the connection sets `useColumnNames: true`. Each column object has `value` and `metadata`.

Tedious keeps a copy of rows only when you turn on one of these connection options:

| Option | Default | Effect |
| --- | --- | --- |
| `rowCollectionOnRequestCompletion` | `false` | Tedious also adds every row to an array and passes it as the third argument of the `Request` completion callback. Every row of every result set stays in memory until the request completes. |
| `rowCollectionOnDone` | `false` | Tedious also adds rows to an array and passes it to the `done`, `doneInProc`, and `doneProc` events. The array resets after each result set. |

Leave both options off for large results and handle each row in the `row` event. The `row` event still fires when either option is on, so turning one on adds memory without removing work.

## Stream rows with the row event

Handle each row in the `row` event and keep only what you need, such as a running total:

```javascript
const sql = `
  SELECT SalesOrderID, SalesOrderDetailID, ProductID, OrderQty, UnitPrice, LineTotal
  FROM Sales.SalesOrderDetail
  ORDER BY SalesOrderID, SalesOrderDetailID`;

let rows = 0;
let total = 0;

const request = new Request(sql, (err, rowCount) => {
  if (err) {
    console.error('Query failed:', err.code, err.message);
    return;
  }
  console.log(`Rows streamed: ${rows} (rowCount ${rowCount})`);
  console.log(`Sum of LineTotal: ${total.toFixed(2)}`);
});

request.on('row', (columns) => {
  rows += 1;
  total += columns[5].value;
});

connection.execSql(request);
```

```output
Rows streamed: 121317 (rowCount 121317)
Sum of LineTotal: 109846381.40
```

In three test runs that read all 121,317 rows, peak heap growth was about 8 MB when the rows were streamed, and 56 MB to 70 MB when the same query ran with `rowCollectionOnRequestCompletion` turned on and the completion callback held every row. The numbers change from run to run and include garbage that the collector hadn't reclaimed yet. Collected rows grow with the result set. Streamed rows don't.

## Apply backpressure with pause and resume

A handler for the `row` event that does synchronous work, like the running total in the previous section, keeps up with the network. A handler that starts asynchronous work, such as writing to a file or calling another service, returns before that work finishes. Tedious keeps emitting rows, and the pending work piles up in memory.

Call `request.pause()` to stop row delivery, and `request.resume()` to continue:

- After `pause()`, Tedious doesn't emit another `row` event, even for rows it already received. The parser checks the paused state before each token.
- While the request is paused, Tedious stops reading from the socket after its internal buffers fill. Transmission Control Protocol (TCP) flow control then stops the server from sending more data. The server holds the rest of the result set, and the query stays open on the server.
- `resume()` restarts parsing and socket reads.
- Calling `pause()` on a paused request, or `resume()` on a request that isn't paused, does nothing.
- `request.cancel()` on a paused request resumes it automatically, so Tedious can read and discard the rest of the response.

A paused request still holds its connection, and on the server it holds its session and any locks the query took. Keep pauses short.

## Pipe rows into a Node.js stream

To use Node.js stream tools, such as `pipeline`, `Transform`, and file streams, wrap the request in an object mode `Readable` and connect the request to the stream:

- When `stream.push(row)` returns `false`, the `Readable` buffer is full. Pause the request.
- When the consumer calls `read()`, it wants more rows. Resume the request.
- When the pipeline fails or is destroyed before the request finishes, cancel the request. Finish destroying the stream only after the request's completion callback runs, so the connection is ready for the next request when `pipeline` rejects.

The following `queryStream` function does all three:

```javascript
const { Readable } = require('node:stream');

const queryStream = (connection, sql) => {
  let completed = false;
  let afterCancel;
  const request = new Request(sql, (err) => {
    completed = true;
    if (afterCancel) {
      afterCancel();
    } else if (err) {
      stream.destroy(err);
    } else {
      stream.push(null);
    }
  });
  const stream = new Readable({
    objectMode: true,
    highWaterMark: 500,
    read: () => request.resume(),
    destroy(err, callback) {
      if (completed) {
        callback(err);
        return;
      }
      afterCancel = () => callback(err);
      request.cancel();
    }
  });
  request.on('row', (columns) => {
    const row = Object.fromEntries(columns.map((c) => [c.metadata.colName, c.value]));
    if (!stream.push(row)) {
      request.pause();
    }
  });
  connection.execSql(request);
  return stream;
};
```

Use `queryStream` as the source stream for `pipeline`. This example writes the query from [Stream rows with the row event](#stream-rows-with-the-row-event) to a CSV file:

```javascript
const fs = require('node:fs');
const { Transform } = require('node:stream');
const { pipeline } = require('node:stream/promises');

let header = false;
const toCsv = new Transform({
  writableObjectMode: true,
  transform(row, _encoding, callback) {
    const first = header ? '' : Object.keys(row).join(',') + '\n';
    header = true;
    callback(null, first + Object.values(row).join(',') + '\n');
  }
});

await pipeline(queryStream(connection, sql), toCsv, fs.createWriteStream('sales-order-detail.csv'));
```

The file is 3,899,541 bytes and has a header line plus 121,317 data lines. Its first two lines are:

```output
SalesOrderID,SalesOrderDetailID,ProductID,OrderQty,UnitPrice,LineTotal
43659,1,776,1,2024.994,2024.994
```

In three test runs that wrote to a local disk, the request paused more than 200 times, each time the file write fell behind. The count depends on disk and network speed.

The `toCsv` transform joins values with commas and doesn't quote them. It works for this query because every column is numeric. For text columns, use a CSV library that quotes and escapes values.

## Stream rows with the pooled query helper

The `query` helper in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) buffers rows by default. Set the `onRow` option to stream instead. The helper passes each row to `onRow` as a plain object. If `onRow` returns a promise, the helper pauses the request until the promise settles. If `onRow` throws, or its promise rejects, the helper closes the connection and the `query` promise rejects.

This example writes order lines modified in 2025 or later to a newline-delimited JSON file. When `write` reports a full buffer, `onRow` returns a promise that settles on the file stream's `drain` event. If a file write fails, the `error` listener aborts the controller passed as `signal`, and the `query` promise rejects with the write error. If `query` rejects for any reason, the `catch` block destroys the file stream so the file handle closes. The partial file stays on disk:

```javascript
const fs = require('node:fs');
const { once } = require('node:events');

const out = fs.createWriteStream('order-lines.ndjson');
const controller = new AbortController();
out.on('error', (err) => controller.abort(err));

try {
  const { rowCount } = await query(
    'export-order-lines',
    `SELECT SalesOrderID, SalesOrderDetailID, ProductID, OrderQty, LineTotal
     FROM Sales.SalesOrderDetail
     WHERE ModifiedDate >= @since
     ORDER BY SalesOrderID, SalesOrderDetailID;`,
    [{ name: 'since', type: TYPES.DateTime2, value: new Date('2025-01-01T00:00:00Z') }],
    {
      signal: controller.signal,
      onRow: (row) => (out.write(JSON.stringify(row) + '\n') ? undefined : once(out, 'drain'))
    }
  );
  out.end();
  await once(out, 'finish');
  console.log(`Wrote ${rowCount} rows`);
} catch (err) {
  out.destroy();
  throw err;
}
```

```output
Wrote 37191 rows
```

Keep these helper behaviors in mind for streamed queries:

- The whole operation, including the time your `onRow` promises take, must finish within `SQL_OPERATION_TIMEOUT` (default 120,000 milliseconds). When the timeout expires, or the `signal` you pass aborts, the helper closes the connection and the `query` promise rejects with the signal's reason. Raise `SQL_OPERATION_TIMEOUT` for long exports.
- After the helper delivers the first row to `onRow`, it doesn't retry the query, even with `safeToRepeat: true`. A retry would deliver rows your callback already handled. If a stream fails partway through, restart it after the last complete line in the file. Because the query orders by `SalesOrderID, SalesOrderDetailID`, filter on both columns, for example `WHERE SalesOrderID > @lastOrder OR (SalesOrderID = @lastOrder AND SalesOrderDetailID > @lastDetail)`. Filtering on `SalesOrderID` alone skips the rest of a partly written order.
- The connection stays checked out of the pool for the whole stream. A slow consumer holds a pool slot for as long as it runs. For pool sizing, see [Connection pooling](connection-pooling.md).

## Stop a stream early

Call `request.cancel()` to stop a query before it returns every row. Tedious sends an attention signal, discards the rest of the response, and calls the completion callback with an error of type `RequestError` whose `code` is `ECANCEL`. The connection stays open, and you can run the next request on it after the completion callback runs. If the server doesn't confirm the cancel within `cancelTimeout`, Tedious closes the connection, and you need a new one.

This example pauses after 5,000 rows and cancels while paused:

```javascript
let rows = 0;
const request = new Request('SELECT SalesOrderID, LineTotal FROM Sales.SalesOrderDetail', (err) => {
  console.log(`Rows received: ${rows}`);
  if (err) {
    console.log(`Request ended: ${err.code} ${err.message}`);
  }
});

request.on('row', () => {
  rows += 1;
  if (rows === 5000) {
    request.pause();
    setTimeout(() => request.cancel(), 100);
  }
});

connection.execSql(request);
```

```output
Rows received: 5000
Request ended: ECANCEL Canceled.
```

No rows arrive after the pause, and none arrive after the cancel. Tedious reads and discards the rows the server already sent.

## Read multiple result sets

A batch or stored procedure can return several result sets. Tedious emits `columnMetadata` at the start of each one, followed by its `row` events. Use `columnMetadata` to start a new set. This example runs two `SELECT` statements against AdventureWorksLT in one batch and counts the rows in each set:

```javascript
const sql = `
  SELECT ProductID, Name, ListPrice FROM SalesLT.Product
  WHERE ProductCategoryID = @categoryId ORDER BY ProductID;
  SELECT ProductCategoryID, Name FROM SalesLT.ProductCategory
  WHERE ProductCategoryID = @categoryId;`;

const sets = [];
const request = new Request(sql, (err) => {
  if (err) {
    console.error('Query failed:', err.code, err.message);
    return;
  }
  sets.forEach((set, i) => console.log(`Result set ${i + 1}: ${set.columns} (${set.rows} rows)`));
});
request.addParameter('categoryId', TYPES.Int, 18);

request.on('columnMetadata', (columns) => {
  sets.push({ columns: columns.map((column) => column.colName).join(', '), rows: 0 });
});
request.on('row', () => {
  sets[sets.length - 1].rows += 1;
});

connection.execSql(request);
```

```output
Result set 1: ProductID, Name, ListPrice (33 rows)
Result set 2: ProductCategoryID, Name (1 rows)
```

When the connection sets `useColumnNames: true`, `columnMetadata` receives an object keyed by column name instead of an array, so use `Object.keys(columns)` to read the names.

## Handle large values

Streaming works at the row level, not inside a value. Tedious reads a **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, or **xml** value in chunks from the network, collects all the chunks, and joins them into one `Buffer` before it converts the value and emits the row. Your `row` handler receives the complete value, and the whole value is in memory at once.

This example returns one row with a 20-MB **varchar(max)** value and one small row, and prints resident memory growth when each row arrives:

```javascript
const sql = `
  SELECT 1 AS Id, REPLICATE(CONVERT(varchar(max), 'x'), 20 * 1024 * 1024) AS Payload
  UNION ALL
  SELECT 2, 'small';`;

const before = process.memoryUsage().rss;
const request = new Request(sql, (err) => {
  if (err) {
    console.error('Query failed:', err.code, err.message);
  }
});

request.on('row', (columns) => {
  const [id, payload] = columns.map((column) => column.value);
  const growth = (process.memoryUsage().rss - before) / 1048576;
  console.log(`Row ${id}: ${payload.length} characters, rss +${growth.toFixed(1)} MB`);
});

connection.execSql(request);
```

The first row arrives with its full 20,971,520-character value. In three test runs, resident memory grew by about 140 MB to receive this one 20-MB value, because the received chunks, the joined buffer, and the converted string exist at the same time until garbage collection runs. The memory numbers change from run to run.

To limit memory for large values:

- Don't select large columns you don't need. Return a length with `DATALENGTH` or a key, and fetch the value only when you need it.
- Read a large value in slices with `SUBSTRING` in a loop, one request per slice, and write each slice before you request the next one.
- Store very large files in a file store, such as Azure Blob Storage, and keep a reference in the table.

## Stream a parameter value

Tedious can also stream in the other direction. When a parameter value implements `AsyncIterable`, such as an async generator or a Node.js `Readable`, Tedious reads it while it writes the request to the network, so it doesn't need the whole value in memory first. Tedious declares the parameter with `(max)` length.

| Type | Chunk type the iterable must yield | Declared as |
| --- | --- | --- |
| `TYPES.VarBinary` | `Buffer` | **varbinary(max)** |
| `TYPES.NVarChar` | `string` | **nvarchar(max)** |
| `TYPES.VarChar` | `string`, encoded with the collation code page | **varchar(max)** |

For `TYPES.NVarChar`, open a file stream with an encoding, such as `fs.createReadStream(path, 'utf8')`, so it yields strings. For `TYPES.VarBinary`, open it without an encoding so it yields buffers.

This example streams an 8-MB file named `sample-upload.bin` into a **varbinary(max)** column of a table variable:

```javascript
const fs = require('node:fs');

const sql = `
  DECLARE @uploads TABLE (Payload varbinary(max) NOT NULL);
  INSERT INTO @uploads (Payload) VALUES (@payload);
  SELECT DATALENGTH(Payload) AS Bytes FROM @uploads;`;

const request = new Request(sql, (err) => {
  if (err) {
    console.error('Upload failed:', err.code, err.message);
  }
});

// Large uploads can take longer than the default 15-second request timeout.
request.setTimeout(120000);
request.addParameter('payload', TYPES.VarBinary, fs.createReadStream('sample-upload.bin'));
request.on('row', (columns) => console.log(`Server received ${columns[0].value} bytes`));

connection.execSql(request);
```

```output
Server received 8388608 bytes
```

The request timeout starts when Tedious sends the request and stops when the first response arrives. The server doesn't respond until it receives the whole parameter value, so upload time counts against the timeout. For more information, see [Connection options](connection-options.md).

## Failure modes

You might see these errors when you stream results or parameter values:

| Error | Cause | What to do |
| --- | --- | --- |
| `RequestError`, code `ECANCEL`, message `Canceled.` | Your code called `request.cancel()`. | Treat it as an expected outcome of a cancel. The connection stays open and reusable, unless the server doesn't confirm the cancel within `cancelTimeout`. Then open a new connection. |
| `RequestError`, code `ETIMEOUT` | The first response didn't arrive within `requestTimeout` or `request.setTimeout()`. A large streamed parameter value can cause this, because the upload must finish first. | Raise the timeout for that request with `request.setTimeout()`. The connection stays open and reusable, unless the server doesn't confirm the cancel within `cancelTimeout`. Then open a new connection. |
| `TypeError`, message `Input parameter 'payload' could not be validated` | A parameter value that implements `AsyncIterable` yielded the wrong chunk type, for example a string for `TYPES.VarBinary`. | Yield `Buffer` chunks for `TYPES.VarBinary` and strings for `TYPES.NVarChar` and `TYPES.VarChar`. The connection stays usable for the next request. |
| `RequestError`, code `EINVALIDSTATE`, message `Requests can only be made in the LoggedIn state, not the SentClientRequest state` | Your code called `execSql` on a connection while a streamed request was still running, including while it was paused. | Wait for the completion callback, or use a second connection from a pool. |
| Rejected `query` promise, connection closed | The `onRow` callback passed to the production sample's `query` helper threw or its promise rejected, or the operation timeout expired. | Catch errors you can handle inside `onRow`. The pool discards the closed connection when it validates it. |

For retry decisions and error classification, see [Error handling and retry patterns](error-handling.md).

## Limitations

- A connection runs one request at a time. A paused or slow stream holds its connection until it completes or you cancel it.
- Tedious streams rows, not column values. Each **(max)** value is fully in memory when its row arrives.
- Tedious doesn't expose server-side cursors. A paused request keeps the query open on the server, which keeps its session busy and can hold locks, depending on the isolation level.
- The production sample's `query` helper doesn't retry a query after it delivers the first row to `onRow`.
- `rowCollectionOnRequestCompletion` and `rowCollectionOnDone` apply to every request on the connection. You can't turn them on for one request.

## Related content

- [Queries and statements](queries-statements.md)
- [Performance tuning](performance-tuning.md)
- [Connection pooling](connection-pooling.md)
- [Data type mappings](data-type-mappings.md)
- [Bulk operations](bulk-operations.md)
- [Error handling and retry patterns](error-handling.md)
- [Node.js driver for Microsoft SQL - Tedious](node-js-driver-for-sql-server.md)
