---
title: "Troubleshoot Connections and Queries with Tedious"
titleSuffix: Microsoft SQL
description: Diagnose Tedious connection timeouts, certificate failures, login errors, configuration mistakes, request state errors, and processes that don't exit in Node.js applications.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: troubleshooting
ai-usage: ai-assisted
---

# Troubleshoot connections and queries with Tedious

This article lists the errors that Node.js applications most often encounter with Tedious, the exact message each one produces, and how to fix it. Start by collecting the facts in the first section, then find the message you see in the error table.

The snippets assume the `Connection` and `Request` exports from `tedious`, and either the `config` object or an open `connection` from [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). Server addresses in the messages are shown as `<server>`.

## Permissions

- The facts query reads `SERVERPROPERTY` and `CONNECTIONPROPERTY`, which any login can call.
- The error log reason in [Login failed for user](#login-failed-for-a-user) requires a login that can read the SQL Server error log, which is usually a database administrator.

## Collect the facts first

Before you change any setting, record the Node.js version, the Tedious version, and what the server reports about your session. Many failures in this article depend on one of these values.

```javascript
const { version: tediousVersion } = require('tedious/package.json');

const request = new Request(
  `SELECT CAST(SERVERPROPERTY('ProductVersion') AS nvarchar(128)) AS productVersion,
          CAST(SERVERPROPERTY('Edition') AS nvarchar(128)) AS edition,
          CAST(SERVERPROPERTY('EngineEdition') AS int) AS engineEdition,
          CAST(CONNECTIONPROPERTY('net_transport') AS nvarchar(40)) AS transport,
          CAST(CONNECTIONPROPERTY('auth_scheme') AS nvarchar(40)) AS authScheme,
          @@SPID AS sessionId;`,
  (err) => {
    if (err) {
      console.error(err.message);
    }
    connection.close();
  }
);

request.on('row', (columns) => {
  const row = Object.fromEntries(columns.map((column) => [column.metadata.colName, column.value]));
  console.log({ node: process.version, tedious: tediousVersion, ...row });
});

connection.execSql(request);
```

```output
{
  node: 'v26.13.0',
  tedious: '20.4.3',
  productVersion: '17.0.5045.3',
  edition: 'Enterprise Edition: Core-based Licensing (64-bit)',
  engineEdition: 3,
  transport: 'TCP',
  authScheme: 'SQL',
  sessionId: 64
}
```

Include these values, the full `err.message`, `err.code`, and `err.cause?.code` in every bug report or support request. For more information, see [Logging and diagnostics](logging-diagnostics.md).

## Find your error

| Message or symptom | Error | Section |
| --- | --- | --- |
| `Failed to connect to <server>:1433 in 15000ms` | `ConnectionError`, code `ETIMEOUT` | [The connection times out](#the-connection-times-out) |
| `Failed to connect to <server>\<instance> in 15000ms` | `ConnectionError`, code `ETIMEOUT` | [A named instance connection fails](#a-named-instance-connection-fails) |
| `Port for <instance> not found in <server>` | `ConnectionError`, code `EINSTLOOKUP` | [A named instance connection fails](#a-named-instance-connection-fails) |
| `self-signed certificate` | `ConnectionError`, code `ESOCKET` | [The certificate isn't trusted](#the-certificate-isnt-trusted) |
| `Hostname/IP does not match certificate's altnames` | `ConnectionError`, code `ESOCKET` | [The certificate name doesn't match](#the-certificate-name-doesnt-match) |
| `Setting the TLS ServerName to an IP address is not permitted` | `ConnectionError`, code `ESOCKET` | [An IP address fails on Node.js 26](#an-ip-address-fails-on-nodejs-26) |
| `Port and instanceName are mutually exclusive` | `Error`, thrown by `new Connection` | [Port and instance name conflict](#port-and-instance-name-conflict) |
| `Login failed for user ''.` | `ConnectionError`, code `ELOGIN` | [Credentials are in the wrong object](#credentials-are-in-the-wrong-object) |
| `Login failed for user '<user_id>'.` | `ConnectionError`, code `ELOGIN` | [Login failed for a user](#login-failed-for-a-user) |
| The connection uses the wrong database or port | None | [Database or port settings are ignored](#database-or-port-settings-are-ignored) |
| `Requests can only be made in the LoggedIn state, not the SentClientRequest state` | `RequestError`, code `EINVALIDSTATE` | [A second request starts too early](#a-second-request-starts-too-early) |
| `Invalid object name '#<table>'.` | `RequestError`, code `EREQUEST`, number `208` | [A temporary table disappears](#a-temporary-table-disappears) |
| `Timeout: Request failed to complete in 15000ms` | `RequestError`, code `ETIMEOUT` | [A request times out](#a-request-times-out) |
| The Node.js process doesn't exit | None | [The process doesn't exit](#the-process-doesnt-exit) |

For wrong passwords, refused connections, and host names that don't resolve, see the connection error table in [Handle connection errors](error-handling.md#handle-connection-errors). For SQL Server error numbers raised by queries, see [Error codes](error-handling.md#error-codes).

## The connection times out

```output
ConnectionError ETIMEOUT Failed to connect to <server>:1433 in 15000ms
```

Tedious didn't finish opening the connection within `connectTimeout`, which defaults to 15,000 milliseconds. Usually no network path reaches the server port, so the client waits for a reply that never comes.

1. Confirm the server name and port. The default port is 1433.
1. Test the TCP path from the same host the application runs on. On Windows, run `Test-NetConnection <server> -Port 1433`. On Linux and macOS, run `nc -vz <server> 1433`.
1. On SQL Server, confirm that TCP/IP is enabled for the instance and that the Windows firewall allows the port. For more information, see [Configure the Windows Firewall to allow SQL Server access](../../../sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access.md).
1. On Azure SQL Database, confirm that a firewall rule or private endpoint allows the client. For more information, see [Azure SQL Database](azure-sql.md).

Raise `connectTimeout` only after the TCP test succeeds. A longer timeout doesn't help when nothing answers. For a serverless database that's resuming, or a slow network, set `connectTimeout` to 30,000 milliseconds or more. For more information, see [Configure timeouts](error-handling.md#configure-timeouts).

## A named instance connection fails

```output
ConnectionError ETIMEOUT Failed to connect to <server>\<instance> in 15000ms
```

When you set `options.instanceName`, Tedious asks the SQL Server Browser service on User Datagram Protocol (UDP) port 1434 for the instance's port before it connects. This message means the Browser service didn't answer.

1. Start the SQL Server Browser service on the server, and allow UDP port 1434 through the firewall.
1. If you can't open UDP port 1434, remove `instanceName` and set `options.port` to the instance's static TCP port instead.

When the Browser service answers but doesn't know the instance name, the error is different:

```output
ConnectionError EINSTLOOKUP Port for <instance> not found in <server>
```

Confirm the instance name. It's the part after the backslash in `<server>\<instance>`.

## The certificate isn't trusted

```output
ConnectionError ESOCKET Failed to connect to <server>:1433 - self-signed certificate; if the root CA is installed locally, try running Node.js with --use-system-ca
cause.code DEPTH_ZERO_SELF_SIGNED_CERT
```

On Node.js 22, the message ends at `self-signed certificate`. Node.js 24 and later versions add the `--use-system-ca` hint.

Tedious encrypts the connection and validates the server certificate by default. Node.js doesn't trust the certificate the server sent. Node.js uses its own bundled certificate authorities, not the operating system store, unless you run it with `--use-system-ca`.

Supply the certificate authority that issued the server certificate in `options.cryptoCredentialsDetails.ca`. For more information, see [Supply a certificate authority bundle](encryption-certificates.md#supply-a-certificate-authority-bundle).

Setting `trustServerCertificate` to `true` makes the error go away, because it turns off certificate validation. Use it only to confirm the diagnosis, and don't ship it. For more information, see [Validate the server certificate](encryption-certificates.md#validate-the-server-certificate).

## The certificate name doesn't match

```output
ConnectionError ESOCKET Failed to connect to <server>:1433 - Hostname/IP does not match certificate's altnames: Host: wrong.example. is not in the cert's altnames: DNS:<certificate-host-name>, IP Address:<server-ip-address>
cause.code ERR_TLS_CERT_ALTNAME_INVALID
```

Node.js trusts the certificate, but the name it checked isn't in the certificate's subject alternative names. Node.js checks `options.serverName` when you set it, and `server` otherwise. The message lists the names the certificate does contain.

Connect with one of the listed names, or set `options.serverName` to one of them. If none of the names is right, replace the server certificate. For more information, see [Connect by IP address](encryption-certificates.md#connect-by-ip-address) and [Diagnose certificate failures](encryption-certificates.md#diagnose-certificate-failures).

## An IP address fails on Node.js 26

```output
ConnectionError ESOCKET Failed to connect to <server-ip-address>:1433 - The property 'options.servername' Setting the TLS ServerName to an IP address is not permitted.. Received '<server-ip-address>'
cause.code ERR_INVALID_ARG_VALUE
```

Tedious 20.0.4 and earlier versions send the `server` value as the TLS server name indication (SNI), even when it's an IP address. RFC 6066 doesn't allow an IP address there. Node.js 24 and earlier versions print deprecation warning `DEP0123` and connect anyway. Node.js 26 rejects the connection before it examines the certificate, so `trustServerCertificate` doesn't change the result.

Tedious 20.0.5 and later versions omit SNI when `server` is an IP address. Upgrade Tedious:

```bash
npm install tedious@20.4.3
npm list tedious
```

If you can't upgrade, set `options.serverName` to a host name on the server certificate. Tedious then sends that name as SNI and validates the certificate against it.

## Port and instance name conflict

```output
Error Port and instanceName are mutually exclusive, but 1433 and <instance> provided
```

`new Connection` throws this error synchronously, before any network activity, when `options` contains both `port` and `instanceName`. It's a plain `Error` with no `code`, so the check `err instanceof ConnectionError` doesn't catch it.

Set one of the two. Use `instanceName` when SQL Server Browser is reachable, or `port` when you know the instance's TCP port.

## Credentials are in the wrong object

```output
ConnectionError ELOGIN Login failed for user ''.
```

The server received an empty user name. Tedious reads credentials only from `config.authentication.options`. User names and passwords placed in `config.options` are ignored, and Tedious logs in with no credentials.

Move `userName` and `password` into `authentication.options`, and keep `database`, `port`, `encrypt`, and the other connection settings in `options`:

```javascript
const config = {
  server: '<server>',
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
```

For more information, see [Configuration object shape](connection-configuration.md#configuration-object-shape).

## Login failed for a user

```output
ConnectionError ELOGIN Login failed for user '<user_id>'.
```

The server rejected the login. The client gets the same message for a wrong password and for a database the login can't open, so the message alone doesn't tell you which. Two other sources do:

- The `errorMessage` event. A missing or inaccessible database sends error `4060` before `18456`. For the full table, see [Handle connection errors](error-handling.md#handle-connection-errors).
- The SQL Server error log, which records the reason. A database administrator can find entries such as `Reason: Password did not match that for the login provided.` or `Reason: Failed to open the explicitly specified database '<database>'.`

If the database is the problem, correct `options.database`, or grant the login access to it. To connect to the login's default database instead when `options.database` can't be opened, set `options.fallbackToDefaultDb` to `true`. Use that option only when your code checks `DB_NAME()` afterward, because queries then run in a different database.

On Azure SQL Database with Microsoft Entra authentication, also confirm that a database user exists for the identity. For more information, see [Grant database access to the identity](authentication.md#grant-database-access-to-the-identity).

## Database or port settings are ignored

The connection succeeds, but `SELECT DB_NAME()` returns `master`, or Tedious connects on port 1433 when you configured another port. This symptom means you placed `database` or `port` in `config.authentication.options`. Tedious reads only credentials from that object and ignores everything else without an error.

Move `database` and `port` to `config.options`, as in the configuration in [Credentials are in the wrong object](#credentials-are-in-the-wrong-object).

## A second request starts too early

```output
RequestError EINVALIDSTATE Requests can only be made in the LoggedIn state, not the SentClientRequest state
```

Your code called `execSql`, `execSqlBatch`, `callProcedure`, or another request method while an earlier request on the same connection was still running. A Tedious connection runs one request at a time, and it doesn't queue requests for you. The second request fails, and the first one continues.

- Start the next request from the previous request's completion callback, or await a promise wrapper around each request. For more information, see [Run one request at a time](queries-statements.md#run-one-request-at-a-time).
- For concurrent work, use a separate connection for each operation from a pool. For more information, see [Connection pooling](connection-pooling.md).

Transaction calls such as `beginTransaction` and `commitTransaction` are requests too, so starting a query before one of them completes produces the same error.

## A temporary table disappears

```output
RequestError EREQUEST 208 Invalid object name '#Work'.
```

You created a local temporary table with `execSql` and used it in a later request. `execSql` runs your text through `sp_executesql`, and the temporary table is dropped when that call returns.

Create the table with `execSqlBatch`, which runs in the session scope, and then use it from `execSql`. For more information, see [Choose a method](queries-statements.md#choose-a-method).

## A request times out

```output
RequestError ETIMEOUT Timeout: Request failed to complete in 15000ms
```

The server didn't send its first response message within `requestTimeout`, which defaults to 15,000 milliseconds. Tedious canceled the request on the server. The connection stays open and can run the next request.

The timer stops when the first response message arrives, so `requestTimeout` doesn't limit how long the rest of the results take. For an end-to-end deadline, see [Network and database options](connection-options.md#network-and-database-options).

- Find out why the statement is slow before you raise the timeout. Blocking and missing indexes are the usual causes. For more information, see [Performance tuning](performance-tuning.md).
- To override the timeout for one long statement, call `request.setTimeout(milliseconds)`. For more information, see [Cancel a request or set a timeout](queries-statements.md#cancel-a-request-or-set-a-timeout).
- If the server doesn't confirm the cancellation within `cancelTimeout`, which defaults to 5,000 milliseconds, Tedious closes the connection with `ConnectionError` code `ETIMEOUT` and the message `Failed to cancel request in 5000ms`.

## The process doesn't exit

The script finishes its work, but Node.js keeps running. An open Tedious connection holds a socket, and the socket keeps the Node.js event loop alive.

Call `connection.close()` when you're done, including on error paths. The connection emits `end` when it closes, and `connection.closed` is then `true`:

```javascript
connection.on('end', () => console.log('closed:', connection.closed));

const request = new Request('SELECT 1;', (err) => {
  if (err) {
    console.error(err.message);
  }
  connection.close();
});

connection.execSql(request);
```

```output
closed: true
```

When you use a pool, close the pool on shutdown so it closes every connection. For more information, see [Shut down the pool](connection-pooling.md#shut-down-the-pool).

## Related content

- [Error handling and retry patterns](error-handling.md)
- [Logging and diagnostics](logging-diagnostics.md)
- [Encryption and certificates](encryption-certificates.md)
- [Connection configuration](connection-configuration.md)
- [Connection options](connection-options.md)
- [Connection pooling](connection-pooling.md)
- [Limitations](limitations.md)
