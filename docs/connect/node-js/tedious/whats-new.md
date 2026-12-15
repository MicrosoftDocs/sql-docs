---
title: "What's New in Tedious"
titleSuffix: Microsoft SQL
description: Changes in each Tedious 20.x release, the breaking changes in Tedious major versions 15 through 20, and the actions to take when you upgrade.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/08/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: whats-new
ai-usage: ai-assisted
---

# What's new in Tedious

This article summarizes the changes in Tedious 20.x and the breaking changes in each major version since 15.0.0. For every change in a release, see the [Tedious releases](https://github.com/tediousjs/tedious/releases) page. For the SQL services and Node.js versions that current releases support, see [Support and lifecycle for Tedious](support-lifecycle.md).

The current release on npm is Tedious 20.4.3, published November 23, 2026.

## Tedious 20.x

Tedious 20.0.0 was released on June 21, 2026. It requires Node.js 22 and later versions, and it drops Node.js 18, 20, and 21. It has no API changes.

### New features

| Version | Change |
| --- | --- |
| 20.4.0 | `execSql`, `execSqlBatch`, `execute`, `callProcedure`, `prepare`, and `execBulkLoad` accept an experimental `signal` option. For more information, see [Cancel a request with an AbortSignal](#cancel-a-request-with-an-abortsignal). |
| 20.3.0 | A **(max)** parameter value and the `rows` of a table-valued parameter can come from an async iterable, such as an async generator. For more information, see [Stream a parameter value](streaming-results.md#stream-a-parameter-value) and [Stream rows from an async source](table-valued-parameters.md#stream-rows-from-an-async-source). |
| 20.2.0 | Tedious parses the `TABNAME` and `COLINFO` tokens that the server sends with browse-mode results. |
| 20.1.0 | TDS 7.1 (`tdsVersion: '7_1'`) is deprecated, and a later version might remove it. TDS 7.1 is the protocol version for SQL Server 2000. The default is `7_4`. |

### Security fixes

| Version | Change |
| --- | --- |
| 20.4.1 | Tedious validates the packet size that the server sends. |
| 20.3.8 | The `debug.payload` output for the Login7 packet prints the password as `********`. Earlier versions print the password in plain text. For more information, see [Logging and diagnostics](logging-diagnostics.md). |
| 20.3.7 | Tedious rejects a server response that would downgrade the connection to unencrypted when encryption is required. |
| 20.0.7 | Connections with `encrypt: 'strict'` cap the TLS fragment size they send. |

If you turn on `debug.payload` with a version earlier than 20.3.8, treat those logs as containing credentials.

### Bug fixes

| Version | Change |
| --- | --- |
| 20.4.3 | Updates the `@azure/identity` dependency to 4.14.1. |
| 20.4.2 | Escapes `]` in bulk load column names. |
| 20.3.10 | Bulk load errors include the column and row that caused them. |
| 20.3.9 | A **binary** parameter with a length of `0` or `NaN` takes its length from the value. |
| 20.3.5 | Fixes `NVarChar` and `VarBinary` parameters that have no `length`. |
| 20.3.4 | Keeps multibyte Unicode characters intact when a text value arrives in more than one chunk. |
| 20.3.3 | Turns off Nagle's algorithm on the connection socket. |
| 20.3.2 | A request can run again after it was canceled. |
| 20.3.1 | Prepared statements accept output parameters. |
| 20.3.0 | Errors that occur while serializing bulk load rows are reported as `InputError`. |
| 20.2.2 | Token parse failures are reported as request errors. |
| 20.0.6 | Large **decimal** and **numeric** values serialize without overflow. |
| 20.0.5 | Tedious doesn't send an IP address as the TLS server name. Earlier versions can't connect by IP address on Node.js 26. For more information, see [An IP address fails on Node.js 26](troubleshooting.md#an-ip-address-fails-on-nodejs-26). |
| 20.0.4 | A canceled request completes even when the server doesn't respond to the cancel. |
| 20.0.1 to 20.0.3 | Fixes for a hang when the login response is interrupted, for closing a connection during login, and for stale errors. |

Versions 20.0.5, 20.2.1, 20.2.3, and 20.3.3 also include performance improvements to parsing and to bulk load serialization.

Tedious 20.4.4, published December 1, 2026, fixes request cancellation and timeouts. It's published under the npm `next` tag, not `latest`, so `npm install tedious` still installs 20.4.3. To try it, run `npm install tedious@20.4.4`.

### Cancel a request with an AbortSignal

Pass `{ signal }` as the last argument to a method that runs a request. When the signal aborts, Tedious cancels the request and calls its callback with `AbortError`, and its code is `ABORT_ERR`. The connection stays usable for the next request:

```javascript
const controller = new AbortController();

const request = new Request("WAITFOR DELAY '00:00:10'; SELECT 1 AS done;", (err) => {
  if (err) {
    console.log(err.name, err.code, err.message);
  }

  const check = new Request('SELECT 2 AS next;', (nextErr) => {
    console.log(nextErr ? `Next request failed: ${nextErr.message}` : 'Next request succeeded');
    connection.close();
  });
  connection.execSql(check);
});

setTimeout(() => controller.abort(), 1000);
connection.execSql(request, { signal: controller.signal });
```

```output
AbortError ABORT_ERR The operation was aborted
Next request succeeded
```

Tedious marks the `signal` option as experimental, so its behavior can change in a minor release. Pin the version in `package.json` and test cancellation when you upgrade. The `query` helper in the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) accepts `signal` too.

## Breaking changes in major versions

| Version | Released | Breaking change | What to do |
| --- | --- | --- | --- |
| 20.0.0 | June 21, 2026 | Requires Node.js 22 and later versions. | Upgrade Node.js to 22, 24, or 26 before you install Tedious 20.x. Install 20.0.5 or a later version if you connect by IP address. |
| 19.0.0 | August 22, 2024 | Requires Node.js 18.17 and later versions. Reworks the internal `AbortSignal` handling. | Upgrade Node.js, and retest code that cancels requests or closes connections during a request. |
| 18.0.0 | February 28, 2024 | Ships TypeScript declarations in the `tedious` package. They might differ from the declarations in `@types/tedious`. | Uninstall `@types/tedious` and fix any compile errors against the included declarations. For more information, see [TypeScript](install.md#typescript). |
| 17.0.0 | February 11, 2024 | Drops Node.js 16 and 19. | Upgrade Node.js to 18 or a later version. |
| 16.0.0 | April 7, 2023 | Drops Node.js 14. | Upgrade Node.js to 16 or a later version. |
| 15.0.0 | July 11, 2022 | Drops Node.js 12. Changes the `trustServerCertificate` default from `true` to `false`. For `azure-active-directory-password`, replaces `domain` with `tenantId` and requires `clientId`. | Supply a certificate the client trusts instead of turning validation off. For more information, see [Encryption and certificates](encryption-certificates.md). Move Microsoft Entra password authentication to `tenantId` and `clientId`, or to a passwordless type in [Authentication](authentication.md). |

## Upgrade Tedious

1. Read the release notes for every version between your current version and the target version, and the breaking changes table in this article.

1. Confirm that your Node.js version satisfies the target version:

   ```bash
   node --version
   npm view tedious@20 engines
   ```

1. Install the target version and confirm what npm resolved:

   ```bash
   npm install tedious@20.4.3
   npm list tedious
   ```

1. Run your tests against a real server, including connection setup, authentication, certificate validation, cancellation, and TypeScript compilation. For more information, see [Test Node.js applications that use Tedious](testing.md).

If your application uses `mssql`, upgrade Tedious through `mssql`. `mssql` 12.8.3 accepts Tedious 19.2.2 and later 19.x versions, and 20.x versions.

## Related content

- [Support and lifecycle for Tedious](support-lifecycle.md)
- [Install the Tedious driver for Node.js](install.md)
- [Security best practices for Tedious](security-best-practices.md)
- [Tedious releases](https://github.com/tediousjs/tedious/releases)
