---
title: "Node.js Driver for Microsoft SQL - Tedious"
description: Overview and task hub for installing, configuring, querying, authenticating, and troubleshooting Node.js applications that use the Tedious driver for Microsoft SQL.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/10/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: overview
ai-usage: ai-assisted
---

# Node.js driver for Microsoft SQL - Tedious

Tedious is an open-source implementation of the Tabular Data Stream (TDS) protocol written in pure JavaScript. It connects Node.js applications on Windows, Linux, and macOS to SQL Server, Azure SQL Database, Azure SQL Managed Instance, SQL database in Microsoft Fabric, Warehouse in Microsoft Fabric, and the SQL analytics endpoint in Microsoft Fabric without a native client library. For the settings that Warehouse and the SQL analytics endpoint need, see [Connect to Warehouse and the SQL analytics endpoint](connection-configuration.md#connect-to-warehouse-and-the-sql-analytics-endpoint). The current release requires Node.js 22.0.0 and later versions, uses TDS 7.4 by default, and supports TDS 8.0 strict encryption through `encrypt: 'strict'`.

> [!NOTE]
> Microsoft contributes to Tedious but doesn't own the project. Support for Tedious is handled through the [Tedious GitHub repository](https://github.com/tediousjs/tedious/issues), not Microsoft Support.

## Choose your starting point

- To connect a Node.js app to Microsoft SQL, start with [Installation and system requirements](install.md) and [Quickstart: Connect and query](quickstart.md).
- To connect to Azure SQL with Microsoft Entra ID, start with [Authentication](authentication.md) and [Azure SQL Database](azure-sql.md).
- To reuse connections across requests, start with [Connection pooling](connection-pooling.md).
- To diagnose a failure, start with [Troubleshooting](troubleshooting.md) and [Error handling and retry patterns](error-handling.md).
- To move an existing app onto Tedious, start with [Migrate to Tedious](migrate-to-tedious.md).

## Production baseline for Azure SQL

Use these files as a starting point for a production Azure SQL application. The sample combines four files: `config.js` (environment-driven connection, pool, and retry settings), `pool.js` (a Tedious adapter for the Tarn connection pool), `retry.js` (the transient-error catalog and a `withRetry` wrapper), and `app.js` (pooled query, streaming, and transaction helpers with shutdown handling).

These files require the [CommonJS sample project](install.md#create-a-project-and-install-tedious). Save all four files in that project directory. If your application uses `"type": "module"`, use a separate sample project rather than changing the application's module type. Run the sample with `node app.js` after setting its environment variables.

Install [Tarn](https://github.com/knex/tarn.js), the generic pooling library also used by [node-mssql](https://github.com/tediousjs/node-mssql):

```bash
npm install tarn@3.1.2
```

Install the [credential dependency](authentication.md#install-the-credential-dependency). The production default uses `ManagedIdentityCredential` on an Azure host with managed identity enabled and database access granted. For local verification, explicitly select `azure-active-directory-default` and review its [credential-chain caveats](authentication.md#use-defaultazurecredential). The chain can select an unintended identity and add probing latency. It doesn't guarantee passwordless authentication or managed identity in Azure.

Read deployment-specific settings from the environment so the same build runs in every stage:

```javascript
// config.js

const { ManagedIdentityCredential } = require('@azure/identity');

const requireEnv = (name) => {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Missing required environment variable ${name}`);
  }
  return value;
};

const intEnv = (name, defaultValue, minimum = 0) => {
  const value = process.env[name];
  if (value === undefined) {
    return defaultValue;
  }
  const parsed = Number(value);
  if (!/^\d+$/.test(value) || !Number.isSafeInteger(parsed) ||
      parsed < minimum || parsed > 2147483647) {
    throw new Error(`Invalid integer environment variable ${name}`);
  }
  return parsed;
};

const authType = process.env.SQL_AUTH_TYPE ?? 'token-credential';
if (!['default', 'token-credential', 'azure-active-directory-default'].includes(authType)) {
  throw new Error('SQL_AUTH_TYPE must be default, token-credential, or azure-active-directory-default');
}

let authentication;
if (authType === 'default') {
  authentication = {
    type: 'default',
    options: { userName: requireEnv('SQL_USER'), password: requireEnv('SQL_PASSWORD') }
  };
} else if (authType === 'token-credential') {
  authentication = {
    type: 'token-credential',
    options: {
      credential: new ManagedIdentityCredential({ clientId: process.env.SQL_CLIENT_ID })
    }
  };
} else {
  authentication = { type: authType, options: { clientId: process.env.SQL_CLIENT_ID } };
}

const connectionConfig = {
  server: requireEnv('SQL_SERVER'),
  authentication,
  options: {
    database: requireEnv('SQL_DATABASE'),
    port: intEnv('SQL_PORT', 1433),
    encrypt: true,
    trustServerCertificate: false,
    connectTimeout: intEnv('SQL_CONNECT_TIMEOUT', 15000),
    requestTimeout: intEnv('SQL_REQUEST_TIMEOUT', 15000),
    cancelTimeout: intEnv('SQL_CANCEL_TIMEOUT', 5000),
    maxRetriesOnTransientErrors: intEnv('SQL_CONNECT_RETRIES', 0),
    connectionRetryInterval: intEnv('SQL_CONNECT_RETRY_INTERVAL', 5000, 1),
    abortTransactionOnError: true,
    appName: process.env.SQL_APP_NAME ?? 'tedious-example',
    useColumnNames: true
  }
};

// Longest time tedious can spend opening one connection, including its own login retries,
// plus 1 second so tedious fails with its own ETIMEOUT before Tarn times out the create.
const { connectTimeout, requestTimeout, maxRetriesOnTransientErrors, connectionRetryInterval } =
  connectionConfig.options;
const createTimeout = (maxRetriesOnTransientErrors + 1) * connectTimeout +
  maxRetriesOnTransientErrors * connectionRetryInterval + 1000;

const poolConfig = {
  max: intEnv('SQL_POOL_MAX', 10, 1),
  createTimeout,
  acquireTimeout: intEnv('SQL_POOL_ACQUIRE_TIMEOUT', createTimeout + requestTimeout, 1),
  maxIdleTime: intEnv('SQL_POOL_MAX_IDLE_TIME', 120000, 1),
  maxPending: intEnv('SQL_POOL_MAX_PENDING', 100, 1),
  shutdownTimeout: intEnv('SQL_SHUTDOWN_TIMEOUT', 30000, 1)
};

const retryConfig = {
  maxAttempts: intEnv('SQL_MAX_ATTEMPTS', 5, 1),
  baseDelay: intEnv('SQL_RETRY_BASE_DELAY', 5000),
  maxDelay: intEnv('SQL_RETRY_MAX_DELAY', 60000)
};

const operationTimeout = intEnv('SQL_OPERATION_TIMEOUT', 120000, 1);

module.exports = { connectionConfig, poolConfig, retryConfig, operationTimeout };
```

This sample requires the `SQL_SERVER` and `SQL_DATABASE` environment variables.

Optional environment variables:

- `SQL_AUTH_TYPE`: defaults to `token-credential`, which this sample configures with `ManagedIdentityCredential`. Set it to `azure-active-directory-default` for local development, or `default` to use a SQL login with `SQL_USER` and `SQL_PASSWORD`.
- `SQL_CLIENT_ID`: client ID for a user-assigned managed identity assigned to the host. With `token-credential`, omit it to use the system-assigned identity. With `azure-active-directory-default`, it configures the managed-identity step without restricting the chain.
- `SQL_PORT`: server port, default `1433`.
- `SQL_CONNECT_TIMEOUT`, `SQL_REQUEST_TIMEOUT`, `SQL_CANCEL_TIMEOUT`: timeouts in milliseconds, defaults `15000`, `15000`, and `5000`.
- `SQL_CONNECT_RETRIES`, `SQL_CONNECT_RETRY_INTERVAL`: Tedious login retry count and interval in milliseconds, defaults `0` and `5000`. Tedious itself defaults to `3` and `500`. The sample leaves Tedious login retries off so `withRetry` controls all retry timing.
- `SQL_POOL_MAX`, `SQL_POOL_MAX_IDLE_TIME`: pool size and maximum idle age in milliseconds, defaults `10` and `120000`.
- `SQL_POOL_ACQUIRE_TIMEOUT`: how long a caller waits for a validated connection, in milliseconds. The default is the connection creation budget plus `SQL_REQUEST_TIMEOUT`, which is `31000` with the other defaults. With a lower value, a caller can time out while a slow login is still in progress.
- `SQL_POOL_MAX_PENDING`: maximum number of callers waiting for acquisition, including connection validation, default `100`. Reject excess callers instead of building an unbounded queue.
- `SQL_OPERATION_TIMEOUT`, `SQL_SHUTDOWN_TIMEOUT`: overall operation deadline and shutdown grace period in milliseconds, defaults `120000` and `30000`. Lower `SQL_OPERATION_TIMEOUT` for interactive requests that can't wait through a failover.
- `SQL_MAX_ATTEMPTS`, `SQL_RETRY_BASE_DELAY`, `SQL_RETRY_MAX_DELAY`: request-level retry budget in attempts and milliseconds, defaults `5`, `5000`, and `60000`.

Use the host name on the server certificate for `SQL_SERVER`. For more information about connections by Internet Protocol (IP) address and certificate authority settings, see [Encryption and certificates](encryption-certificates.md).

Tedious doesn't include a connection pool, and one `Connection` handles one request at a time. Like node-mssql, this adapter uses Tarn's creation, validation, and destruction callbacks, with `min: 0` and `propagateCreateError: true`. Node-mssql validates connections with `SELECT 1`. This adapter validates with `connection.reset()` instead, which runs a batch that resets session state, so the next caller doesn't inherit another caller's temporary tables, open transactions, or session settings. A successful reset also proves the connection is alive, so validation costs one round trip.

```javascript
// pool.js

const { Connection } = require('tedious');
const { Pool } = require('tarn');

class ConnectionPool {
  #pool;
  #connections = new Set();
  #unusable = new WeakSet();
  #acquires = new Set();
  #closing = false;
  #closePromise;
  #destroyError;

  constructor(connectionConfig, poolConfig, logger) {
    this.config = connectionConfig;
    this.settings = poolConfig;
    this.logger = logger;
    this.#pool = new Pool({
      create: () => this.#create(),
      validate: (connection) => this.#validate(connection),
      destroy: (connection) => this.#destroy(connection),
      min: 0,
      max: poolConfig.max,
      acquireTimeoutMillis: poolConfig.acquireTimeout,
      createTimeoutMillis: poolConfig.createTimeout,
      destroyTimeoutMillis: 5000,
      idleTimeoutMillis: poolConfig.maxIdleTime,
      reapIntervalMillis: 1000,
      propagateCreateError: true,
      log: () => logger.warn({ message: 'Pool lifecycle warning' })
    });
    this.#pool.on('destroyFail', (id, connection, err) => {
      this.#destroyError = err;
      logger.error({ message: 'Pool connection destruction failed' });
    });
  }

  async acquire(signal) {
    signal?.throwIfAborted();
    if (this.#closing) {
      throw Object.assign(new Error('Pool is closing'), { code: 'EPOOLCLOSED' });
    }
    if (this.#acquires.size >= this.settings.maxPending) {
      throw Object.assign(new Error('Pool acquisition queue is full'), { code: 'EPOOLFULL' });
    }
    const pending = this.#pool.acquire();
    this.#acquires.add(pending);
    const abort = () => pending.abort();
    signal?.addEventListener('abort', abort, { once: true });
    try {
      const connection = await pending.promise;
      if (this.#closing || signal?.aborted) {
        this.#pool.release(connection);
        signal?.throwIfAborted();
        throw Object.assign(new Error('Pool is closing'), { code: 'EPOOLCLOSED' });
      }
      return connection;
    } catch (err) {
      signal?.throwIfAborted();
      throw err;
    } finally {
      signal?.removeEventListener('abort', abort);
      this.#acquires.delete(pending);
    }
  }

  release(connection, { discard = false } = {}) {
    if (discard) {
      this.#unusable.add(connection);
    }
    if (!this.#pool.release(connection)) {
      throw new Error('Connection was not leased from this pool');
    }
  }

  stats() {
    return {
      used: this.#pool.numUsed(),
      free: this.#pool.numFree(),
      pendingAcquires: this.#pool.numPendingAcquires(),
      pendingCreates: this.#pool.numPendingCreates()
    };
  }

  close() {
    if (this.#closePromise) {
      return this.#closePromise;
    }
    this.#closing = true;
    for (const pending of this.#acquires) {
      pending.abort();
    }
    let timer;
    const deadline = new Promise((resolve, reject) => {
      timer = setTimeout(() => {
        for (const connection of this.#connections) {
          connection.close();
        }
        reject(Object.assign(new Error('Pool shutdown deadline exceeded'), { code: 'ESHUTDOWN' }));
      }, this.settings.shutdownTimeout);
    });
    this.#closePromise = Promise.race([this.#pool.destroy(), deadline])
      .then(() => {
        if (this.#destroyError) {
          throw this.#destroyError;
        }
      })
      .finally(() => clearTimeout(timer));
    return this.#closePromise;
  }

  #create() {
    return new Promise((resolve, reject) => {
      const connection = new Connection(this.config);
      this.#connections.add(connection);
      let loginError;
      const capture = (error) => { loginError = error; };
      const clear = () => { loginError = undefined; };
      connection.on('errorMessage', capture);
      connection.on('retry', clear);
      connection.on('error', (err) => {
        this.#unusable.add(connection);
        this.logger.error({ message: 'Pool connection failed', code: err.code });
        reject(err);
        connection.close();
      });
      connection.once('end', () => {
        this.#connections.delete(connection);
        reject(new Error('Connection ended during creation'));
      });
      connection.connect((err) => {
        connection.removeListener('errorMessage', capture);
        connection.removeListener('retry', clear);
        if (err) {
          if (err.code === 'ELOGIN' && err.number === undefined &&
              loginError?.message === err.message) {
            err.number = loginError.number;
          }
          reject(err);
          connection.close();
        } else {
          resolve(connection);
        }
      });
    });
  }

  async #validate(connection) {
    if (connection.closed || this.#unusable.has(connection)) {
      return false;
    }
    return new Promise((resolve) => {
      connection.reset((err) => {
        if (err) {
          this.logger.warn({ message: 'Pool session reset failed', code: err.code });
        }
        resolve(!err);
      });
    });
  }

  #destroy(connection) {
    return new Promise((resolve) => {
      if (connection.closed) {
        resolve();
        return;
      }
      connection.once('end', resolve);
      connection.close();
    });
  }
}

module.exports = { ConnectionPool };
```

Tarn schedules acquisition, validation, idle eviction, and resource destruction. This adapter adds a bounded acquisition queue, resets sessions before lending connections, and reports pool counts through `stats()`. Export those counts to your metrics system: a growing `pendingAcquires` count means callers are waiting for connections. The adapter isn't the node-mssql API. If you want a higher-level SQL client with pooling included, evaluate [node-mssql](https://github.com/tediousjs/node-mssql). For more information, see [Connection pooling](connection-pooling.md).

Idle eviction runs every second. With `min: 0`, idle connections become eligible for destruction after `maxIdleTime`. Always close the pool when the application stops. `close()` rejects pending acquisitions and new work. It then waits for leased connections to return. If the shutdown deadline expires, it closes remaining connections and rejects instead of reporting a successful drain.

Acquisition has its own timeout. Tarn's creation timeout comes from `config.js`: one `connectTimeout` for each Tedious login attempt plus the retry intervals between them. Destruction uses a 5-second Tarn timeout. If the caller aborts, `acquire()` rejects for that caller, but a connection attempt that already started keeps running. If that connection arrives after a creation timeout, Tarn can reuse it or destroy it. When the shutdown deadline passes, `close()` also closes tracked connection attempts. Pass `{ discard: true }` to `release()` to destroy a connection instead of reusing it.

The pool captures SQL login error numbers from `errorMessage` because Tedious doesn't include them in `ELOGIN` errors. If you turn on Tedious login retries, the pool clears the captured details before each retry and attaches only the number matching the final login error, so the outer retry wrapper can distinguish transient failures from invalid credentials.

Classify transient failures and retry them with backoff in `retry.js`:

```javascript
// retry.js

const { retryConfig } = require('./config');
const { setTimeout: delay } = require('node:timers/promises');

// Transient error numbers. Retrying still requires an operation that's safe to repeat.
const transientErrorNumbers = new Set([
  64, 233, 4221, 10053, 10054, // Transport and connection-establishment failures.
  926, 40143, 40197, 40501, 40540, 40613, 42108, 42109, // Azure SQL failover and availability.
  10928, 10929, 49918, 49919, 49920 // Azure SQL resource governance and throttling.
]);

// Deadlock victim and lock-request timeout. The connection stays healthy, and after
// a rollback the whole transaction can run again.
const contentionErrorNumbers = new Set([1205, 1222]);

// Inspect the underlying transport error, not the generic ESOCKET wrapper.
const transientErrorCodes = new Set([
  'ECONNRESET', 'ECONNABORTED', 'ECONNREFUSED', 'EPIPE',
  'ETIMEDOUT', 'ETIMEOUT', 'EHOSTUNREACH', 'ENETUNREACH', 'EAI_AGAIN'
]);

const isTransient = (err) => {
  if (err?.number !== undefined) {
    if (!transientErrorNumbers.has(err.number)) {
      return false;
    }
  } else if (err?.code && err.code !== 'ESOCKET' && !transientErrorCodes.has(err.code)) {
    return false;
  }
  const causes = [
    ...(Array.isArray(err?.errors) ? err.errors : []),
    ...(err?.cause ? [err.cause] : [])
  ];
  if (causes.length > 0) {
    return causes.every(isTransient);
  }
  return transientErrorNumbers.has(err?.number) || transientErrorCodes.has(err?.code);
};

const isRetryable = (err) => isTransient(err) || contentionErrorNumbers.has(err?.number);

// Exponential backoff with up to 20 percent added jitter, so the first retry waits at least baseDelay.
const backoff = (attempt) => {
  const exponential = Math.min(retryConfig.maxDelay, retryConfig.baseDelay * 2 ** (attempt - 1));
  return Math.min(retryConfig.maxDelay, exponential * (1 + Math.random() * 0.2));
};

// The operation receives a progress object. Set requestSent before running caller SQL,
// rowsDelivered after a row reaches caller code, and rolledBack after a confirmed rollback.
const withRetry = async (logger, operationName, operation,
  { safeToRepeat = false, signal, deadline = Infinity } = {}) => {
  for (let attempt = 1; ; attempt += 1) {
    signal?.throwIfAborted();
    const progress = { requestSent: false, rowsDelivered: false, rolledBack: false };
    try {
      return await operation(progress);
    } catch (err) {
      signal?.throwIfAborted();
      const repeatable = !progress.requestSent ||
        ((progress.rolledBack || safeToRepeat) && !progress.rowsDelivered);
      const waitFor = backoff(attempt);
      if (!repeatable || attempt >= retryConfig.maxAttempts || !isRetryable(err) ||
          Date.now() + waitFor >= deadline) {
        throw err;
      }

      logger.warn({
        message: 'Retryable SQL error, retrying',
        operation: operationName,
        attempt,
        delayMs: Math.round(waitFor),
        code: err.code,
        number: err.number
      });
      await delay(waitFor, undefined, { signal });
    }
  }
};

module.exports = { isTransient, withRetry };
```

> [!NOTE]
> Retrying a timeout or disconnect can repeat an operation that the server already committed. `withRetry` always retries transient failures that happen before caller SQL is sent, such as a failed login or a failed pool validation. After the request is sent, it retries only when the caller sets `safeToRepeat: true` or the `transaction` helper confirms a rollback, and never after a streamed row reaches caller code. Set `safeToRepeat` only for operations you can safely repeat, such as the read-only queries in this example. `withRetry` uses the same backoff for error numbers `1205` (deadlock victim) and `1222` (lock-request timeout). The `transaction` helper reruns its whole callback after the rollback. The `query` helper retries these errors only with `safeToRepeat`, because a multi-statement batch can commit earlier statements before the error. `withRetry` doesn't retry error `4060` (cannot open database).

The default backoff follows the [Azure SQL guidance for transient errors](/azure/azure-sql/database/troubleshoot-common-connectivity-issues): wait at least 5 seconds before the first retry, then double the delay up to 60 seconds. With the defaults, the four retry delays total about 75 to 90 seconds, which fits within the 120-second operation deadline. `withRetry` stops early when the next delay would pass the deadline. The sample leaves Tedious login retries off, so `withRetry` is the only retry layer.

The classifier inspects wrapped causes and aggregate errors. Every underlying error must be recognized as transient. A generic `ESOCKET` code alone doesn't qualify, and permanent certificate, host name, or configuration errors aren't retried.

Wire the pool and the retry wrapper together in `app.js`:

```javascript
// app.js

const { Request, TYPES, ISOLATION_LEVEL } = require('tedious');
const { connectionConfig, poolConfig, operationTimeout } = require('./config');
const { ConnectionPool } = require('./pool');
const { isTransient, withRetry } = require('./retry');

const logger = {
  info: (fields) => console.log(JSON.stringify({ level: 'info', ...fields })),
  warn: (fields) => console.warn(JSON.stringify({ level: 'warn', ...fields })),
  error: (fields) => console.error(JSON.stringify({ level: 'error', ...fields }))
};

const pool = new ConnectionPool(connectionConfig, poolConfig, logger);

const toPlainRow = (row) =>
  Object.fromEntries(Object.entries(row).map(([name, column]) => [name, column.value]));

// Runs start(done) and settles on done. If the signal aborts first, closes the connection,
// because its session state is unknown.
const withAbort = (connection, signal, start) =>
  new Promise((resolve, reject) => {
    signal.throwIfAborted();
    const abort = () => {
      connection.close();
      reject(signal.reason);
    };
    signal.addEventListener('abort', abort, { once: true });
    const done = (err, value) => {
      signal.removeEventListener('abort', abort);
      if (err) {
        reject(err);
      } else {
        resolve(value);
      }
    };
    try {
      start(done);
    } catch (err) {
      done(err);
    }
  });

// Buffers rows unless onRow is supplied. onRow can return a promise to pause the stream.
const runRequest = (connection, sql, parameters, signal, progress, onRow) =>
  withAbort(connection, signal, (done) => {
    const rows = [];
    const fail = (err) => {
      done(err);
      connection.close();
    };
    const request = new Request(sql, (err, rowCount) => {
      done(err, onRow ? { rowCount } : { rowCount, rows });
    });

    for (const parameter of parameters) {
      request.addParameter(parameter.name, parameter.type, parameter.value, parameter.options);
    }

    request.on('row', (columns) => {
      const row = toPlainRow(columns);
      if (!onRow) {
        rows.push(row);
        return;
      }
      progress.rowsDelivered = true;
      let pending;
      try {
        pending = onRow(row);
      } catch (err) {
        fail(err);
        return;
      }
      if (typeof pending?.then === 'function') {
        request.pause();
        pending.then(() => request.resume(), fail);
      }
    });

    connection.execSql(request);
  });

// Acquires a connection, runs work, and returns the connection to the pool.
// After a transient error, the pool destroys the connection instead of reusing it.
const withConnection = (operationName, { safeToRepeat = false, signal } = {}, work) => {
  const deadline = Date.now() + operationTimeout;
  const timeout = AbortSignal.timeout(operationTimeout);
  const operationSignal = signal ? AbortSignal.any([signal, timeout]) : timeout;
  return withRetry(logger, operationName, async (progress) => {
    const connection = await pool.acquire(operationSignal);
    progress.requestSent = true;
    let discard = false;
    try {
      return await work(connection, operationSignal, progress);
    } catch (err) {
      discard = isTransient(err);
      throw err;
    } finally {
      pool.release(connection, { discard });
    }
  }, { safeToRepeat, signal: operationSignal, deadline });
};

const query = (operationName, sql, parameters = [], { safeToRepeat = false, signal, onRow } = {}) =>
  withConnection(operationName, { safeToRepeat, signal }, (connection, operationSignal, progress) =>
    runRequest(connection, sql, parameters, operationSignal, progress, onRow));

// Runs work on one connection inside a transaction. Await each tx.query call before starting the next.
// After a confirmed rollback, a retryable error reruns the whole callback.
const transaction = (operationName, work,
  { isolationLevel = ISOLATION_LEVEL.READ_COMMITTED, safeToRepeat = false, signal } = {}) =>
  withConnection(operationName, { safeToRepeat, signal }, async (connection, operationSignal, progress) => {
    await withAbort(connection, operationSignal,
      (done) => connection.beginTransaction(done, '', isolationLevel));
    let committing = false;
    try {
      const result = await work({
        query: (sql, parameters = [], { onRow } = {}) =>
          runRequest(connection, sql, parameters, operationSignal, progress, onRow)
      });
      committing = true;
      await withAbort(connection, operationSignal, (done) => connection.commitTransaction(done));
      return result;
    } catch (err) {
      // XACT_ABORT can roll back on the server first, which clears inTransaction.
      if (!connection.closed && connection.inTransaction) {
        await withAbort(connection, operationSignal, (done) => connection.rollbackTransaction(done))
          .catch(() => connection.close());
      }
      // A failed commit has an unknown outcome, so only a rollback before commit counts.
      progress.rolledBack = !committing && !connection.closed && !connection.inTransaction;
      throw err;
    }
  });

const shutdown = async (signal) => {
  logger.info({ message: 'Shutting down', signal });
  await pool.close();
};

const main = async () => {
  let stopping = false;
  const stop = (signal) => {
    if (stopping) {
      return;
    }
    stopping = true;
    shutdown(signal).catch(() => {
      logger.error({ message: 'Pool shutdown failed' });
      process.exitCode = 1;
    });
  };
  process.once('SIGINT', () => stop('SIGINT'));
  process.once('SIGTERM', () => stop('SIGTERM'));

  const { rows } = await query(
    'identify-session',
    'SELECT DB_NAME() AS [database], SUSER_SNAME() AS [login];',
    [],
    { safeToRepeat: true }
  );
  logger.info({ message: 'Connected', ...rows[0] });
  if (stopping) {
    return;
  }

  let tableCount = 0;
  await query(
    'stream-tables',
    'SELECT name, create_date FROM sys.objects WHERE type = @type ORDER BY name;',
    [{ name: 'type', type: TYPES.Char, value: 'U ' }],
    { safeToRepeat: true, onRow: () => { tableCount += 1; } }
  );
  logger.info({ message: 'Stream complete', rowCount: tableCount });
  if (stopping) {
    return;
  }

  const session = await transaction('read-in-transaction', async (tx) => {
    const { rows: [row] } = await tx.query('SELECT @@TRANCOUNT AS [tranCount];');
    return row;
  }, { safeToRepeat: true });
  logger.info({ message: 'Transaction complete', ...session });

  await pool.close();
};

if (require.main === module) {
  main().catch(async (err) => {
    logger.error({ message: 'Fatal error', type: err.name, code: err.code, number: err.number });
    process.exitCode = 1;
    try {
      await pool.close();
    } catch {
      logger.error({ message: 'Pool shutdown failed' });
    }
  });
}

module.exports = { query, transaction, poolStats: () => pool.stats(), shutdown };
```

Pass optional type settings in each parameter's `options` object, such as `{ precision: 18, scale: 2 }` for `TYPES.Decimal`.

Use fixed operation names such as `stream-tables` for logging. The sample doesn't log query text, parameter values, or raw error messages.

By default, `query` buffers all rows and returns them in `rows`, so use it for bounded results. For large results, pass an `onRow` callback instead. Each row goes to the callback as it arrives and isn't buffered. If the callback returns a promise, the request pauses until the promise settles, which limits memory when the consumer is slower than the server. If the callback throws or its promise rejects, the helper closes the connection and rejects. For more information, see [Streaming results](streaming-results.md).

Use `transaction` for work that must commit or roll back as a unit. The helper reserves one connection and begins the transaction at the requested isolation level. Your callback receives a `tx.query` function. When the callback returns, the helper commits. If the callback throws, the helper rolls back. Await each `tx.query` call before starting the next, because one connection runs one request at a time. With `abortTransactionOnError` set in `config.js`, the server rolls back the whole transaction on most runtime errors. The helper skips its own rollback when the server already ended the transaction, and closes the connection if a rollback fails. After a confirmed rollback, a deadlock, lock timeout, or transient error reruns the whole callback on a fresh attempt, so don't send email, call another service, or cause other side effects outside the database from the callback. If a transient error occurs during commit, you can't tell whether the transaction committed, so the helper retries it only when you set `safeToRepeat`. Set `safeToRepeat` on a transaction only when repeating all of its work is safe even if the earlier commit succeeded.

The overall operation deadline includes acquisition, validation, query execution, and retry delays. Pass an optional `AbortSignal` in the options to cancel earlier. If you cancel during a request, the helper closes the connection instead of returning a potentially incomplete session to the pool. After an ordinary query error, the helper returns the connection, and the pool resets it before reuse. After a transient error, the pool destroys the connection so the retry uses a new one. After a deadlock or lock timeout, the connection is still healthy, so the pool resets and reuses it.

Call `poolStats()` to read the pool's `used`, `free`, `pendingAcquires`, and `pendingCreates` counts for health checks and metrics.

For more information about each part of this baseline, see [Connection configuration](connection-configuration.md), [Connection options](connection-options.md), [Connection pooling](connection-pooling.md), [Error handling and retry patterns](error-handling.md), and [Authentication](authentication.md).

## Key features

- **Pure JavaScript**: No ODBC driver, no native compilation, and no platform-specific binaries.
- **Cross-platform**: Runs on Windows, Linux, and macOS anywhere Node.js runs.
- **First-party TypeScript declarations**: Type definitions ship with the package, so `@types/tedious` isn't needed.
- **Microsoft Entra ID authentication**: Managed identity, service principal, default credential chain, and access token flows.
- **TDS 8.0 strict encryption**: Set `encrypt: 'strict'` to negotiate TDS 8.0 instead of TDS 7.4.
- **Parameterized queries**: Typed parameters, output parameters, and prepared statements.
- **Table-valued parameters**: Pass a set of rows as one parameter through `connection.callProcedure`.
- **Bulk load**: High-volume inserts through `connection.newBulkLoad` and `connection.execBulkLoad`.
- **Streaming results**: Row-at-a-time reads with backpressure through `pause()` and `resume()`.
- **Connection-level retry**: `maxRetriesOnTransientErrors` retries eligible transient errors during login before your code sees them.

<a id="documentation"></a>

## Get started

| Article | Description |
| --- | --- |
| [Installation and system requirements](install.md) | Install Tedious and confirm your Node.js version meets the minimum. |
| [Quickstart: Connect and query](quickstart.md) | Connect, run a parameterized query, and insert a row. |

## Configure connections

| Article | Description |
| --- | --- |
| [Connection configuration](connection-configuration.md) | Build the config object: `server`, `authentication`, and the `options` bag. |
| [Connection options](connection-options.md) | Timeouts, packet size, `tdsVersion`, `appName`, and every other option with its default. |
| [Encryption and certificates](encryption-certificates.md) | `encrypt`, certificate validation, TDS 8.0 strict mode, and trusted certificate authority bundles. |
| [Authentication](authentication.md) | Microsoft Entra ID credentials, managed identity, service principals, access tokens, SQL logins, and Windows NT LAN Manager (NTLM) credentials. |
| [Security best practices](security-best-practices.md) | Parameterization, secrets handling, least privilege, and encryption settings. |

## Work with data

| Article | Description |
| --- | --- |
| [Data type mappings](data-type-mappings.md) | How Microsoft SQL types map to JavaScript values, and which `TYPES` constant to pass. |
| [Queries and statements](queries-statements.md) | `Request`, typed parameters, row events, prepared statements, and cancellation. |
| [Transactions](transactions.md) | `beginTransaction`, the `transaction` helper, savepoints, and isolation levels. |
| [Error handling and retry patterns](error-handling.md) | Tell `ConnectionError` from `RequestError`, and retry transient failures with backoff. |
| [Stored procedures](stored-procedures.md) | `callProcedure`, output parameters, and return values. |
| [Bulk operations](bulk-operations.md) | `newBulkLoad` and `execBulkLoad` for high-volume inserts. |
| [Table-valued parameters](table-valued-parameters.md) | Pass a set of rows as one parameter to a stored procedure. |
| [Stream large result sets](streaming-results.md) | Read large results row by row with `pause()` and `resume()` backpressure. |

## Deploy and operate

| Article | Description |
| --- | --- |
| [Connection pooling](connection-pooling.md) | Reuse connections, reset session state, and choose between `node-mssql` and your own pool. |
| [Azure SQL Database](azure-sql.md) | Connect to Azure SQL Database and Azure SQL Managed Instance, including read scale-out and failover group listeners. |
| [Testing](testing.md) | Write integration tests against a real SQL Server instance, isolate test data, and run the suite in a pipeline. |
| [Performance tuning](performance-tuning.md) | Packet size, connection reuse, streaming, bulk load, and parameter typing. |
| [Troubleshooting](troubleshooting.md) | Common connection and query failures, and the error codes they produce. |
| [Logging and diagnostics](logging-diagnostics.md) | Debug events, protocol tracing, and what to capture for a bug report. |

## Migrate to Tedious

| Article | Description |
| --- | --- |
| [Migrate to Tedious](migrate-to-tedious.md) | Move a Node.js app to Tedious from `msnodesqlv8`, `node-mssql`, or another database driver. |

## Related tasks

| Article | Description |
| --- | --- |
| [Support and lifecycle](support-lifecycle.md) | How the community maintains Tedious, where to file issues, which SQL services current releases support, and the Node.js versions they run on. |
| [What's new](whats-new.md) | Version history and the breaking changes in each major version. |
| [Limitations](limitations.md) | What Tedious doesn't do, and the workaround for each gap. |
| [FAQ](faq.yml) | Frequently asked questions about Tedious. |

<a id="request-a-feature"></a>

## Support

Tedious is community-supported software. Microsoft contributes to Tedious but doesn't own the project or provide Microsoft product support for it.

To get help, file an [issue in the Tedious GitHub repository](https://github.com/tediousjs/tedious/issues). For SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric service problems, use the support channel for that service.

<a id="community-resources"></a>

## Related content

- [Tedious on GitHub](https://github.com/tediousjs/tedious)
- [Tedious API documentation](https://tediousjs.github.io/tedious/)
- [Tedious on npm](https://www.npmjs.com/package/tedious)
- [Release notes](https://github.com/tediousjs/tedious/releases)
- [Connection libraries for SQL Server](../../sql-connection-libraries.md)
- [Driver feature support matrix](../../driver-feature-matrix.md)
- [Azure Node.js Developer Center](https://azure.microsoft.com/develop/nodejs/)
