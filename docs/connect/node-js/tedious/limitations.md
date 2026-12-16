---
title: "Limitations of Tedious"
titleSuffix: Microsoft SQL
description: Features that the Tedious driver for Node.js doesn't support, with the workaround for each gap and links to the articles that cover it in detail.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: reference
ai-usage: ai-assisted
---

# Limitations of Tedious

This article lists features that Tedious doesn't support and what to do instead. Each item links to the article that covers the behavior in detail. Feature-specific limits, such as those for bulk load or streaming, are in the **Limitations** section of each feature article.

The behavior described here applies to Tedious 20.6.0. For the changes in each release, see [What's new in Tedious](whats-new.md).

## Connections and sessions

### No connection string

Tedious takes a configuration object and has no connection string parser. Place the server name in `config.server`, credentials in `config.authentication.options`, and the other connection settings in `config.options`. For more information, see [Connection configuration](connection-configuration.md). To translate an ODBC or ADO.NET connection string, use the keyword table in [Migrate to Tedious](migrate-to-tedious.md#map-connection-string-keywords).

### No connection pool

Tedious doesn't include a connection pool. Use the Tarn adapter in the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql), or use [node-mssql](https://github.com/tediousjs/node-mssql), a third-party package that pools Tedious connections. Don't use `tedious-connection-pool`. For more information, see [Connection pooling](connection-pooling.md).

### One request at a time on each connection

Each `Connection` object runs one request at a time and doesn't queue requests. A request that starts while another is running fails with `RequestError`, and its code is `EINVALIDSTATE`:

```output
Requests can only be made in the LoggedIn state, not the SentClientRequest state
```

Wait for the completion callback before you start the next request on the same connection, and acquire a separate connection for each concurrent operation. For more information, see [Run one request at a time](queries-statements.md#run-one-request-at-a-time) and [A second request starts too early](troubleshooting.md#a-second-request-starts-too-early).

### No multiple active result sets

Tedious doesn't support multiple active result sets (MARS). The prelogin message it sends always turns MARS off. Read each result set to the end, or cancel the request, before you start the next request on the connection.

### No server-side cursors

Tedious doesn't expose server-side cursors. To process a large result without buffering it, stream rows with `pause()` and `resume()`. For more information, see [Stream large result sets](streaming-results.md).

### Temporary tables created through execSql

`execSql` sends your text through `sp_executesql`, so a local temporary table created in one `execSql` request is dropped when that request ends. A later request fails with error 208, `Invalid object name '#Work'`. Create and use the table in one request, or create it with `execSqlBatch`, which runs at session scope. For more information, see [A temporary table disappears](troubleshooting.md#a-temporary-table-disappears).

### Port and instanceName can't both be set

`options.port` and `options.instanceName` are mutually exclusive. If you set both, the `Connection` constructor throws `Error`:

```output
Port and instanceName are mutually exclusive, but 1433 and SQLEXPRESS provided
```

Set `port` when you know the TCP port. Set `instanceName` only when the SQL Server Browser service is running and the client can reach it on UDP port 1434. For more information, see [Port and instance name conflict](troubleshooting.md#port-and-instance-name-conflict).

## Authentication and security

### No Windows integrated authentication or Kerberos

Tedious can't use the identity of the signed-in Windows user, and it doesn't implement Kerberos. Use one of these authentication types instead:

- Microsoft Entra ID, including managed identity and service principals. For more information, see [Authentication](authentication.md).
- `ntlm` with an explicit user name, password, and domain. For more information, see [Windows NTLM authentication](authentication.md#windows-ntlm-authentication).
- A SQL Server login with the `default` type.

NTLM in Tedious uses a JavaScript MD4 implementation, so it works on Node.js 22 and later versions without the `--openssl-legacy-provider` flag.

### No Always Encrypted

Tedious ignores Always Encrypted settings, such as `columnEncryptionSetting`. It doesn't encrypt parameters for, or decrypt results from, Always Encrypted columns. If your application needs Always Encrypted, use a driver that supports it, such as the [Microsoft ODBC Driver for SQL Server](../../odbc/microsoft-odbc-driver-for-sql-server.md). For more information, see [Connection options](connection-options.md).

## Programming model

### Callbacks and events instead of promises

Tedious methods take callbacks and emit events. They don't return promises. Wrap them once and write the rest of your application against the wrapper. The `query` and `transaction` helpers in the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) do this, and they add pooling, retry, and cancellation.

### Cancellation through AbortSignal is experimental

Tedious accepts the `signal` option on `execSql`, `execSqlBatch`, `execute`, `callProcedure`, `execBulkLoad`, and `prepare`. Tedious marks this option as experimental, so it might change in a minor release. Pin the Tedious version and test cancellation when you upgrade. To cancel through the stable API, call `request.cancel()`. For more information, see [Cancel a request or set a timeout](queries-statements.md#cancel-a-request-or-set-a-timeout).

## Data types

### bigint values return as strings

Tedious returns **bigint** columns as strings, because a JavaScript `number` can't represent every 64-bit integer. Convert with `BigInt(value)` when you need arithmetic. For more information, see [bigint](data-type-mappings.md#bigint).

### decimal parameters default to a scale of zero

Without options, each `TYPES.Decimal` or `TYPES.Numeric` parameter is declared as **decimal(18, 0)**, and the server rounds the fraction. Pass `precision` and `scale` in the parameter options. The maximum precision is 38. Tedious returns **decimal**, **numeric**, and **money** values as JavaScript `number` values, which hold about 15 to 17 significant digits. For more information, see [decimal, numeric, and money](data-type-mappings.md#decimal-numeric-and-money).

### Parameter types that Tedious can't send

Tedious rejects `TYPES.Xml`, `TYPES.Variant`, and `TYPES.UDT` parameters with `EPARAM`. Send the value as a supported type, such as `TYPES.NVarChar` for **xml**, and let the server convert it. You can read these types from result sets. For more information, see [Types you can't send as parameters](data-type-mappings.md#types-you-cant-send-as-parameters).

<a id="no-json-or-vector-type-constants"></a>

### No json type constant

Tedious has no `TYPES.Json`. Send **json** values as `TYPES.NVarChar` strings. They read back as strings. For more information, see [json](data-type-mappings.md#json).

### Vector support is off by default

To send and read **vector** values as `Float32Array` through `TYPES.Vector`, set the `vectorTypeSupport` connection option to `'v1'` or `'v2'`. With the default of `'off'`, **vector** columns read back as JSON array text, and `TYPES.Vector` parameters fail with `EVECTORNOTSUPPORTED`. **float16** vectors need `'v2'`, Node.js 24 and later versions, and a server that acknowledges version 2. SQL Server 2025 (17.x) acknowledges version 1, and over version 1, **float16** columns read back as JSON array text. For more information, see [vector](data-type-mappings.md#vector).

### Date values hold milliseconds

**time**, **datetime2**, and **datetimeoffset** store up to 100-nanosecond precision, and a JavaScript `Date` stores milliseconds. Tedious stores the rest in the `nanosecondsDelta` property on each returned `Date`. For more information, see [Precision below one millisecond](data-type-mappings.md#precision-below-one-millisecond).

## Related content

- [Connection pooling](connection-pooling.md)
- [Connection options](connection-options.md)
- [Data type mappings](data-type-mappings.md)
- [Troubleshoot connections and queries with Tedious](troubleshooting.md)
- [Frequently asked questions about Tedious](faq.yml)
