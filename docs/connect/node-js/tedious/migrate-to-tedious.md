---
title: "Migrate to Tedious"
titleSuffix: Microsoft SQL
description: "Move a Node.js application to the Tedious driver for SQL Server from node-mssql, msnodesqlv8, or a driver for another database, and verify that results don't change."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Migrate to Tedious

This article maps the APIs and connection settings you use today to their Tedious equivalents, and lists what to compare before you switch traffic. The examples target the `query` and `transaction` helpers from the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql), so the migrated code gets pooling, retry, and cancellation from the start.

## Decide whether to migrate

| You use | Move to Tedious when |
| --- | --- |
| [node-mssql](https://github.com/tediousjs/node-mssql) | You want direct control over connections, requests, and retry behavior, or you want to remove a layer. `node-mssql` already runs on Tedious, so the protocol and data type behavior stay the same. |
| [msnodesqlv8](https://github.com/TimelordUK/node-sqlserver-v8) | You want to stop shipping a native module and installing an ODBC driver on every host. |
| knex or Sequelize | Usually, don't migrate. Both libraries use Tedious directly for SQL Server. |
| TypeORM or Prisma | Usually, don't migrate. Both libraries reach SQL Server through `node-mssql`, which uses Tedious. |
| A driver for another database | You're moving the database to SQL Server. Most of the work is in the SQL. |

`node-mssql` and `msnodesqlv8` are third-party packages, not Microsoft drivers.

## Plan for the differences

Four differences account for most of the work:

- **Callbacks and events.** Tedious reports results through request callbacks and `row` events, and doesn't return promises. Write your application against promise helpers, such as the baseline `query` and `transaction` helpers.
- **One request at a time.** A connection runs one request at a time. A request that starts while another is running fails with `EINVALIDSTATE` in its callback. For more information, see [Run one request at a time](queries-statements.md#run-one-request-at-a-time).
- **No connection pool.** Use the Tarn adapter in the baseline. For more information, see [Connection pooling](connection-pooling.md).
- **No connection string.** Tedious takes a configuration object. For the translation, see [Map connection string keywords](#map-connection-string-keywords).

## Start from the production baseline

Create the four baseline files in a [CommonJS sample project](install.md#create-a-project-and-install-tedious), as described in [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). The rest of this article imports the helpers that `app.js` exports:

```javascript
// orders.js

const { TYPES } = require('tedious');
const { query, transaction } = require('./app');

const getOrder = async (orderId) => {
  const { rows } = await query(
    'get-order',
    'SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @orderId;',
    [{ name: 'orderId', type: TYPES.Int, value: orderId }],
    { safeToRepeat: true }
  );
  return rows[0];
};

module.exports = { getOrder, transaction };
```

`query` returns `{ rows, rowCount }`, where each row is a plain object keyed by column name. Set `safeToRepeat: true` only on statements that are safe to run twice, such as reads. For more information, see [Error handling and retry patterns](error-handling.md).

## Map connection string keywords

Tedious splits settings into two places. Credentials go in `authentication.options`, and the server name goes in `server`. Everything else goes in `options`. The baseline `config.js` reads these values from environment variables.

| ODBC keyword | ADO.NET keyword | Tedious setting |
| --- | --- | --- |
| `Server` | `Server` or `Data Source` | `server`. Place the port in `options.port`, not after a comma. |
| `Server=host\instance` | `Data Source=host\instance` | `server` and `options.instanceName`. Don't also set `options.port`. |
| `Database` | `Database` or `Initial Catalog` | `options.database` |
| `UID` and `PWD` | `User ID` and `Password` | `authentication.type` set to `'default'`, with `userName` and `password` in `authentication.options` |
| `Authentication=ActiveDirectoryMsi` | `Authentication=Active Directory Managed Identity` | `authentication.type` set to `'token-credential'` with an instance of `ManagedIdentityCredential`, as in the baseline |
| `Trusted_Connection=Yes` | `Integrated Security=True` | No equivalent. For more information, see [Replace Windows integrated authentication](#replace-windows-integrated-authentication). |
| `Encrypt` | `Encrypt` | `options.encrypt`: `true`, `false`, or `'strict'` |
| `TrustServerCertificate` | `TrustServerCertificate` | `options.trustServerCertificate` |
| `HostnameInCertificate` | `HostNameInCertificate` | `options.serverName` |
| `ConnectTimeout` (seconds) | `Connect Timeout` (seconds) | `options.connectTimeout` (milliseconds) |
| `APP` | `Application Name` | `options.appName` |
| `ApplicationIntent=ReadOnly` | `ApplicationIntent=ReadOnly` | `options.readOnlyIntent: true` |
| `MultiSubnetFailover` | `MultiSubnetFailover` | `options.multiSubnetFailover` |
| `Language` | `Current Language` | `options.language` |
| `PacketSize` | `Packet Size` | `options.packetSize` |

Convert every timeout from seconds to milliseconds. If `Connect Timeout=30` becomes `connectTimeout: 30`, it gives Tedious 30 milliseconds to connect.

Tedious has no setting for `ConnectRetryCount` and `ConnectRetryInterval`, which control idle connection resiliency in ODBC and ADO.NET. Tedious doesn't reconnect a broken connection. The baseline pool discards it and `withRetry` retries on a new one. For more information about each option and its default, see [Connection options](connection-options.md).

## Migrate from node-mssql

### Configuration

`node-mssql` accepts flat `user` and `password` keys and passes its `options` object to Tedious. Move the credentials into `authentication`:

```javascript
// node-mssql
const config = {
  server: '<server>.database.windows.net',
  database: '<database>',
  user: '<user_id>',
  password: '<password>',
  pool: { max: 10, idleTimeoutMillis: 30000 }
};
```

```javascript
// Tedious
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'default',
    options: { userName: '<user_id>', password: '<password>' }
  },
  options: { database: '<database>', encrypt: true, trustServerCertificate: false }
};
```

Move `pool` settings to the baseline pool: `pool.max` becomes `SQL_POOL_MAX`, and `pool.idleTimeoutMillis` becomes `SQL_POOL_MAX_IDLE_TIME`. If you passed a connection string to `node-mssql`, translate it with [Map connection string keywords](#map-connection-string-keywords).

Check these defaults, because `node-mssql` overrides some Tedious defaults:

| Setting | `node-mssql` 12.8.3 | Tedious |
| --- | --- | --- |
| `appName` | `'node-mssql'` | `'Tedious'`. The baseline reads `SQL_APP_NAME`. |
| `useColumnNames` | `false`, and `node-mssql` builds its own row objects | `false`. The baseline sets `true`. |
| `connectTimeout` and `requestTimeout` | `15000`, from `connectionTimeout` and `requestTimeout` | `15000` |
| `encrypt` and `trustServerCertificate` | `true` and `false` | `true` and `false` |

Monitoring that filters sessions by `program_name` sees a different value after the move unless you set `appName`.

### Queries and parameters

```javascript
// node-mssql
const result = await pool.request()
  .input('orderId', sql.Int, orderId)
  .query('SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @orderId;');
const rows = result.recordset;
```

```javascript
// Tedious, through the baseline helper
const { rows } = await query(
  'get-order',
  'SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @orderId;',
  [{ name: 'orderId', type: TYPES.Int, value: orderId }],
  { safeToRepeat: true }
);
```

Parameter names and `@name` placeholders don't change. `node-mssql` type constants such as `sql.Int` and `sql.NVarChar` become `TYPES.Int` and `TYPES.NVarChar` from `require('tedious')`.

Move type arguments into the parameter's `options` object. `sql.Decimal(10, 2)` becomes `TYPES.Decimal` with `options: { precision: 10, scale: 2 }`, and `sql.NVarChar(50)` becomes `TYPES.NVarChar` with `options: { length: 50 }`. Don't drop these options. `TYPES.Decimal` without `scale` rounds `12.34` to `12`, and nothing reports an error. For more information, see [Data type mappings](data-type-mappings.md#decimal-numeric-and-money).

`node-mssql` infers a type when you call `input` without one. Tedious always needs an explicit type.

### Results

| `node-mssql` result | Tedious equivalent |
| --- | --- |
| `result.recordset` | `rows` from the baseline `query` helper |
| `result.recordsets` | `row` events, with the `columnMetadata` event at the start of each result set. The baseline `query` helper collects the rows of every result set in one `rows` array. For more information, see [Read multiple result sets](streaming-results.md#read-multiple-result-sets). |
| `result.rowsAffected` | An array with one count for each statement. Tedious `rowCount`, in the request callback and in the object that `query` returns, is the sum of those counts. For the count of each statement, read `rowCount` from each `doneInProc` event. For more information, see [Count affected rows](queries-statements.md#count-affected-rows). |
| `result.output` | `returnValue` events on the request, one for each output parameter |
| `result.returnValue` | The `returnStatus` argument of the `doneProc` event |
| `request.stream = true` | The `onRow` option of `query`. For more information, see [Stream rows with the pooled query helper](streaming-results.md#stream-rows-with-the-pooled-query-helper). |

### Stored procedures

Replace `request.execute('dbo.GetOrder')` with `connection.callProcedure(request)`. Output parameters arrive as `returnValue` events, and the return status arrives in the `doneProc` event. To call a procedure through the pooled `query` helper, run it as T-SQL with `EXEC`. For more information, see [Stored procedures](stored-procedures.md).

### Transactions

`node-mssql` uses the `Transaction` object, and each request in the transaction is created from it. The baseline `transaction` helper reserves one connection, begins the transaction, and passes your callback the `tx.query` function that runs on that connection:

```javascript
await transaction('transfer-funds', async (tx) => {
  await tx.query(
    'UPDATE dbo.Accounts SET Balance = Balance - @amount WHERE AccountId = @from;',
    [
      { name: 'amount', type: TYPES.Decimal, value: 25, options: { precision: 19, scale: 4 } },
      { name: 'from', type: TYPES.Int, value: 1 }
    ]
  );
  await tx.query(
    'UPDATE dbo.Accounts SET Balance = Balance + @amount WHERE AccountId = @to;',
    [
      { name: 'amount', type: TYPES.Decimal, value: 25, options: { precision: 19, scale: 4 } },
      { name: 'to', type: TYPES.Int, value: 2 }
    ]
  );
});
```

The helper commits when the callback returns and rolls back when it throws. Await each `tx.query` call before you start the next. Don't call the pooled `query` helper inside the callback, because it acquires a different connection and runs outside the transaction. For more information, see [Use the pooled transaction helper](transactions.md#use-the-pooled-transaction-helper).

### Bulk load

Replace `sql.Table` and `request.bulk(table)` with `connection.newBulkLoad` and `connection.execBulkLoad`. Column definitions move from `table.columns.add` to `bulkLoad.addColumn`, with the same type and `nullable` settings. For more information, see [Load an array of rows](bulk-operations.md#load-an-array-of-rows).

### Errors

| `node-mssql` | Tedious |
| --- | --- |
| `err.name` is `'RequestError'` or `'ConnectionError'` | `err.name` is `'Error'`. Test with `instanceof RequestError` or `instanceof ConnectionError`. |
| `err.code` is `'EREQUEST'` for a server error | `err.code` is `'EREQUEST'` |
| `err.number`, `err.class`, and `err.state` | The same properties on `RequestError` |
| `err.precedingErrors` holds earlier errors from the same request | The request fails with `AggregateError`, and `err.errors` holds every error. `AggregateError` has no `code` or `number`. |
| `err.originalError` holds the Tedious error | No wrapper. You receive the Tedious error. |

Rewrite code that reads `err.name`, `err.precedingErrors`, or `err.originalError`. For more information, see [Identify the error type](error-handling.md#identify-the-error-type).

## Migrate from msnodesqlv8

`msnodesqlv8` calls the Microsoft ODBC Driver for SQL Server through a native module. Tedious is written in JavaScript and implements the Tabular Data Stream (TDS) protocol itself, so the migration removes the ODBC driver and the native build from your deployment.

### Connection

Translate the ODBC connection string with [Map connection string keywords](#map-connection-string-keywords). For example, `Server=<server>,1433;Database=<database>;UID=<user_id>;PWD=<password>;Encrypt=yes;` becomes this configuration:

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'default',
    options: { userName: '<user_id>', password: '<password>' }
  },
  options: { port: 1433, database: '<database>', encrypt: true, trustServerCertificate: false }
};
```

### Replace Windows integrated authentication

`Trusted_Connection=Yes` signs in as the Windows account that runs the process. Tedious can't use that identity, and it doesn't implement Kerberos. Choose a replacement before you start, because it can require changes outside your application:

- Microsoft Entra ID authentication, such as managed identity. For more information, see [Authentication](authentication.md).
- `ntlm` with an explicit user name, password, and domain. For more information, see [Windows NTLM authentication](authentication.md#windows-ntlm-authentication).
- A SQL Server login.

### Replace positional parameters

`msnodesqlv8` uses `?` placeholders and an array of values. Tedious uses named `@name` parameters with explicit types:

```javascript
// msnodesqlv8
conn.query('SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = ?;', [orderId], callback);
```

```javascript
// Tedious, through the baseline helper
const { rows } = await query(
  'get-order',
  'SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @orderId;',
  [{ name: 'orderId', type: TYPES.Int, value: orderId }],
  { safeToRepeat: true }
);
```

A `?` placeholder left in the SQL text fails at run time with `RequestError`, and its `number` is `102`:

```output
Incorrect syntax near '?'.
```

Search your source for `?` placeholders in SQL strings before you run the tests.

## Migrate from a driver for another database

When you move an application from MySQL or PostgreSQL, plan for these changes in the SQL:

- **Placeholders.** `?` and `$1` become `@name` parameters.
- **Identifier quoting.** Backticks become square brackets. Double-quoted identifiers work, because Tedious turns on `QUOTED_IDENTIFIER` by default.
- **Generated keys.** There's no `insertId` or `RETURNING`. Add an `OUTPUT INSERTED` clause to the `INSERT`. Don't read `SCOPE_IDENTITY()` in a separate `query` call. Each call runs through `sp_executesql` in its own scope, so it returns `NULL`.
- **Paging.** `LIMIT` and `OFFSET` become `OFFSET ... ROWS FETCH NEXT ... ROWS ONLY`, which requires `ORDER BY`.
- **Temporary tables.** A temporary table such as `#temp` that you create in one `query` call is gone in the next. Create and use it in one batch. For more information, see [A temporary table disappears](troubleshooting.md#a-temporary-table-disappears).
- **Data types.** For how JavaScript values map to SQL types, see [Data type mappings](data-type-mappings.md).

## Verify results match

A migration can change a value without an error. A decimal loses its scale, or a date shifts by a time zone. Before you switch traffic, run the queries your application depends on through the old code path and the new one against the same database, and compare the values that come back.

Pay most attention to columns and parameters of these types:

- **decimal**, **numeric**, and **money**. Set `precision` and `scale` on every parameter. For more information, see [decimal, numeric, and money](data-type-mappings.md#decimal-numeric-and-money).
- **bigint**. For more information, see [bigint](data-type-mappings.md#bigint).
- **datetime2** and **datetimeoffset**. For more information, see [Date and time values](data-type-mappings.md#date-and-time-values).
- **nvarchar** with an explicit length. For more information, see [Strings and code pages](data-type-mappings.md#strings-and-code-pages).

To keep these comparisons in your test suite, see [Testing](testing.md).

## Related content

- [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql)
- [Connection options](connection-options.md)
- [Connection pooling](connection-pooling.md)
- [Data type mappings](data-type-mappings.md)
- [Error handling and retry patterns](error-handling.md)
- [Limitations](limitations.md)
