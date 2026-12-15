---
title: "Connection Pooling with Tedious"
titleSuffix: Microsoft SQL
description: Reuse Microsoft SQL connections safely in Node.js with a Tarn-based pool for Tedious, including session reset, bounded queues, cancellation, sizing, and shutdown.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/08/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Connection pooling with Tedious

Tedious doesn't include a connection pool. A Tedious `Connection` runs one request at a time. If you start a second request before the first one's completion callback runs, the second request fails with `EINVALIDSTATE` and the message `Requests can only be made in the LoggedIn state, not the SentClientRequest state`. For more information about error codes, see [Error handling and retry patterns](error-handling.md#identify-the-error-type).

A web server handles many requests at once, so it can't share one `Connection`. Give each concurrent database operation its own connection from a pool. Opening a new connection for every operation costs a Transmission Control Protocol (TCP) connection, a Transport Layer Security (TLS) handshake, and a login each time.

| Approach | Use it when |
| --- | --- |
| The `ConnectionPool` adapter in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) | You use Tedious directly and want a pool with session reset, a bounded queue, cancellation, and shutdown. |
| [node-mssql](https://github.com/tediousjs/node-mssql) | You want a higher-level SQL client with a pool included. It's a third-party package, not a Microsoft driver. Version 12.8.1 depends on `tedious` `^19.2.2 \|\| ^20.0.0` and `tarn` `^3.0.2`. |
| One `Connection` and a queue | You want every operation to run in order, for example in a command-line tool. |

The examples in this article use the `ConnectionPool` class from `pool.js` in the [production sample](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql), with `connectionConfig` and `poolConfig` from its `config.js`. The `logger` argument is the logger that `app.js` creates. The session reset example assumes an open `connection`, a Tedious `Connection` connected as in [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The examples connect to the AdventureWorksLT sample database. Run the snippets inside an async function, because they use `await`.

## Permissions

The examples in this article need only permission to connect to the database. The session reset example also creates temporary tables, which any user can do, and calls [sp_set_session_context](../../../relational-databases/system-stored-procedures/sp-set-session-context-transact-sql.md), which any user can run.

## How the adapter works

`pool.js` wraps [Tarn](https://github.com/knex/tarn.js) 3.1.2. Tarn decides when to create, check, and destroy connections. The adapter supplies the Tedious part:

| Tarn callback | What the adapter does |
| --- | --- |
| `create` | Opens a Tedious `Connection`. When login fails with `ELOGIN`, it copies the server error number from the `errorMessage` event to `err.number`. |
| `validate` | Runs before Tarn lends any connection, including a new one. It returns `false` for a closed connection or one released with `{ discard: true }`. Otherwise it calls `connection.reset()`, which clears session state and proves the connection is alive in one round trip. |
| `destroy` | Closes the connection and waits for its `end` event. |

The adapter sets Tarn's `min` to `0` and `propagateCreateError` to `true`, so a login failure rejects the waiting caller instead of retrying inside Tarn. `withRetry` in `retry.js` decides whether to try again.

The adapter exposes four methods:

| Method | Description |
| --- | --- |
| `acquire(signal)` | Returns a connection. Rejects with `EPOOLFULL` when `maxPending` acquisitions are already in progress, with `EPOOLCLOSED` after `close()`, and with the signal's reason when `signal` aborts. |
| `release(connection, { discard })` | Returns a connection. With `discard: true`, the pool never lends it again, and Tarn destroys it the next time validation runs on it, when idle eviction removes it, or when the pool closes. Throws when the connection didn't come from this pool. |
| `stats()` | Returns `used`, `free`, `pendingAcquires`, and `pendingCreates` counts. |
| `close()` | Rejects waiting callers with an error whose message is `aborted`, and rejects new callers with `EPOOLCLOSED`. Waits for leased connections, and destroys every connection. Rejects with `ESHUTDOWN` when leased connections don't return within `shutdownTimeout`, and with the last destroy error when Tarn failed to destroy a connection while the pool was open or closing. |

`config.js` sets the pool options from environment variables. For the full list, see [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql).

| `poolConfig` property | Default | Tarn option |
| --- | --- | --- |
| `max` | `10` | `max` |
| `maxPending` | `100` | None. The adapter enforces it. |
| `createTimeout` | `16000` with the default connection settings | `createTimeoutMillis` |
| `acquireTimeout` | `31000` with the default connection settings | `acquireTimeoutMillis` |
| `maxIdleTime` | `120000` | `idleTimeoutMillis` |
| `shutdownTimeout` | `30000` | None. The adapter enforces it. |

## Test the pool limits

Create a pool with room for two connections and one waiting caller. The snippet overrides `max`, `maxPending`, and `shutdownTimeout` from `poolConfig` so the snippet reaches the limits quickly:

```javascript
const { ConnectionPool } = require('./pool');

const pool = new ConnectionPool(connectionConfig,
  { ...poolConfig, max: 2, maxPending: 1, shutdownTimeout: 2000 }, logger);
```

Lease both connections, add one waiting caller, and then try to add a second waiting caller. Abort the first waiting caller through its signal:

```javascript
const first = await pool.acquire();
const second = await pool.acquire();

const controller = new AbortController();
const waiting = pool.acquire(controller.signal);
console.log(pool.stats());

await pool.acquire().catch((err) => console.log(err.code));
controller.abort();
await waiting.catch((err) => console.log(err.name));
```

```output
{ used: 2, free: 0, pendingAcquires: 1, pendingCreates: 0 }
EPOOLFULL
AbortError
```

With both connections leased, the third caller waits, and `pendingAcquires` counts it. With `maxPending` callers already waiting, the next `acquire()` fails at once with `EPOOLFULL` instead of joining an unbounded queue. Aborting the signal rejects that caller with the signal's `AbortError`.

Release one connection normally and discard the other, and then acquire again:

```javascript
pool.release(first);
pool.release(second, { discard: true });
console.log(pool.stats());

const next = await pool.acquire();
console.log(next === first, pool.stats());
```

```output
{ used: 0, free: 2, pendingAcquires: 0, pendingCreates: 0 }
true { used: 1, free: 0, pendingAcquires: 0, pendingCreates: 0 }
```

Both released connections return to the free list. On the next `acquire()`, the connection released with `discard: true` fails validation and the pool destroys it, so `free` drops to `0`. The other connection is reset and lent again.

Close the pool while `next` is still leased, and then try to acquire:

```javascript
await pool.close().catch((err) => console.log(err.code));
await pool.acquire().catch((err) => console.log(err.code));
```

```output
ESHUTDOWN
EPOOLCLOSED
```

`close()` waits `shutdownTimeout` (2 seconds here) for the leased connection to return. When it doesn't return, `close()` closes it and rejects with `ESHUTDOWN`. Every `acquire()` after `close()` rejects with `EPOOLCLOSED`.

Release every connection you acquire inside `finally`:

```javascript
const connection = await pool.acquire();
try {
  // Run requests on connection here, one at a time.
} finally {
  pool.release(connection);
}
```

The `withConnection` helper in `app.js` does this for you. It releases with `discard: true` after a transient error, so the retry gets a new connection.

## Reset session state

A connection keeps session state between requests. A batch sent with `execSqlBatch` can change the database, `SET` options, and the isolation level, create temporary tables, or leave a transaction open. Without a reset, the next caller inherits all of it. The adapter calls `connection.reset()` before it lends any connection, including a new one. Tedious marks the batch it sends to reset the session on the server, and the batch reruns the session settings from your connection options:

```javascript
connection.reset((err) => {
  if (err) {
    console.error('Reset failed:', err.message);
  }
});
```

To see what `reset()` clears, send this batch on an open connection with `execSqlBatch`. It leaves behind the kind of state one borrower might hand to the next:

```sql
USE tempdb;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SET LANGUAGE Deutsch;
SET LOCK_TIMEOUT 1000;
SET NOCOUNT ON;
CREATE TABLE #ResetDemo (Id int);
CREATE TABLE ##ConnectionPoolingResetDemo (Id int);
EXECUTE sp_set_session_context N'tenant', N'contoso';
SET CONTEXT_INFO 0x01;
BEGIN TRANSACTION;
```

Azure SQL Database doesn't support `USE` to switch databases and returns error `40508`. On Azure SQL Database, remove the `USE tempdb;` line, and the database row shows the same database before and after.

Then run this query before and after `reset()`:

```sql
SELECT DB_NAME() AS [database],
  @@TRANCOUNT AS [open transactions],
  s.transaction_isolation_level AS [isolation level],
  @@LANGUAGE AS [language],
  @@LOCK_TIMEOUT AS [lock timeout],
  IIF(@@OPTIONS & 512 = 512, 'ON', 'OFF') AS [NOCOUNT],
  IIF(OBJECT_ID('tempdb..#ResetDemo') IS NULL, 'gone', 'exists') AS [#ResetDemo],
  IIF(OBJECT_ID('tempdb..##ConnectionPoolingResetDemo') IS NULL, 'gone', 'exists') AS [##ConnectionPoolingResetDemo],
  CAST(SESSION_CONTEXT(N'tenant') AS nvarchar(20)) AS [SESSION_CONTEXT],
  IIF(CONTEXT_INFO() IS NULL, 'NULL', 'set') AS [CONTEXT_INFO]
FROM sys.dm_exec_sessions AS s
WHERE s.session_id = @@SPID;
```

| Column | Before `reset()` | After `reset()` |
| --- | --- | --- |
| database | tempdb | AdventureWorksLT |
| open transactions | 1 | 0 |
| isolation level | 4 | 2 |
| language | Deutsch | us_english |
| lock timeout | 1000 | -1 |
| NOCOUNT | ON | OFF |
| #ResetDemo | exists | gone |
| ##ConnectionPoolingResetDemo | exists | gone |
| SESSION_CONTEXT | contoso | NULL |
| CONTEXT_INFO | set | NULL |

`reset()` rolls back the open transaction, returns to the database in the connection options, and restores the isolation level from `SERIALIZABLE` (`4`) to `READ COMMITTED` (`2`). It also drops both temporary tables the session created and clears `SESSION_CONTEXT` and `CONTEXT_INFO`. For more information about isolation levels after reset, see [Choose an isolation level](transactions.md#choose-an-isolation-level).

## Size the pool

Each pooled connection is one session on the server. Start from these points:

- Set `max` to the number of database operations you want to run at the same time in one process, not the number of HTTP connections. Requests beyond `max` wait in the queue.
- Multiply `max` by the number of app instances. Keep the total under the server's limit. For more information, see [Configure the user connections server configuration option](../../../database-engine/configure-windows/configure-the-user-connections-server-configuration-option.md). For Azure SQL Database, the service objective limits sessions and workers. For more information, see [Resource management in Azure SQL Database](/azure/azure-sql/database/resource-limits-logical-server).
- Set `maxPending` to the number of acquisitions you allow in progress at once. Every `acquire()` counts until it returns, even one that gets a free connection, so keep `maxPending` at or above `max`. Rejecting early with `EPOOLFULL` keeps memory bounded and lets a load balancer send traffic elsewhere.
- Watch `stats()`. When `pendingAcquires` stays above zero, callers wait for connections. Raise `max` only if the server has capacity. Otherwise, find the slow queries.
- Keep transactions short. A connection in a transaction stays leased until commit or rollback.

## Shut down the pool

Call `close()` when the app stops, for example from `SIGTERM`. `app.js` does this in `shutdown`. Callers that are waiting get an error whose message is `aborted`, and later callers get `EPOOLCLOSED`. If leased connections don't return within `shutdownTimeout`, `close()` closes them and rejects with `ESHUTDOWN`, so your process can exit instead of hanging on open sockets.

## Avoid tedious-connection-pool

Don't use the `tedious-connection-pool` package for new work. It isn't maintained. Its latest version, 1.0.5, was published in August 2016, and it depends on `tedious` `^1.14.0`, which doesn't include current Tedious releases. npm doesn't mark it as deprecated.

## Failure modes

| Error | Cause | What to do |
| --- | --- | --- |
| `RequestError`, code `EINVALIDSTATE` | Two requests ran on one connection at the same time. | Acquire a connection for each concurrent operation, and await each request on a connection before the next. |
| `EPOOLFULL` | `maxPending` acquisitions were already in progress. | Return an overloaded response, such as HTTP 503, or raise `max` if the server has capacity. |
| `EPOOLCLOSED` | `acquire()` ran after `close()` started. | Stop accepting work before you close the pool. |
| `ESHUTDOWN` | A leased connection didn't return within `shutdownTimeout`. | Find the code path that doesn't release its connection, or cancel long work on shutdown. |
| Tarn `TimeoutError`, message `operation timed out for an unknown reason` | No connection became available within `acquireTimeout`, or a login didn't finish within `createTimeout`. The error has no `code`, so check `err instanceof TimeoutError` with `TimeoutError` from `tarn`. | Check `stats()` for leaks or slow queries before you raise the timeout. When `pendingCreates` stays above zero, check how long logins take. |
| `Connection was not leased from this pool` | `release()` received a connection twice or from another pool. | Release each connection once, in `finally`. |

## Limitations

- The adapter doesn't keep a minimum number of idle connections, because `min` is `0`. The first requests after an idle period pay for a new login.
- `reset()` runs every time the pool lends a connection, which adds one round trip.

## Related content

- [Error handling and retry patterns](error-handling.md)
- [Transactions](transactions.md)
- [Connection options](connection-options.md)
- [Azure SQL Database with Tedious](azure-sql.md)
- [Node.js driver for Microsoft SQL - Tedious](node-js-driver-for-sql-server.md)
