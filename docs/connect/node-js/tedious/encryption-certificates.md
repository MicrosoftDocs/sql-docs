---
title: "Encryption and Certificates with Tedious"
description: "Configure encryption, strict TDS 8.0, certificate validation, and TLS certificate authority settings in Tedious."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 11/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Encryption and certificates with Tedious

Tedious encrypts connections by default with `encrypt: true`. Keep certificate validation on with `trustServerCertificate: false` and provide a trusted certificate chain when the server certificate isn't already trusted.

Tedious uses Tabular Data Stream (TDS) over Transport Layer Security (TLS) for encrypted connections.

## Configure encryption

Place encryption settings under `config.options`. The Microsoft Entra examples here use the default credential chain for local development. Review its [credential-chain caveats](authentication.md#use-defaultazurecredential), and [select a specific credential for production](authentication.md#pass-a-credential-object).

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

`encrypt` defaults to `true`. If the server requires encryption and you set `encrypt: false`, Tedious reports `ConnectionError` with code `EENCRYPT` and the message ``Server requires encryption, set 'encrypt' config option to `true`.`` through the connection callback.

Use `encrypt: 'strict'` to select TDS 8.0:

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    encrypt: 'strict',
    trustServerCertificate: false
  }
};
```

Choose strict mode only when the target supports TDS 8.0. It starts TLS before the TDS prelogin exchange and requires certificate validation. It isn't a workaround for an untrusted certificate or a server that doesn't support that protocol. For more information about server support, see [TDS 8.0](../../../relational-databases/security/networking/tds-8.md).

## Validate the server certificate

`trustServerCertificate` defaults to `false`. With this setting, Node.js validates the database server certificate chain and verifies that the certificate name matches the server name.

```javascript
const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

> [!CAUTION]
> `trustServerCertificate: true` disables server certificate validation for TDS 7.x connections. With `encrypt: 'strict'`, Tedious ignores this option and retains certificate validation. Keep `trustServerCertificate: false` for production.

If validation fails, fix the certificate trust path. Install a trusted certificate on SQL Server, or supply the issuing certificate authority to Node.js through `cryptoCredentialsDetails`.

## Connect by IP address

The current driver omits the TLS server name indication (SNI) extension when `server` is an Internet Protocol (IP) address. Certificate validation still requires a trusted certificate that matches that IP address.

If the certificate identifies the server by host name instead, set `options.serverName` to that host name:

```javascript
const config = {
  server: '192.0.2.1',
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
    trustServerCertificate: false,
    serverName: '<certificate-host-name>'
  }
};
```

`serverName` changes the certificate name that Node.js checks. It doesn't change the network address used to connect.

## Supply a certificate authority bundle

Use `cryptoCredentialsDetails` to pass Node.js TLS options. The object accepts options for `tls.createSecureContext`, including `ca`.

```javascript
const fs = require('node:fs');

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
    trustServerCertificate: false,
    cryptoCredentialsDetails: {
      ca: fs.readFileSync('certs/sql-server-ca.pem')
    }
  }
};
```

Use a certificate authority bundle only when it contains the authority that issued the server certificate. Don't set `trustServerCertificate: true` to bypass a name mismatch or an untrusted certificate chain.

### Prepare the trust bundle

1. Obtain the issuing root and required intermediate certificates from your administrator through a trusted channel. Use Privacy Enhanced Mail (PEM) format, with `BEGIN CERTIFICATE` blocks. The application needs public certificates, not the server's private key.
1. Place the bundle at `certs/sql-server-ca.pem` relative to the directory from which you run Node.js, or change the sample to an explicit deployment path.
1. Confirm that the certificate's subject alternative name contains the host name used for validation. Supplying a trusted authority doesn't fix a name mismatch.
1. Run the [installation verification query](install.md#verify-the-installation) with your authentication and these TLS options. Expect the version banner with validation still enabled.

Node.js treats an explicit `ca` value as a replacement for its default trusted authorities, not an addition. Include every authority this connection needs. A private bundle copied to a public Azure SQL connection can cause a new trust failure. For more information about the trust store and `ca`, see [Node.js TLS secure context options](https://nodejs.org/api/tls.html#tlscreatesecurecontextoptions).

Keep the ordinary service host name when connecting to Azure SQL Database through a private endpoint. Configure private name resolution rather than replacing the host name with an IP address or the private-link alias. For more information, see [Azure SQL private endpoint name resolution](/azure/azure-sql/database/private-endpoint-overview).

## Diagnose certificate failures

Inspect the connection error and its underlying `cause` when available. Keep the host, port, Node.js version, and certificate error in diagnostic logs, but exclude credentials and tokens.

| Failure | Corrective action |
| --- | --- |
| Untrusted or self-signed certificate chain | Verify the server presents its certificate chain and provide the correct issuing authority to Node.js. Browser or operating-system trust alone doesn't establish which authorities your Node.js process uses. |
| Host name mismatch | Compare the connection host name or explicit `serverName` with the certificate's subject alternative names. Correct the address or replace the certificate. |
| Certificate expired or not yet valid | Check client time and certificate validity dates. Renew or replace the certificate. |
| Strict-mode negotiation fails | Verify target TDS 8.0 support and TLS configuration. Test ordinary `encrypt: true` only when that is the intended, supported connection policy. |
| Bundle file can't be read | Check its deployment path and file permissions. Node.js reports this error before it contacts the database. |

Change one setting at a time and rerun a small query before testing the application workload. Don't set `NODE_TLS_REJECT_UNAUTHORIZED=0` or disable certificate validation to make a deployment pass.

## Related content

- [Connection configuration](connection-configuration.md)
- [Connection options](connection-options.md)
- [Authentication](authentication.md)
- [Security best practices](security-best-practices.md)
- [Troubleshooting](troubleshooting.md)
