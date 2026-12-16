---
title: "Error Handling and Retry Patterns with Tedious"
titleSuffix: Microsoft SQL
description: Identify Tedious connection and request errors, read Microsoft SQL messages, and decide which errors to retry in Node.js applications.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Error handling and retry patterns with Tedious

Tedious reports a failure in one of these places:

| Where | What arrives |
| --- | --- |
| `connection.connect(callback)` | `ConnectionError`, when the connection can't open. |
| `new Request(sql, callback)` | `RequestError`, `AggregateError` when one request raises more than one error, or `InputError` when Tedious can't write a parameter value while it sends the request. `InputError` has no `code`. |
| The connection `error` event | `ConnectionError`, when an open connection fails, for example when the socket drops. |
| The connection `errorMessage` and `infoMessage` events | Every error and informational message the server sends, including messages during login. |
| The request `error` event | An error from `connection.prepare` only. Every other request reports through its completion callback. |

Register the connection `error` listener before you call `connect`. Without a listener, Node.js throws the error and the process exits.

The examples use the AdventureWorksLT sample database. To set up a project and a connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). Snippets that use `connection` assume an open Tedious `Connection`, connected as in the quickstart, and the `Connection`, `Request`, `TYPES`, `RequestError`, and `ConnectionError` exports from `tedious`. Snippets that use `query`, `transaction`, or `isTransient` assume the `app.js` and `retry.js` files from the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql).

## Permissions

The request and connection examples need only permission to connect to the database, except the query that reads `SalesLT.Product`, which needs `SELECT` permission on that table. `RAISERROR` with a severity from 0 through 18 and `PRINT` work for any user. The fatal `RAISERROR('Fatal', 20, 1) WITH LOG` example needs membership in the **sysadmin** fixed server role or `ALTER TRACE` permission. For more information, see [RAISERROR](../../../t-sql/language-elements/raiserror-transact-sql.md).

The deadlock example creates and drops `SalesLT.TediousDeadlockSample`. It needs `CREATE TABLE` permission in the database and `ALTER` permission on the `SalesLT` schema. For more information, see [CREATE TABLE](../../../t-sql/statements/create-table-transact-sql.md#permissions).

## Identify the error type

Tedious exports `ConnectionError` and `RequestError`. Both extend `Error`, and `err.name` is `'Error'` for both, so test the type with `instanceof`, not `err.name`. A request that raises more than one server error completes with a built-in `AggregateError` instead, and the server errors are in its `errors` array.

```javascript
const describe = (err) => {
  if (err instanceof AggregateError) {
    return err.errors.map(describe).join('\n');
  }
  if (err instanceof RequestError) {
    return `RequestError ${err.code} number=${err.number} class=${err.class}: ${err.message}`;
  }
  return `${err.constructor.name}: ${err.message}`;
};

const request = new Request(
  "RAISERROR('First failure', 16, 1); RAISERROR('Second failure', 16, 1);",
  (err) => console.log(err ? describe(err) : 'Succeeded'));
connection.execSql(request);
```

```output
RequestError EREQUEST number=50000 class=16: First failure
RequestError EREQUEST number=50000 class=16: Second failure
```

Request errors follow these rules:

- A server error arrives as an error of type `RequestError` with code `EREQUEST`, and its `number` and `class` come from the server. For example, `SELECT 1 / 0;` fails with number `8134` and class `16`.
- Errors of type `AggregateError` have an empty message, no `code`, and no `number`. Check `errors` before you read `number`.
- Errors that Tedious raises itself, such as `EPARAM`, `ETIMEOUT`, and `ECANCEL`, have no `number`.
- After a timeout, a cancel, or a server error with a class below 20, the connection still runs the next request.
- A server error with a class of 20 or higher closes the connection. For example, after `RAISERROR('Fatal', 20, 1) WITH LOG;`, the request fails, the connection raises a `ConnectionError` with code `ESOCKET`, and the next request fails with `EINVALIDSTATE`. A cancel that the server doesn't confirm within `cancelTimeout` also closes the connection. Open a new connection in both cases.
- A second request started before the first completes fails at once with `EINVALIDSTATE` and the message `Requests can only be made in the LoggedIn state, not the SentClientRequest state`. The first request isn't affected.

### Error codes

| Class | `code` | Raised when |
| --- | --- | --- |
| `RequestError` | `EREQUEST` | The server returned an error for the request. `number`, `state`, and `class` are set. |
| `RequestError` | `EPARAM` | A parameter value failed validation for its type before the request was sent. `cause` holds the validation error. |
| `RequestError` | `ETIMEOUT` | The first response didn't arrive within `requestTimeout` or the value passed to `request.setTimeout`. |
| `RequestError` | `ECANCEL` | You called `request.cancel()`. |
| `RequestError` | `EINVALIDSTATE` | You started a request while the connection wasn't ready, for example while another request was running. |
| `RequestError` | `ECLOSE` | The connection closed before the request completed. |
| `RequestError` | `EVECTORNOTSUPPORTED` | A **vector** parameter, bulk load column, or table-valued parameter column needs a vector version that the connection didn't negotiate. Set `vectorTypeSupport`. For **float16** values, set `'v2'` and connect to a server that supports it. For more information, see [vector](data-type-mappings.md#vector). |
| `ConnectionError` | `ELOGIN` | The server rejected the login. |
| `ConnectionError` | `EVECTORSUPPORT` | The server acknowledged a vector version that Tedious didn't request. |
| `ConnectionError` | `ESOCKET` | The network connection failed. `cause` holds the underlying error. |
| `ConnectionError` | `ETIMEOUT` | The connection didn't open within `connectTimeout`. |

Each `RequestError` from the server also carries `serverName`, `procName`, and `lineNumber`. To look up an error number, see [Database engine errors](../../../relational-databases/errors-events/database-engine-events-and-errors.md).

## Read server messages

The connection `errorMessage` and `infoMessage` events receive every message the server sends, with `number`, `state`, `class`, `message`, `serverName`, `procName`, and `lineNumber`. They fire before the request callback.

Use them for messages that don't fail the request, such as `PRINT` output and the login messages `5701` and `5703`, and for server errors during login. `RAISERROR` with a severity of 10 or lower also arrives as `infoMessage`:

```javascript
connection.on('infoMessage', (msg) => console.log(`info ${msg.number} class=${msg.class}: ${msg.message}`));

const request = new Request("PRINT 'Progress message'; RAISERROR('Low severity', 10, 1);",
  (err) => console.log(err ? err.message : 'Succeeded'));
connection.execSql(request);
```

```output
info 0 class=0: Progress message
info 50000 class=0: Low severity
Succeeded
```

The server reports a severity of 10 as class `0`. To see the login messages, register the listeners before you call `connect`.

## Handle connection errors

A failed connection reports an error of type `ConnectionError` to the `connect` callback. Collect the server error numbers from the `errorMessage` event, because errors with code `ELOGIN` don't carry them, and read the network error from `cause`. `config` is the configuration object from the quickstart:

```javascript
const connection = new Connection(config);
const serverErrors = [];
connection.on('errorMessage', (msg) => serverErrors.push(msg.number));
connection.on('error', (err) => console.error('Connection failed:', err.code));

connection.connect((err) => {
  if (err instanceof ConnectionError) {
    const causes = err.cause?.errors ?? (err.cause ? [err.cause] : []);
    console.log(`${err.code} server errors=[${serverErrors}] causes=[${causes.map((c) => c.code)}]`);
    console.log(err.message);
  }
});
```

| Failure | `code` | Server errors | `cause` codes | `message` |
| --- | --- | --- | --- | --- |
| Wrong password | `ELOGIN` | `18456` | None | `Login failed for user '<user_id>'.` |
| Database doesn't exist | `ELOGIN` | `4060`, `18456` | None | `Login failed for user '<user_id>'.` |
| No listener on the port (`localhost`, port `9`) | `ESOCKET` | None | `ECONNREFUSED`, `ECONNREFUSED` | `Failed to connect to localhost:9 - Could not connect (sequence)` |
| Host name doesn't resolve | `ESOCKET` | None | `ENOTFOUND` | `Failed to connect to tedious-sample.invalid:1433 - getaddrinfo ENOTFOUND tedious-sample.invalid` |
| No answer within `connectTimeout` of `3000` | `ETIMEOUT` | None | None | `Failed to connect to <server>:1433 in 3000ms` |

Connection errors follow these rules:

- Errors with code `ELOGIN` have no `number`. Read the server error numbers from the `errorMessage` event during `connect`. The pool in the production baseline copies the last one to `err.number`.
- A missing database sends `4060` and then `18456`. The `ELOGIN` message is the last one, `Login failed`.
- `ESOCKET` wraps the real network error in `cause`. When Tedious can't connect to any address that the host name resolves to, `cause` is an error of type `AggregateError` with one error for each address it tried. The number of errors depends on how many addresses the host name resolves to on the client. In the previous table, `localhost` resolved to two addresses. On a client where it resolved to one, `cause` held one `ECONNREFUSED` error.

### Tedious login retries

Tedious can retry a login on its own. When the server rejects the login with error `4060`, `10928`, `10929`, `40197`, `40501`, or `40613`, Tedious waits `connectionRetryInterval` milliseconds, emits the connection `retry` event, and connects again, up to `maxRetriesOnTransientErrors` times.

| Option | Default |
| --- | --- |
| `maxRetriesOnTransientErrors` | `3` |
| `connectionRetryInterval` | `500` |

Tedious decides based on the last error message of the login. A missing database sends `4060` followed by `18456`, so the login fails without a retry, as in the previous table. Network errors such as `ESOCKET` and `ETIMEOUT` aren't retried by Tedious.

The production baseline sets `maxRetriesOnTransientErrors` to `0`, so its own `withRetry` function is the only retry layer and the backoff follows the Azure SQL guidance.

## Classify errors for retry

The production baseline's `retry.js` exports `isTransient`, which decides whether an error might succeed on a new connection. It follows these rules:

- An error with a server error number is transient only when the number is in `transientErrorNumbers`. Every other server error, such as `8134` or `18456`, is permanent, even when it wraps a transient cause.
- An error with no server error number and a `code` that isn't a network code, such as `EPARAM` or `ECANCEL`, is permanent. Network codes include `ECONNREFUSED` and `ETIMEOUT`. An error with neither a number nor a `code`, such as an `AggregateError`, is transient only when every inner error is transient. An `EREQUEST` error with a transient number, such as `40501`, can still be transient. The generic `ESOCKET` code doesn't decide by itself: `isTransient` checks its `cause` instead.
- When the error has the `cause` property or the `errors` array, every inner error must also be transient. One permanent inner error makes the whole error permanent.
- An error with code `ESOCKET` and no `cause` is permanent. When `cause` holds `ENOTFOUND` from a misspelled host name, the error is permanent. When `cause` holds `ECONNREFUSED`, it's transient.

Pass the error that the `query` or `transaction` helper rejects with:

```javascript
try {
  await query('divide-by-zero', 'SELECT 1 / 0;');
} catch (err) {
  console.log(`${err.code} ${err.number} isTransient=${isTransient(err)}`);
}
```

```output
EREQUEST 8134 isTransient=false
```

`isTransient` classifies the errors from the earlier sections as follows. The connection errors come from the baseline's pool, which sets `number` on both `ELOGIN` errors from the last `errorMessage`, `18456`.

| Error | `code` | `number` | `isTransient` |
| --- | --- | --- | --- |
| Divide by zero | `EREQUEST` | `8134` | `false` |
| Two `RAISERROR` statements | None | None (`errors` holds `50000`, `50000`) | `false` |
| Request timeout | `ETIMEOUT` | None | `true` |
| Cancel | `ECANCEL` | None | `false` |
| Wrong password | `ELOGIN` | `18456` | `false` |
| Database doesn't exist | `ELOGIN` | `18456` | `false` |
| No listener on the port | `ESOCKET` | None | `true` |
| Host name doesn't resolve | `ESOCKET` | None | `false` |
| Connect timeout | `ETIMEOUT` | None | `true` |

A request timeout counts as transient, but `withRetry` repeats a request that reached the server only when you allow it.

`withRetry` also retries deadlock victims (`1205`) and lock request timeouts (`1222`). Those errors leave the connection healthy, so `isTransient` returns `false` and the pool keeps the connection. `withRetry` doesn't retry `4060`, because a database that doesn't exist won't appear on retry.

### When withRetry repeats an operation

`isTransient` decides whether a retry might work. `withRetry` also decides whether a retry is safe:

- A failure before any caller SQL is sent, such as a failed login or a failed pool validation, is always retried when it's transient.
- After the request is sent, `withRetry` retries only when you pass `safeToRepeat: true` or the `transaction` helper confirms a rollback. `safeToRepeat` defaults to `false`.
- After a streamed row reaches your `onRow` callback, `withRetry` never retries.
- Each retry waits at least `baseDelay` (5 seconds by default) and doubles up to `maxDelay` (60 seconds), with up to 20 percent added jitter. It stops after `maxAttempts` (5) or when the next delay would pass the operation deadline.

Pass `safeToRepeat: true` only for reads and for writes that give the same result when they run twice:

```javascript
const { rows } = await query('read-products',
  'SELECT TOP (3) ProductID, Name FROM SalesLT.Product ORDER BY ProductID;',
  [], { safeToRepeat: true });
```

A timeout after the server commits an INSERT statement looks the same to the client as a timeout before it ran.

### Retry a deadlock

The Database Engine chooses one transaction in a deadlock as the victim, rolls it back, and returns error `1205`. The `transaction` helper confirms the rollback, so `withRetry` reruns the whole callback.

Create the sample table:

```sql
CREATE TABLE SalesLT.TediousDeadlockSample (Id int PRIMARY KEY, Hits int NOT NULL);
INSERT INTO SalesLT.TediousDeadlockSample VALUES (1, 0), (2, 0);
```

Two transactions update the same two rows in opposite order. Each one holds its first lock for a second, so both hold a lock before either asks for the other row:

```javascript
const update = (tx, id) => tx.query(
  'UPDATE SalesLT.TediousDeadlockSample SET Hits = Hits + 1 WHERE Id = @id;',
  [{ name: 'id', type: TYPES.Int, value: id }]);

const crossUpdate = (name, firstId, secondId) => transaction(name, async (tx) => {
  await update(tx, firstId);
  await tx.query("WAITFOR DELAY '00:00:01';");
  await update(tx, secondId);
});

await Promise.all([crossUpdate('update-1-then-2', 1, 2), crossUpdate('update-2-then-1', 2, 1)]);
```

Both calls resolve. `withRetry` logs the warning `Retryable SQL error, retrying` with number `1205` for the victim, waits for the backoff delay, and reruns the victim's callback. Afterward, both rows have `Hits` set to `2`: one committed update from each transaction. SQL Server picks the victim, so the operation name in the warning can differ between runs.

Drop the sample table:

```sql
DROP TABLE IF EXISTS SalesLT.TediousDeadlockSample;
```

## Configure timeouts

| Option | Default | Description |
| --- | --- | --- |
| `connectTimeout` | `15000` | Milliseconds before a connection attempt fails with `ETIMEOUT`. |
| `requestTimeout` | `15000` | Milliseconds to wait for the first response to a request before it fails with `ETIMEOUT`. Set `0` for no timeout. |
| `cancelTimeout` | `5000` | Milliseconds Tedious waits for the server to confirm a cancel or request timeout. After that, Tedious closes the connection with an error of type `ConnectionError` with code `ETIMEOUT`. |

To override `requestTimeout` for one request, call `request.setTimeout(milliseconds)` before you run it:

```javascript
const request = new Request("WAITFOR DELAY '00:00:05';", (err) => {
  console.log(`${err.code}: ${err.message}`);
});
request.setTimeout(1000);
connection.execSql(request);
```

```output
ETIMEOUT: Timeout: Request failed to complete in 1000ms
```

For every connection option, see [Connection options](connection-options.md).

## Failure modes

| Symptom | Cause | What to do |
| --- | --- | --- |
| The process exits with an unhandled `error` event. | The connection failed after login and no `error` listener was registered. | Register `connection.on('error', ...)` before `connect`. |
| `err.number` is `undefined` on a server error. | The request raised more than one error, so `err` is of type `AggregateError`. | Read `err.errors`. |
| `err.number` is `undefined` on `ELOGIN`. | Tedious doesn't copy the login error number. | Read it from the `errorMessage` event. |
| Every network failure is retried, including a misspelled host name. | The retry check looks at `ESOCKET` instead of its `cause`. | Classify the wrapped cause, as `isTransient` does. |
| A row is inserted twice after a timeout. | The operation was retried after the server committed it. | Retry a write only after a confirmed rollback, or pass `safeToRepeat: true` only when running it twice gives the same result. A failed `COMMIT` doesn't confirm a rollback. |

## Limitations

- Tedious retries a login only when the last login error is in its transient list. It doesn't retry requests.
- These errors weren't produced while testing this article, because they need Azure SQL failover, throttling, or a dropped connection: the Azure SQL numbers in `transientErrorNumbers`, `1222`, `ECONNRESET`, and a Tedious login retry. `isTransient` handles them by number or code.

## Related content

- [Transactions](transactions.md)
- [Connection pooling](connection-pooling.md)
- [Connection options](connection-options.md)
- [Azure SQL Database with Tedious](azure-sql.md)
- [Node.js driver for Microsoft SQL - Tedious](node-js-driver-for-sql-server.md)
