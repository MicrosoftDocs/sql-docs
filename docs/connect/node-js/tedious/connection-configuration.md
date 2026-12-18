---
title: "Connection Configuration for Tedious"
description: "Configure Tedious connections for Microsoft SQL, including authentication, options, events, retries, and environment variables."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/10/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Connection configuration for Tedious

Tedious connects by using a configuration object instead of a connection string. Place credentials in `config.authentication.options` and connection behavior in `config.options`.

The runnable examples require the [CommonJS sample project](install.md#create-a-project-and-install-tedious) and the quickstart's [config.js](quickstart.md#create-the-connection-configuration). Run them from that project directory. If your application uses `"type": "module"`, use a separate sample project.

## Configuration object shape

The configuration object has two separate options objects. `config.authentication.options` holds authentication fields. `config.options` holds connection behavior, including `database` and `port`. The `server` field belongs at the top level.

```javascript
const { Connection } = require('tedious');

const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'default',
    options: {
      userName: process.env.SQL_USER,
      password: process.env.SQL_PASSWORD
    }
  },
  options: {
    database: '<database>',
    port: 1433,
    encrypt: true,
    trustServerCertificate: false
  }
};

const connection = new Connection(config);
```

> [!IMPORTANT]
> Don't place `database`, `port`, `encrypt`, or other connection behavior under `authentication.options`. Tedious ignores those settings there, so the connection uses the defaults instead.

## Read credentials from environment variables

Keep secrets out of source control and out of the config literal. Set environment variables before you start Node.js. For example, in Linux, macOS, or Git Bash:

```bash
export SQL_USER='<user_id>'
export SQL_PASSWORD='<password>'
node app.js
```

Then read them in the configuration:

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'default',
    options: {
      userName: process.env.SQL_USER,
      password: process.env.SQL_PASSWORD
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

For production apps on Azure, prefer Microsoft Entra ID with an [explicit credential](authentication.md#pass-a-credential-object), such as `ManagedIdentityCredential` on a host with managed identity enabled. Use `DefaultAzureCredential` for local development after reviewing its [identity-selection and latency caveats](authentication.md#use-defaultazurecredential).

## Connection lifecycle

Create a `Connection` object and register any events you need. Then call `connection.connect(callback)`. Creating the object doesn't open the socket.

```javascript
const { Connection } = require('tedious');
const config = require('./config');

const connection = new Connection(config);

connection.on('end', () => {
  console.log('Connection closed');
});

connection.on('error', (err) => {
  console.error('Connection error:', err.message);
  process.exitCode = 1;
});

connection.on('infoMessage', (info) => {
  console.log(`Database message ${info.number}: ${info.message}`);
});

connection.on('errorMessage', (error) => {
  console.error(`Database error ${error.number}: ${error.message}`);
});

connection.connect((err) => {
  if (err) {
    console.error('Connect callback failed:', err.message);
    process.exitCode = 1;
    return;
  }

  console.log('Connected');
  connection.close();
});
```

The `connect` event and the `connect()` callback both receive `err`. Use one pattern consistently in your app. Call `connection.close()` when you're done with the connection. Tedious emits `end` after the connection closes.

A single Tedious connection can run one request at a time. Tedious doesn't include a built-in connection pool. For more information about reusing connections in a web app, see [Connection pooling](connection-pooling.md).

### Sequence requests on one connection

Start the next request from the previous request's completion callback. Calling `execSql()` twice without waiting doesn't queue the second request. Tedious rejects a request made while the connection isn't ready with `EINVALIDSTATE`.

Save this example as `sequence.js` alongside the `config.js` from the [quickstart](quickstart.md#create-the-connection-configuration):

```javascript
const { Connection, Request } = require('tedious');
const config = require('./config');
const connection = new Connection(config);

connection.on('error', (err) => {
  console.error('Connection error:', err.message);
  process.exitCode = 1;
});

connection.connect((err) => {
  if (err) {
    console.error('Connection failed:', err.message);
    process.exitCode = 1;
    return;
  }

  const first = new Request('SELECT DB_NAME() AS database_name', (err) => {
    if (err) {
      console.error('First query failed:', err.message);
      process.exitCode = 1;
      connection.close();
      return;
    }

    const second = new Request('SELECT 42 AS answer', (err) => {
      connection.close();
      if (err) {
        console.error('Second query failed:', err.message);
        process.exitCode = 1;
      }
    });
    second.on('row', (columns) => console.log(columns[0].value));
    connection.execSql(second);
  });

  first.on('row', (columns) => console.log(columns[0].value));
  connection.execSql(first);
});
```

Run `node sequence.js`. Expect your database name followed by `42`. Both requests use the same connection, and it closes after the second request.

### Reuse and close connections deliberately

Use separate connections for concurrent requests. Bound the connection count across all application processes and replicas, not only within one process. A larger pool can increase contention on the database rather than improve throughput.

Keep a transaction on its leased connection until commit or rollback completes. Don't return a connection with an active request or transaction to a pool. Session state can survive between requests. If a pool uses `connection.reset(callback)` before reuse, wait for its callback and discard the connection if reset fails.

During shutdown, stop accepting work and wait for active requests within your shutdown budget. Then close idle connections. `close()` closes the session; it doesn't wait for queued application work or replay requests. After a connection error or `end`, create a replacement `Connection` rather than trying to revive the closed object.

## Set an application time budget

Treat pool acquisition, connection setup, request execution, result consumption, and cancellation as separate waits. `connectTimeout` doesn't bound the lifetime of a request to your web application. Login retries and application retries can also extend the total time.

Choose a budget that fits the caller's deadline. Set an acquisition timeout in your pool and connection and first-response timeouts in Tedious. Cancel work when the caller no longer needs it. Leave time to process cancellation and release or discard the connection. For more information about per-request overrides and cancellation, see [Choose request timeouts](connection-options.md#choose-request-timeouts).

## Connection retries

Tedious retries eligible transient errors reported during login by default. It doesn't retry every network or connection-timeout error. `maxRetriesOnTransientErrors` defaults to `3`, and `connectionRetryInterval` defaults to `500` milliseconds.

This example uses the local-development default credential chain. For production, replace the authentication object with your [selected credential](authentication.md#pass-a-credential-object).

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false,
    maxRetriesOnTransientErrors: 5,
    connectionRetryInterval: 1000
  }
};
```

Use the `retry` event if you want to log retry attempts:

```javascript
connection.on('retry', () => {
  console.log('Retrying connection');
});
```

Retries cover the initial connection. For more information about request retries, see [Error handling and retry patterns](error-handling.md).

## Connect to Warehouse and the SQL analytics endpoint

To connect to Warehouse in Microsoft Fabric or the SQL analytics endpoint in Microsoft Fabric, authenticate with [Microsoft Entra ID](authentication.md) and set `abortTransactionOnError` to `null` in `config.options`:

```javascript
options: {
  database: '<warehouse-name>',
  encrypt: true,
  abortTransactionOnError: null,
},
```

After login, Tedious sends one batch of `SET` statements. With `true` or the default `false`, that batch includes `SET XACT_ABORT`, which those services reject, so the whole batch fails. The connection still opens and the `connect` callback gets no error, but none of the batch's options apply. For example, `ANSI_NULLS` stays off, so `NULL = NULL` evaluates as true. The server error appears only in the connection's `errorMessage` event. The `null` value leaves `SET XACT_ABORT` out of the batch. The TypeScript declarations don't include `null` for this option, so TypeScript code needs a cast. For more information, see [tediousjs/tedious issue 1867](https://github.com/tediousjs/tedious/issues/1867).

If you can't set `abortTransactionOnError` to `null`, for example because another library builds the Tedious configuration, send these statements with `execSqlBatch` on the same connection after you connect, and wait for the batch to finish before you send other requests. Don't use `execSql`, because it runs through `sp_executesql`, and `SET` options it changes revert when it finishes. These statements are the default Tedious batch without `SET XACT_ABORT`:

```sql
SET ANSI_NULLS ON;
SET ANSI_NULL_DFLT_ON ON;
SET ANSI_PADDING ON;
SET ANSI_WARNINGS ON;
SET ARITHABORT ON;
SET CONCAT_NULL_YIELDS_NULL ON;
SET DATEFIRST 7;
SET DATEFORMAT mdy;
SET IMPLICIT_TRANSACTIONS OFF;
SET LANGUAGE us_english;
SET NUMERIC_ROUNDABORT OFF;
SET QUOTED_IDENTIFIER ON;
SET TEXTSIZE 2147483647;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

This workaround doesn't survive `connection.reset()`. A reset clears these settings on the server and resends the default batch, including `SET XACT_ABORT`, so the reset fails on these services. A pool that calls `reset()` before it lends a connection, like the one in [Reset session state](connection-pooling.md#reset-session-state), needs `abortTransactionOnError` set to `null`.

Tedious follows the server redirection that Warehouse and the SQL analytics endpoint send during login, and it validates the certificate against the server name in the redirect.

## Related content

- [Connection options](connection-options.md)
- [Authentication](authentication.md)
- [Encryption and certificates](encryption-certificates.md)
- [Connection pooling](connection-pooling.md)
