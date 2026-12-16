---
title: "Connection Options for Tedious"
description: "Reference for Tedious connection options, defaults, and Microsoft SQL connection behavior."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: reference
ai-usage: ai-assisted
---

# Connection options for Tedious

Tedious stores connection behavior under `config.options`. Credentials belong under `config.authentication.options`.

The tables describe Tabular Data Stream (TDS) settings and session behavior for the current driver. Connections use Transmission Control Protocol (TCP). Named-instance discovery uses User Datagram Protocol (UDP).

## Network and database options

| Option | Default | Description |
| --- | --- | --- |
| `database` | Server default | Database to connect to. |
| `port` | `1433` | TCP port to connect to. Mutually exclusive with `instanceName`. |
| `instanceName` | None | Named instance to connect to. Mutually exclusive with `port`. Requires SQL Server Browser and UDP port 1434. |
| `connectTimeout` | `15000` | Milliseconds before a connection attempt is considered failed. |
| `requestTimeout` | `15000` | Milliseconds to wait for the first response message. The timer stops before results are consumed. Use `0` for no request timeout. |
| `cancelTimeout` | `5000` | Milliseconds before a request cancel is considered failed. |
| `maxRetriesOnTransientErrors` | `3` | Maximum retries for eligible transient errors reported during login. Doesn't cover every network or connection-timeout error. |
| `connectionRetryInterval` | `500` | Milliseconds between connection retries after a transient connection failure. |
| `multiSubnetFailover` | `false` | Requests faster recovery when an availability group listener fails over across subnets. |
| `readOnlyIntent` | `false` | Requests read-only access from an availability group. |
| `packetSize` | `4096` | TDS packet size in bytes, subject to negotiation with the server. |
| `tdsVersion` | `'7_4'` | TDS version to request. Use `'7_4'` with current servers. |
| `localAddress` | None | Local network interface address to connect from. |

`instanceName` and `port` are mutually exclusive. Use `port` when you know the TCP port. Use `instanceName` only when SQL Server Browser runs on the server and UDP port 1434 is reachable.

`requestTimeout` doesn't limit total execution time or result consumption after the first response message arrives. To set a deadline that covers result consumption, use an application timer and call `request.cancel()` when it expires.

## Choose request timeouts

Use `request.setTimeout(milliseconds)` before `execSql()` to override `requestTimeout` for one request. A value of `0` disables this driver timer for that request. It doesn't disable an application deadline or a server-side limit.

This complete diagnostic uses a one-second first-response timeout with a three-second server wait. Use the [CommonJS sample project](install.md#create-a-project-and-install-tedious) and the quickstart's [config.js](quickstart.md#create-the-connection-configuration). If your application uses `"type": "module"`, use a separate sample project. Save the script as `timeout.js` in the sample project directory, and run `node timeout.js`:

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

  const request = new Request("WAITFOR DELAY '00:00:03'; SELECT 42 AS answer;", (err) => {
    connection.close();
    if (err?.code === 'ETIMEOUT') {
      console.log('Expected first-response timeout');
    } else if (err) {
      console.error('Query failed:', err.message);
      process.exitCode = 1;
    } else {
      console.error('The query completed without the expected timeout');
      process.exitCode = 1;
    }
  });

  request.setTimeout(1000);
  connection.execSql(request);
});
```

Expect `Expected first-response timeout`. Don't use `WAITFOR` in an application health check. This example deliberately delays a session to demonstrate the timeout.

For an end-to-end deadline, clear your application timer in the request callback, and wait for that callback after calling `cancel()`. Cancellation can take time. If the server doesn't acknowledge it within `cancelTimeout`, Tedious closes the connection. Neither cancellation nor a lost response proves that a write didn't commit. Check the outcome before repeating a write.

## Encryption and TLS options

Transport Layer Security (TLS) protects the connection.

| Option | Default | Description |
| --- | --- | --- |
| `encrypt` | `true` | Encrypts the connection for TDS 7.x when set to `true`. The string `'strict'` selects TDS 8.0. |
| `trustServerCertificate` | `false` | Skips server certificate validation for TDS 7.x when set to `true`. Ignored with `encrypt: 'strict'`, which retains certificate validation. Keep it `false` for production. |
| `cryptoCredentialsDetails` | `{}` | TLS secure context options passed to Node.js. Use it to supply a trusted certificate authority bundle. |
| `serverName` | `undefined` | Overrides the name used for certificate validation. Without an override, Tedious uses `server` and omits the TLS server name indication (SNI) extension for an Internet Protocol (IP) address. |

For more information about certificates, see [Encryption and certificates](encryption-certificates.md).

Tedious ignores [Always Encrypted](../../../relational-databases/security/encryption/always-encrypted-database-engine.md) settings, such as `columnEncryptionSetting`, in the connection options. It doesn't encrypt parameters for or decrypt results from Always Encrypted columns.

## Session SET options

| Option | Default | Description |
| --- | --- | --- |
| `abortTransactionOnError` | `false` | Sets `SET XACT_ABORT`. Rolls back a transaction automatically when an error occurs. Set `null` to leave the statement out, which Warehouse and the SQL analytics endpoint in Microsoft Fabric require. For more information, see [Connect to Warehouse and the SQL analytics endpoint](connection-configuration.md#connect-to-warehouse-and-the-sql-analytics-endpoint). |
| `enableAnsiNull` | `true` | Sets `SET ANSI_NULLS`. |
| `enableAnsiNullDefault` | `true` | Sets `SET ANSI_NULL_DFLT_ON`. New columns are nullable by default. |
| `enableAnsiPadding` | `true` | Sets `SET ANSI_PADDING`. |
| `enableAnsiWarnings` | `true` | Sets `SET ANSI_WARNINGS`. |
| `enableArithAbort` | `true` | Sets `SET ARITHABORT`. Ends a query on overflow or divide by zero. |
| `enableConcatNullYieldsNull` | `true` | Sets `SET CONCAT_NULL_YIELDS_NULL`. |
| `enableCursorCloseOnCommit` | `null` | Sets `SET CURSOR_CLOSE_ON_COMMIT`. |
| `enableImplicitTransactions` | `false` | Sets `SET IMPLICIT_TRANSACTIONS`. |
| `enableNumericRoundabort` | `false` | Sets `SET NUMERIC_ROUNDABORT`. |
| `enableQuotedIdentifier` | `true` | Sets `SET QUOTED_IDENTIFIER`. |
| `isolationLevel` | `READ_COMMITTED` | Default isolation level for transactions. |
| `connectionIsolationLevel` | `READ_COMMITTED` | Isolation level for queries outside an explicit transaction. |

Isolation level constants come from `require('tedious').ISOLATION_LEVEL`: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`, and `SNAPSHOT`.

## Language and date options

| Option | Default | Description |
| --- | --- | --- |
| `datefirst` | `7` | First day of the week, from `1` through `7`. |
| `dateFormat` | `'mdy'` | Order of month, day, and year in temporal values. |
| `language` | `'us_english'` | Session language for datetime formats and system messages. |
| `useUTC` | `true` | Uses Coordinated Universal Time (UTC) rather than local time when encoding and decoding date and time values. |

## Result and column options

| Option | Default | Description |
| --- | --- | --- |
| `rowCollectionOnRequestCompletion` | `false` | Exposes rows in the `Request` completion callback. Enabling it can use large amounts of memory. |
| `rowCollectionOnDone` | `false` | Exposes rows in `done`, `doneInProc`, and `doneProc` events. Enabling it can use large amounts of memory. |
| `camelCaseColumns` | `false` | Lowercases the first letter of returned column names. Ignored when `columnNameReplacer` is set. |
| `columnNameReplacer` | None | Function `(colName, index, metadata)` that returns the column name Tedious exposes. |
| `useColumnNames` | `false` | Returns rows as key-value collections instead of arrays. |
| `lowerCaseGuids` | `false` | Parses **uniqueidentifier** values with lowercase characters. |
| `textsize` | `2147483647` | Size of **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **text**, **ntext**, and **image** values returned by `SELECT`. |
| `vectorTypeSupport` | `'off'` | Sets how Tedious sends and returns **vector** values. `'v1'` uses `Float32Array`, and `'v2'` adds `Float16Array`. With `'off'`, **vector** columns return as JSON strings and `TYPES.Vector` parameters fail. For more information, see [vector](data-type-mappings.md#vector). |

By default, handle rows through the `row` event instead of collecting the whole result. With `useColumnNames: false`, each row is an array of columns with `metadata` and `value`. With `useColumnNames: true`, columns are keyed by their returned names. Give duplicate column names distinct aliases when using name-based access.

Enable row collection only for bounded results that fit your memory budget. A low request timeout doesn't bound result size or the time spent processing rows after the first response. Select explicit columns and filter on the server. When you page through large results, use a stable order.

## Diagnostics and identity options

| Option | Default | Description |
| --- | --- | --- |
| `appName` | `'Tedious'` | Application name shown in database engine profiling, logging, and tracing. |
| `workstationId` | `os.hostname()` | Workstation ID sent to the database engine and visible through `HOST_NAME()`. |
| `debug.packet` | `false` | Emits `debug` events for packet details. |
| `debug.data` | `false` | Emits `debug` events for packet data. |
| `debug.payload` | `false` | Emits `debug` events for packet payloads. |
| `debug.token` | `false` | Emits `debug` events for token stream tokens. |
| `connector` | `undefined` | Function that returns a `Promise` for a custom `net.Socket`. Use only when you provide the socket implementation. |
| `fallbackToDefaultDb` | `false` | Falls back to the login's default database if `database` isn't accessible. |

`connector` is a user-provided function for custom socket creation. Tedious query application programming interfaces (APIs) remain callback-based and event-based.

## Example

This example uses `DefaultAzureCredential` for local development. Review its [credential-chain caveats](authentication.md#use-defaultazurecredential), and [select a specific credential for production](authentication.md#pass-a-credential-object).

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    port: 1433,
    encrypt: true,
    trustServerCertificate: false,
    connectTimeout: 30000,
    requestTimeout: 30000,
    appName: 'OrderApi'
  }
};
```

## Related content

- [Connection configuration](connection-configuration.md)
- [Encryption and certificates](encryption-certificates.md)
- [Error handling and retry patterns](error-handling.md)
- [Troubleshooting](troubleshooting.md)
