---
title: "Transactions with Tedious"
titleSuffix: Microsoft SQL
description: Begin, commit, and roll back transactions, use savepoints and the transaction helper, and choose isolation levels with the Tedious driver for Node.js.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Transactions with Tedious

Use a transaction when several Transact-SQL (T-SQL) statements must succeed or fail as one unit. You can run a transaction in three ways:

| Approach | Use it when |
| --- | --- |
| `beginTransaction`, `commitTransaction`, `rollbackTransaction`, and `saveTransaction` | You manage one `Connection` yourself and want explicit control over each step. |
| `connection.transaction(cb, isolationLevel)` | You manage one `Connection` yourself and want Tedious to commit, roll back, and nest calls through savepoints. |
| The `transaction` helper in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) | Your app uses a connection pool and needs rollback, retry after deadlocks, and cancellation. |

A transaction belongs to one connection. Every statement in it must run on that connection, and the connection runs one request at a time, so wait for each request's completion callback before you start the next one.

The snippets in this article assume an open `connection`, a Tedious `Connection` connected as in [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). They take `Request`, `TYPES`, and `ISOLATION_LEVEL` from `require('tedious')`. The pooled snippets in [Use the pooled transaction helper](#use-the-pooled-transaction-helper) assume `query` and `transaction` from the `app.js` file in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) instead. The examples run against the AdventureWorksLT sample database.

## Permissions

`BEGIN TRANSACTION`, `COMMIT TRANSACTION`, `ROLLBACK TRANSACTION`, and `SAVE TRANSACTION` require membership in the `public` role. Every database user has it. For more information, see [BEGIN TRANSACTION](../../../t-sql/language-elements/begin-transaction-transact-sql.md#permissions).

The snippets on a single connection write only to a local temporary table (`#TransactionNotes`), which any user can create. The `SNAPSHOT` snippet also needs `SELECT` on `SalesLT.Product`, and turning on `ALLOW_SNAPSHOT_ISOLATION` needs `ALTER` permission on the database. The isolation level snippet reads the session's own row from [sys.dm_exec_sessions](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-sessions-transact-sql.md), which every user can see.

The pooled snippets use the table `SalesLT.TediousTransactionsSample`. Creating it requires `CREATE TABLE` permission in the database and `ALTER` permission on the `SalesLT` schema. For more information, see [CREATE TABLE](../../../t-sql/statements/create-table-transact-sql.md#permissions). In your own app, grant only `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on the tables the transaction touches.

## Begin, commit, and roll back

Tedious exposes four transaction methods on `Connection`. Each takes a completion callback first. On Tabular Data Stream (TDS) 7.2 and later versions, which includes the default TDS 7.4, Tedious sends these as TDS transaction manager requests instead of T-SQL text.

| Method | Description |
| --- | --- |
| `beginTransaction(callback, name = '', isolationLevel = options.isolationLevel)` | Starts a transaction at `isolationLevel`. To pass an isolation level, also pass a name. An empty string is valid. |
| `commitTransaction(callback, name = '')` | Commits the open transaction. |
| `rollbackTransaction(callback, name = '')` | Rolls back the open transaction. When `name` is a savepoint name, it rolls back to that savepoint and leaves the transaction open. |
| `saveTransaction(callback, name)` | Creates a savepoint inside the open transaction. |

`connection.inTransaction` reports whether the server says a transaction is open. Tedious updates it from the server's transaction state notifications, so it also turns `false` when the server ends the transaction on its own.

The snippets on a single connection wrap these callback methods and `Request` in two promise helpers:

```javascript
const call = (start) => new Promise((resolve, reject) => {
  start((err) => (err ? reject(err) : resolve()));
});

const exec = (sql) => new Promise((resolve, reject) => {
  const rows = [];
  const request = new Request(sql, (err) => (err ? reject(err) : resolve(rows)));
  request.on('row', (columns) => rows.push(columns.map((column) => column.value)));
  connection.execSqlBatch(request);
});
```

`exec` sends each statement with `execSqlBatch`. `execSql` sends a statement through `sp_executesql`, and SQL Server drops a temporary table created inside `sp_executesql` when that call ends. For more information, see [Queries and statements](queries-statements.md).

Create the temporary table with `exec`, so it exists on the same connection. The output shown for each snippet assumes the table is empty when the snippet starts.

```javascript
await exec('CREATE TABLE #TransactionNotes (Note nvarchar(50) NOT NULL);');
```

Commit one row, roll back another, and read the table:

```javascript
await call((done) => connection.beginTransaction(done));
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'committed');");
console.log('inTransaction before commit:', connection.inTransaction);
await call((done) => connection.commitTransaction(done));
console.log('inTransaction after commit:', connection.inTransaction);

await call((done) => connection.beginTransaction(done));
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'rolled back');");
await call((done) => connection.rollbackTransaction(done));
console.log('inTransaction after rollback:', connection.inTransaction);

console.log('Rows:', await exec('SELECT Note FROM #TransactionNotes;'));
```

```output
inTransaction before commit: true
inTransaction after commit: false
inTransaction after rollback: false
Rows: [ [ 'committed' ] ]
```

When a step fails, roll back only if `connection.inTransaction` is `true`, and then rethrow the error. A rollback with no open transaction fails with error `3903`, and a commit with no open transaction fails with error `3902`.

```javascript
try {
  await call((done) => connection.beginTransaction(done));
  await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'one unit');");
  await call((done) => connection.commitTransaction(done));
} catch (err) {
  if (connection.inTransaction) {
    await call((done) => connection.rollbackTransaction(done));
  }
  throw err;
}
```

## Use savepoints

A savepoint marks a point inside a transaction that you can roll back to without abandoning the whole transaction. Call `saveTransaction(callback, name)` to create one, and pass the same name to `rollbackTransaction` to return to it. For more information, see [SAVE TRANSACTION](../../../t-sql/language-elements/save-transaction-transact-sql.md).

```javascript
await call((done) => connection.beginTransaction(done, 'orderBatch'));
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'before savepoint');");
await call((done) => connection.saveTransaction(done, 'beforeOptionalWork'));
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'after savepoint');");

await call((done) => connection.rollbackTransaction(done, 'beforeOptionalWork'));
console.log('After rollback to savepoint:', await exec('SELECT @@TRANCOUNT;'),
  'inTransaction:', connection.inTransaction);

await call((done) => connection.commitTransaction(done, 'orderBatch'));
console.log('Rows:', await exec('SELECT Note FROM #TransactionNotes;'));
```

```output
After rollback to savepoint: [ [ 1 ] ] inTransaction: true
Rows: [ [ 'before savepoint' ] ]
```

After the rollback to `beforeOptionalWork`, `@@TRANCOUNT` is still `1` and the transaction is still open. The commit keeps the row inserted before the savepoint.

## Use the transaction helper

`connection.transaction(cb, isolationLevel)` begins the transaction and passes the `txDone` function to `cb(err, txDone)`. Call `txDone(err, done, ...args)` when your work finishes:

- When `err` is `null` or `undefined`, Tedious commits and then calls `done(commitErr, ...args)`.
- When `err` is set and a transaction is still open, Tedious rolls back and then calls `done(rollbackErr || err, ...args)`.

The helper nests. If `connection.inTransaction` is already `true` when you call it, Tedious creates a savepoint named `_tedious_` followed by 20 random hexadecimal characters instead of beginning a new transaction. Inside a nested call:

- `txDone(null, done)` doesn't commit. It calls `done(null)`, and the enclosing call commits or rolls back the work later.
- `txDone(err, done)` rolls back to the savepoint, so only the nested work is undone.
- If you pass `isolationLevel`, Tedious runs `SET TRANSACTION ISOLATION LEVEL` for the rest of the session, not only for the nested work.

In the following snippet, the inner call fails and rolls back to its savepoint, and the outer call commits:

```javascript
const startTransaction = () => new Promise((resolve, reject) => {
  connection.transaction((err, txDone) => (err ? reject(err) : resolve(txDone)));
});
const finishTransaction = (txDone, err) => new Promise((resolve, reject) => {
  txDone(err, (txErr) => (txErr ? reject(txErr) : resolve()));
});

const outerDone = await startTransaction();
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'outer');");

const innerDone = await startTransaction();
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'inner');");
console.log('Inside nested call:', await exec('SELECT @@TRANCOUNT;'));
await finishTransaction(innerDone, new Error('Optional work failed'))
  .catch((innerErr) => console.log('Nested call rolled back:', innerErr.message));
console.log('After nested rollback:', await exec('SELECT @@TRANCOUNT;'),
  'inTransaction:', connection.inTransaction);

await finishTransaction(outerDone, null);
console.log('After outer commit: inTransaction:', connection.inTransaction);
console.log('Rows:', await exec('SELECT Note FROM #TransactionNotes;'));
```

```output
Inside nested call: [ [ 1 ] ]
Nested call rolled back: Optional work failed
After nested rollback: [ [ 1 ] ] inTransaction: true
After outer commit: inTransaction: false
Rows: [ [ 'outer' ] ]
```

To see the generated names, set `options.debug.payload` to `true` and listen for the connection's `debug` event. The event logs lines such as `Save Transaction: name=_tedious_<hex>` and `Rollback Transaction: name=_tedious_<hex>`.

## Choose an isolation level

Tedious exports `ISOLATION_LEVEL` from the package root:

| Constant | Value | Effect |
| --- | --- | --- |
| `ISOLATION_LEVEL.NO_CHANGE` | `0` | Keeps the session's current level. |
| `ISOLATION_LEVEL.READ_UNCOMMITTED` | `1` | Reads uncommitted changes. |
| `ISOLATION_LEVEL.READ_COMMITTED` | `2` | Reads committed changes. The default. |
| `ISOLATION_LEVEL.REPEATABLE_READ` | `3` | Holds shared locks on rows read until the transaction ends. |
| `ISOLATION_LEVEL.SERIALIZABLE` | `4` | Holds range locks so other sessions can't insert rows into the ranges read. |
| `ISOLATION_LEVEL.SNAPSHOT` | `5` | Reads a transactionally consistent version of the data from the start of the transaction. |

For the full semantics of each level, see [SET TRANSACTION ISOLATION LEVEL](../../../t-sql/statements/set-transaction-isolation-level-transact-sql.md).

Two connection options set defaults:

- `options.isolationLevel` (default `READ_COMMITTED`) is the level `beginTransaction` and `connection.transaction` use when you don't pass one.
- `options.connectionIsolationLevel` (default `READ_COMMITTED`) is the level Tedious sets when the connection opens and every time you call `connection.reset()`.

`beginTransaction` validates the level before it sends anything. A value outside `0` through `5` throws `RangeError`, and a non-number throws `TypeError`.

The isolation level that a transaction sets stays on the session after the transaction ends. Statements that run outside a transaction keep using it until the next `beginTransaction` sets a level, or until `reset()` restores `connectionIsolationLevel`. `reset()` also rolls back an open transaction. The following snippet reads the session's level from `sys.dm_exec_sessions`, where the values match the `ISOLATION_LEVEL` values:

```javascript
const sessionLevel = async () => (await exec(
  'SELECT transaction_isolation_level FROM sys.dm_exec_sessions WHERE session_id = @@SPID;'))[0][0];

await call((done) => connection.beginTransaction(done, '', ISOLATION_LEVEL.SERIALIZABLE));
await call((done) => connection.commitTransaction(done));
console.log('Level after SERIALIZABLE commit:', await sessionLevel());

await call((done) => connection.beginTransaction(done, '', ISOLATION_LEVEL.NO_CHANGE));
await call((done) => connection.reset(done));
console.log('After reset: inTransaction', connection.inTransaction,
  '@@TRANCOUNT', (await exec('SELECT @@TRANCOUNT;'))[0][0], 'level', await sessionLevel());
```

```output
Level after SERIALIZABLE commit: 4
After reset: inTransaction false @@TRANCOUNT 0 level 2
```

The pool in the production sample calls `reset()` before it hands out a connection, so a borrowed connection starts with no open transaction and the `connectionIsolationLevel` level. For the other session state `reset()` clears, see [Connection pooling](connection-pooling.md).

`SNAPSHOT` works only when the database's `ALLOW_SNAPSHOT_ISOLATION` option is `ON`. When it's `OFF`, `beginTransaction` still succeeds, but the first statement that reads user data fails with error `3952` and SQL Server ends the transaction. Check the setting in [sys.databases](../../../relational-databases/system-catalog-views/sys-databases-transact-sql.md) before you depend on `SNAPSHOT`:

```sql
SELECT name, snapshot_isolation_state_desc, is_read_committed_snapshot_on
FROM sys.databases
WHERE database_id = DB_ID();
```

The `is_read_committed_snapshot_on` column reports whether `READ_COMMITTED` reads use row versions instead of shared locks. For more information about row versioning, see the [Transaction locking and row versioning guide](../../../relational-databases/sql-server-transaction-locking-and-row-versioning-guide.md).

To turn on the option, run the following statement. For more information, see [ALTER DATABASE SET options](../../../t-sql/statements/alter-database-transact-sql-set-options.md).

```sql
ALTER DATABASE CURRENT SET ALLOW_SNAPSHOT_ISOLATION ON;
```

With the option on, pass `ISOLATION_LEVEL.SNAPSHOT` to `beginTransaction`:

```javascript
await call((done) => connection.beginTransaction(done, '', ISOLATION_LEVEL.SNAPSHOT));
const [[name]] = await exec('SELECT TOP (1) Name FROM SalesLT.Product ORDER BY ProductID;');
console.log('SNAPSHOT read:', name);
await call((done) => connection.commitTransaction(done));
```

```output
SNAPSHOT read: HL Road Frame - Black, 58
```

## Roll back automatically on error

By default, most runtime errors in SQL Server end only the failing statement. The transaction stays open with the work done before the error. Set `options.abortTransactionOnError` to `true` to run `SET XACT_ABORT ON` when the connection opens and on every `reset()`. With `XACT_ABORT` on, SQL Server rolls back the whole transaction on most runtime errors. For the exceptions, see [SET XACT_ABORT](../../../t-sql/statements/set-xact-abort-transact-sql.md).

Run the following snippet on a connection opened with the option you want to test. `reset()` drops temporary tables, so create `#TransactionNotes` again on that connection before you run it. The snippet inserts a row, and then fails a second insert with a NULL value:

```javascript
await call((done) => connection.beginTransaction(done));
await exec("INSERT INTO #TransactionNotes (Note) VALUES (N'first');");
try {
  await exec('INSERT INTO #TransactionNotes (Note) VALUES (NULL);');
} catch (err) {
  console.log(`Insert failed with ${err.number}`);
}
console.log('inTransaction:', connection.inTransaction,
  '@@TRANCOUNT:', (await exec('SELECT @@TRANCOUNT;'))[0][0],
  'rows:', await exec('SELECT Note FROM #TransactionNotes;'));
```

With `abortTransactionOnError` set to `false`, the default:

```output
Insert failed with 515
inTransaction: true @@TRANCOUNT: 1 rows: [ [ 'first' ] ]
```

With `abortTransactionOnError` set to `true`:

```output
Insert failed with 515
inTransaction: false @@TRANCOUNT: 0 rows: []
```

With `false`, the transaction stays open and still holds the first row. If your code commits after an error, the partial work commits too, so roll back explicitly. With `true`, the server has already rolled back, `connection.inTransaction` is `false`, and calling `rollbackTransaction` would fail with error `3903`. Check `connection.inTransaction` before you roll back.

The production sample sets `abortTransactionOnError: true` in its `config.js`.

## Use the pooled transaction helper

The production sample's `app.js` exports `transaction(operationName, work, options)`. It acquires one connection from the pool, begins a transaction, and passes `work` the `tx` object. Call `tx.query(sql, parameters, { onRow })` for each statement, and await each call before you start the next. When `work` returns, the helper commits and resolves with its return value. When `work` throws, the helper rolls back unless the server has already ended the transaction, and rethrows the error.

| Option | Default | Description |
| --- | --- | --- |
| `isolationLevel` | `ISOLATION_LEVEL.READ_COMMITTED` | The level passed to `beginTransaction`. |
| `safeToRepeat` | `false` | Allows a retry after a transient error during commit, when the outcome is unknown. |
| `signal` | None | `AbortSignal` that cancels the operation and closes the connection. |

The following snippets move money between two accounts in this table:

```sql
CREATE TABLE SalesLT.TediousTransactionsSample
(
    AccountId INT PRIMARY KEY,
    Balance DECIMAL (10, 2) NOT NULL CHECK (Balance >= 0)
);

INSERT INTO SalesLT.TediousTransactionsSample
VALUES (1, 100.00), (2, 0.00);
```

`transfer` runs both updates in one transaction:

```javascript
const transfer = (fromId, toId, amount) =>
  transaction('transfer-funds', async (tx) => {
    const debit = await tx.query(
      'UPDATE SalesLT.TediousTransactionsSample SET Balance = Balance - @amount WHERE AccountId = @id;',
      [
        { name: 'amount', type: TYPES.Decimal, value: amount, options: { precision: 10, scale: 2 } },
        { name: 'id', type: TYPES.Int, value: fromId }
      ]);
    const credit = await tx.query(
      'UPDATE SalesLT.TediousTransactionsSample SET Balance = Balance + @amount WHERE AccountId = @id;',
      [
        { name: 'amount', type: TYPES.Decimal, value: amount, options: { precision: 10, scale: 2 } },
        { name: 'id', type: TYPES.Int, value: toId }
      ]);
    if (debit.rowCount !== 1 || credit.rowCount !== 1) {
      throw new Error('Account not found');
    }
  });
```

The first transfer commits. The second violates the `CHECK` constraint and rolls back both updates:

```javascript
await transfer(1, 2, 30);
try {
  await transfer(1, 2, 500);
} catch (err) {
  console.log(`Transfer of 500 failed with ${err.number}`);
}

const { rows } = await query('read-balances',
  'SELECT AccountId, Balance FROM SalesLT.TediousTransactionsSample ORDER BY AccountId;',
  [], { safeToRepeat: true });
console.log(rows.map((row) => `${row.AccountId}=${row.Balance}`).join(', '));
```

```output
Transfer of 500 failed with 547
1=70, 2=30
```

Error `547` isn't retryable, so the helper rejects after the rollback. The helper treats retries this way:

- After a confirmed rollback, a deadlock (`1205`), lock timeout (`1222`), or transient error reruns the whole `work` callback on a fresh attempt. Don't put side effects outside the database, such as sending email, in `work`.
- If a transient error happens during commit, you can't tell whether the transaction committed. The helper retries only when you pass `safeToRepeat: true`. Pass it only when repeating all of the work is safe even if the earlier commit succeeded.
- If `tx.query` already passed a row to `onRow`, the helper doesn't retry, even after a confirmed rollback or with `safeToRepeat: true`.

For the classifier and backoff, see [Error handling and retry patterns](error-handling.md).

Drop the table when you're done:

```sql
DROP TABLE IF EXISTS SalesLT.TediousTransactionsSample;
```

## Failure modes

You might see these errors when you use the patterns in this article:

| Error | Cause | What to do |
| --- | --- | --- |
| `RequestError`, code `EREQUEST`, number `3902` | `commitTransaction` with no open transaction. | Check `connection.inTransaction` before you commit. |
| `RequestError`, code `EREQUEST`, number `3903` | `rollbackTransaction` with no open transaction, for example after `XACT_ABORT` already rolled back. | Check `connection.inTransaction` before you roll back. |
| `RequestError`, code `EREQUEST`, number `3952` | A transaction with `SNAPSHOT` isolation read data in a database with `ALLOW_SNAPSHOT_ISOLATION` set to `OFF`. | Turn on the database option, or use another level. |
| `RequestError`, code `EINVALIDSTATE` | `beginTransaction` called while another request is running on the connection. The message is `Requests can only be made in the LoggedIn state, not the SentClientRequest state`. | Wait for the previous request's completion callback. |
| `RangeError` or `TypeError` thrown synchronously | `beginTransaction` received an isolation level outside `0` through `5` or a non-number. | Pass one of the `ISOLATION_LEVEL` constants. |
| `RequestError`, code `EREQUEST`, numbers `515` or `547` | A statement inside the transaction failed. | Roll back, unless `XACT_ABORT` already did. |

To recognize deadlocks (`1205`) and lock timeouts (`1222`) and decide when to retry, see [Error handling and retry patterns](error-handling.md).

## Limitations

- A transaction is bound to one connection. Tedious can't run two requests at the same time inside one transaction.
- `connection.transaction` doesn't commit a nested call. Work in a nested call commits or rolls back with the outermost call.
- An isolation level passed to a nested `connection.transaction` call changes the level for the rest of the session.
- The isolation level a transaction sets stays on the session after commit or rollback until another `beginTransaction` or `reset()`.

## Related content

- [Queries and statements](queries-statements.md)
- [Error handling and retry patterns](error-handling.md)
- [Connection pooling](connection-pooling.md)
- [Stored procedures](stored-procedures.md)
- [Connection options](connection-options.md)
- [Node.js driver for Microsoft SQL - Tedious](node-js-driver-for-sql-server.md)
