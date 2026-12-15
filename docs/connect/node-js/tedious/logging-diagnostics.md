---
title: "Logging and Diagnostics with Tedious"
titleSuffix: Microsoft SQL
description: Trace Tedious connection states and protocol traffic with debug events, keep credentials out of logs, record the TLS session, and identify Node.js sessions on SQL Server.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Logging and diagnostics with Tedious

Tedious doesn't write log files. It reports what it does through connection events, and your application decides what to keep. This article shows how to:

- Trace connection state changes with the `debug` event.
- Choose debug flags for protocol tracing, and keep passwords and data out of the output.
- Record the negotiated TLS protocol and cipher.
- Identify your application's sessions on the server.
- Route Tedious events to a structured logger.
- Collect what a bug report needs.

The snippets assume the `Connection` and `Request` exports from `tedious` and the `config` object from [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). Server and client names in the output are shown as `<server>` and `<client-host-name>`.

## Permissions

- Every JavaScript snippet runs with any login that can connect to the database.
- The strict encryption check reads [sys.dm_exec_connections](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-connections-transact-sql.md), even for the current session. SQL Server 2019 (15.x) and earlier versions require `VIEW SERVER STATE`, and SQL Server 2022 (16.x) and later versions require `VIEW SERVER PERFORMANCE STATE`. Azure SQL Database requires `VIEW DATABASE STATE`, or on Basic, S0, and S1 service objectives and in elastic pools, the server admin or membership in `##MS_ServerStateReader##`.
- The session query reads [sys.dm_exec_sessions](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-sessions-transact-sql.md). Any login sees its own session. To see other sessions, SQL Server 2019 (15.x) and earlier versions require `VIEW SERVER STATE`, and SQL Server 2022 (16.x) and later versions require `VIEW SERVER PERFORMANCE STATE`. Azure SQL Database requires `VIEW DATABASE STATE`.

## Trace connection state changes

The connection emits the `debug` event for each internal state change, socket event, and TLS negotiation, even when you don't set debug flags. Register the listener before you call `connect`, so you see the authentication process:

```javascript
const connection = new Connection(config);
connection.on('debug', (message) => console.log(message));
connection.on('error', (err) => console.error(err.code, err.message));

connection.connect((err) => {
  if (err) {
    console.error(err.message);
    return;
  }
  const request = new Request('SELECT 1;', () => connection.close());
  connection.execSql(request);
});
```

```output
State change: Initialized -> Connecting
connected to <server>:1433
State change: Connecting -> SentPrelogin
State change: SentPrelogin -> SentTLSSSLNegotiation
TLS negotiated (ECDHE-RSA-AES256-GCM-SHA384, TLSv1.2)
State change: SentTLSSSLNegotiation -> SentLogin7WithStandardLogin
Packet size changed from 4096 to 4096
State change: SentLogin7WithStandardLogin -> LoggedInSendingInitialSql
State change: LoggedInSendingInitialSql -> LoggedIn
State change: LoggedIn -> SentClientRequest
State change: SentClientRequest -> LoggedIn
State change: LoggedIn -> Final
connection to <server>:1433 closed
State is already Final
```

Read the last state before a failure to see where the connection stopped:

| Last state | What it means |
| --- | --- |
| `Connecting` | No TCP connection. Check the address, port, and firewall. With `encrypt: 'strict'`, a failed TLS handshake also stops here, because TLS starts before the prelogin. |
| `SentPrelogin` | The TCP connection opened, but the server didn't answer the prelogin. Check that the port belongs to SQL Server. |
| `SentTLSSSLNegotiation` | The TLS handshake failed. Check the certificate. For more information, see [Diagnose certificate failures](encryption-certificates.md#diagnose-certificate-failures). |
| `SentLogin7WithStandardLogin`, `SentLogin7WithNTLMLogin`, or `SentLogin7WithFedauth` | The server rejected the authentication request. Read the `errorMessage` events. For more information, see [Handle connection errors](error-handling.md#handle-connection-errors). |
| `SentClientRequest` | A request was running. |
| `SentAttention` | Tedious sent a cancel for a timeout or `cancel()` call, and it's waiting for the server to confirm. |

These messages don't contain credentials or query text, so you can keep them in production logs at a debug level.

## Choose debug flags

Set flags in `options.debug` to add protocol detail to the `debug` event. All four flags default to `false`.

| Flag | Adds | Sensitive content |
| --- | --- | --- |
| `packet` | One line for each TDS packet sent and received, with its type, status, length, and packet ID. | None. |
| `payload` | A decoded summary of each message: prelogin options, the login record, and each request. | User name, client host name, application name, database, and the full text of every `execSqlBatch` batch. |
| `token` | Each token the server returns, such as environment changes, messages, column metadata, and rows. | Row values, column names, and server messages. |
| `data` | A hexadecimal dump of every packet. | Everything on the wire, including the login packet with the password. |

> [!CAUTION]
> Don't turn on `data` or `token` with real credentials or data. The `data` dump of the LOGIN7 packet contains the password in the scrambled form that TDS defines. That scramble is reversible, so anyone who reads the log can recover the password. In Tedious 20.3.8 and later versions, `payload` prints the password as `********`. Earlier versions print it in plain text. Every version prints batch text. Turn these flags on in a test environment only, and delete the output after you share it.

This configuration traces packets and decoded messages, which is usually enough to see where a protocol exchange stops:

```javascript
const traced = new Connection({
  ...config,
  options: {
    ...config.options,
    appName: 'inventory-api',
    debug: { packet: true, payload: true, token: false, data: false }
  }
});
traced.on('debug', (message) => console.log(message));
traced.on('error', (err) => console.error(err.code, err.message));
traced.connect((err) => {
  if (err) {
    console.error(err.message);
    return;
  }
  traced.execSqlBatch(new Request('SELECT 1;', () => traced.close()));
});
```

The output adds packet headers and decoded messages between the state changes. This excerpt shows the prelogin exchange and the login record:

```output
  PreLogin - version:20.4.3.0, encryption:0x01(ON), instopt:0x00, threadId:0x00000000, mars:0x00(OFF), traceId:<trace-id>
State change: Connecting -> SentPrelogin

Sent
  type:0x12(PRELOGIN), status:0x01(EOM), length:0x005E, spid:0x0000, packetId:0x01, window:0x00

Received
  type:0x04(TABULAR_RESULT), status:0x01(EOM), length:0x0036, spid:0x0000, packetId:0x01, window:0x00
  PreLogin - version:17.0.5045.0, encryption:0x01(ON), instopt:0x00, threadId:0x00000000, mars:0x00(OFF), traceId:00
...
TLS negotiated (ECDHE-RSA-AES256-GCM-SHA384, TLSv1.2)
  Login7 - TDS:0x74000004, PacketSize:0x00001000, ClientProgVer:0x00000000, ClientPID:<pid>, ConnectionID:0x00000000
           Flags1:0xF0, Flags2:0x00, TypeFlags:0x00, Flags3:0x18, ClientTimezone:<offset>, ClientLCID:0x00000409
           Hostname:'<client-host-name>', Username:'<user_id>', Password:'********', AppName:'inventory-api', ServerName:'<server>', LibraryName:'Tedious'
           Language:'us_english', Database:'<database>', SSPI:'undefined', AttachDbFile:'undefined', ChangePassword:'undefined'
State change: SentTLSSSLNegotiation -> SentLogin7WithStandardLogin
...
Sent
  type:0x01(SQL_BATCH), status:0x01(EOM), length:0x0030, spid:0x0000, packetId:0x01, window:0x00
  SQL Batch - SELECT 1;
```

The prelogin lines show the Tedious version, the server version, the encryption setting, and `mars:0x00(OFF)`, because Tedious doesn't support multiple active result sets. For a request sent with `execSql`, the payload line is `RPC Request - 10`, the procedure ID of `sp_executesql`, and the statement text isn't printed.

Debug output is synchronous and verbose. When `packet` and `data` are on, a connection that logs in and runs one query writes about 200 lines. Don't leave flags on under load.

## Record the TLS session

The connection emits the `secure` event after the TLS handshake and passes the listener the Node.js `tls.TLSSocket`. Log the protocol and cipher to confirm what a deployment negotiated:

```javascript
const connection = new Connection(config);
connection.on('secure', (socket) => {
  console.log('TLS', socket.getProtocol(), socket.getCipher().name);
});
connection.on('error', (err) => console.error(err.code, err.message));

connection.connect((err) => {
  if (err) {
    console.error(err.message);
    return;
  }
  connection.close();
});
```

```output
TLS TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384
```

The protocol and cipher depend on the server's TLS configuration and the Node.js version. For more information, see [Encryption and certificates](encryption-certificates.md).

With `encrypt: 'strict'`, Tedious negotiates TLS before any TDS traffic, and it can negotiate TLS 1.3 when the server supports it. In strict mode, Tedious doesn't emit the `secure` event or the `TLS negotiated` debug message. To confirm encryption on a strict connection, query `encrypt_option` from [sys.dm_exec_connections](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-connections-transact-sql.md) for the current session:

```sql
SELECT encrypt_option, protocol_version
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
```

`encrypt_option` is `TRUE` for an encrypted connection.

## Identify your application on the server

Set `options.appName` so a database administrator can find your application's sessions. The default is `Tedious`. Tedious also sends the client host name, which you can override with `options.workstationId`. For more information, see [Diagnostics and identity options](connection-options.md#diagnostics-and-identity-options).

This snippet sets `appName` and reads the identity the server recorded for the current session:

```javascript
const connection = new Connection({
  ...config,
  options: { ...config.options, appName: 'inventory-api' }
});
connection.on('error', (err) => console.error(err.code, err.message));

connection.connect((err) => {
  if (err) {
    console.error(err.message);
    return;
  }
  const request = new Request(
    `SELECT session_id, program_name, host_name, client_interface_name
     FROM sys.dm_exec_sessions
     WHERE session_id = @@SPID;`,
    (requestError) => {
      if (requestError) {
        console.error(requestError.message);
      }
      connection.close();
    }
  );
  request.on('row', (columns) => {
    console.log(Object.fromEntries(columns.map((column) => [column.metadata.colName, column.value])));
  });
  connection.execSql(request);
});
```

```output
{
  session_id: 64,
  program_name: 'inventory-api',
  host_name: '<client-host-name>',
  client_interface_name: 'Tedious'
}
```

`client_interface_name` is always `Tedious`, whatever `appName` you set. To find every session from your application, replace the `WHERE` clause with `WHERE program_name = N'inventory-api'`. That query needs the permissions in [Permissions](#permissions).

## Correlate application logs with server sessions

The server identifies a connection by its session ID. Read `@@SPID` once after each connection opens and include it in every log entry for work on that connection. A database administrator can then match your log entry to a blocking report, an Extended Events session, or the `session_id` column of [sys.dm_exec_requests](../../../relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql.md).

The session ID belongs to the connection, not the request, and the server reuses it after the connection closes. Log it with a timestamp.

## Send events to a structured logger

This function connects the useful events of one connection to a logger that accepts an object, such as the JSON logger in the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). It logs message numbers and connection events without query text, parameter values, or message text:

```javascript
const attachDiagnostics = (connection, logger, fields = {}) => {
  connection.on('infoMessage', (msg) =>
    logger.info({ ...fields, event: 'sql-info', number: msg.number, state: msg.state, class: msg.class }));
  connection.on('errorMessage', (msg) =>
    logger.warn({ ...fields, event: 'sql-error', number: msg.number, state: msg.state, class: msg.class }));
  connection.on('secure', (socket) =>
    logger.info({ ...fields, event: 'tls', protocol: socket.getProtocol(), cipher: socket.getCipher().name }));
  connection.on('retry', () => logger.warn({ ...fields, event: 'login-retry' }));
  connection.on('error', (err) => logger.error({ ...fields, event: 'connection-error', code: err.code }));
  connection.on('end', () => logger.info({ ...fields, event: 'connection-end' }));
};

const logger = {
  info: (entry) => console.log(JSON.stringify({ level: 'info', ...entry })),
  warn: (entry) => console.warn(JSON.stringify({ level: 'warn', ...entry })),
  error: (entry) => console.error(JSON.stringify({ level: 'error', ...entry }))
};

const connection = new Connection(config);
attachDiagnostics(connection, logger, { component: 'inventory-api' });
connection.connect((err) => {
  if (err) {
    logger.error({ component: 'inventory-api', event: 'connect-failed', code: err.code });
    return;
  }
  connection.execSqlBatch(new Request("RAISERROR('Low severity', 10, 1);", () => connection.close()));
});
```

```output
{"level":"info","component":"inventory-api","event":"tls","protocol":"TLSv1.2","cipher":"ECDHE-RSA-AES256-GCM-SHA384"}
{"level":"info","component":"inventory-api","event":"sql-info","number":5701,"state":2,"class":0}
{"level":"info","component":"inventory-api","event":"sql-info","number":5703,"state":1,"class":0}
{"level":"info","component":"inventory-api","event":"sql-info","number":5703,"state":1,"class":0}
{"level":"info","component":"inventory-api","event":"sql-info","number":50000,"state":1,"class":0}
{"level":"info","component":"inventory-api","event":"connection-end"}
```

The `infoMessage` and `errorMessage` handlers log the number, state, and class but not the message text. Server messages can include data values, such as the duplicate key in error 2627 or a value that `PRINT` or `RAISERROR` writes. Log the text only when you know the messages your code can produce.

A failure to open the connection reaches the `connect` callback, not the `error` event, so the callback logs its code. For the codes, see [Handle connection errors](error-handling.md#handle-connection-errors).

For the fields of `infoMessage` and `errorMessage`, see [Read server messages](error-handling.md#read-server-messages).

## Collect information for a bug report

Tedious is community-supported. File issues in the [Tedious GitHub repository](https://github.com/tediousjs/tedious/issues). Include:

1. The Node.js version from `node --version`, the operating system, and the Tedious version from `npm list tedious`.
1. The SQL Server version and edition, or the Azure SQL service. To collect them, see [Collect the facts first](troubleshooting.md#collect-the-facts-first).
1. The authentication type and the `options` you set, with credentials, tokens, and server names removed.
1. The full error: its class from `err.constructor.name`, `err.code`, `err.message`, and `err.cause?.code`. `err.name` is `'Error'` for every Tedious error class.
1. The `debug` output with no flags, or with `packet` and `payload`, from a test environment. Don't attach `data` or `token` output.
1. The smallest script that reproduces the problem against a test database.

To report a security vulnerability, don't open a public issue. Use the private vulnerability reporting described in the repository's [security policy](https://github.com/tediousjs/tedious/security/policy). For more information, see [Support and lifecycle](support-lifecycle.md).

## Related content

- [Troubleshooting](troubleshooting.md)
- [Error handling and retry patterns](error-handling.md)
- [Connection options](connection-options.md)
- [Security best practices](security-best-practices.md)
- [Encryption and certificates](encryption-certificates.md)
