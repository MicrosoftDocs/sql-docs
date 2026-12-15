---
title: "Install the Tedious Driver for Node.js"
description: Install the Tedious driver, check Node.js version requirements, and verify that your Node.js environment can reach Microsoft SQL.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/10/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Install the Tedious driver for Node.js

You can find the Tedious driver for Node.js on npm as the `tedious` package. It's written in pure JavaScript, so installing it doesn't compile native code or require an ODBC driver.

## Prerequisites

- Node.js 22 and later versions. Download it from [nodejs.org](https://nodejs.org/).
- A SQL Server instance, Azure SQL Database, Azure SQL Managed Instance, SQL database in Microsoft Fabric, Warehouse in Microsoft Fabric, or SQL analytics endpoint in Microsoft Fabric that you can reach over the network. Warehouse and the SQL analytics endpoint need extra settings. For more information, see [Connect to Warehouse and the SQL analytics endpoint](connection-configuration.md#connect-to-warehouse-and-the-sql-analytics-endpoint).
- A text editor or integrated development environment (IDE).

Confirm your Node.js version before you install:

```bash
node --version
npm --version
```

## Node.js version requirements

The current release requires Node.js 22.0.0 and later versions. Every earlier major version sets a minimum Node.js version that's past end of life. For the Node.js requirement of each earlier major version, see [Breaking changes in major versions](whats-new.md#breaking-changes-in-major-versions).

To confirm the requirement for the exact version you install, read the `engines` field in the package manifest:

```bash
npm view tedious@20.4.3 engines
```

## Create a project and install Tedious

Create a project directory, initialize it, and add the `tedious` package as a dependency. Don't run `npm install` with `sudo`, because project dependencies belong to the project directory, not to the system.

The multi-file examples in these articles require a CommonJS project. These commands create a separate sample project and explicitly set its module type. If your application uses `"type": "module"`, keep its configuration and run the multi-file examples in this separate project.

```bash
mkdir sqltest
cd sqltest
npm init -y
npm pkg set type=commonjs
npm install tedious@20.4.3
```

Keep `package.json` and `package-lock.json` in source control. On another machine or in continuous integration, run `npm ci` from the project directory to install the locked dependency tree. Run the checks and scripts in this article from that directory so Node.js can find the local package.

Check which version you installed:

```bash
npm list tedious
```

To update an existing project to the same version:

```bash
npm install tedious@20.4.3
```

## TypeScript

Tedious ships its own type declarations. If your project already depends on `@types/tedious`, remove it to avoid conflicting declarations:

```bash
npm uninstall @types/tedious
```

## Verify the installation

This example uses Microsoft Entra ID authentication through `DefaultAzureCredential`. For local development, install the [Azure CLI](/cli/azure/install-azure-cli) and sign in with an identity authorized to access your database:

```azurecli
az login
```

You must configure Microsoft Entra authentication for the server or service. Your signed-in identity needs permission to connect to the target database, either directly or through an authorized Microsoft Entra group. Have the database administrator grant access before you run the sample. Signing in to Azure alone doesn't grant database access.

> [!IMPORTANT]
> This local verification sample uses credential discovery. `DefaultAzureCredential` can select another available identity before your Azure CLI sign-in, and probing unavailable credentials can delay the connection. It doesn't guarantee passwordless authentication or managed identity in Azure. Review the [credential-chain caveats](authentication.md#use-defaultazurecredential), and [select a specific credential for production](authentication.md#pass-a-credential-object).

Save the following script as `verify.js`. Replace `<server>` with the complete host name from your database's connection details and `<database>` with the database name:

- For Azure SQL Database, the host name typically ends in `.database.windows.net`, such as `contoso.database.windows.net`.
- For SQL database in Microsoft Fabric, copy the full host name from its SQL connection string. Fabric host names differ from Azure SQL Database host names. Don't append `.database.windows.net` to a Fabric host name.

For servers without Microsoft Entra authentication configured, use [SQL authentication](authentication.md#sql-authentication) instead.

The script uses CommonJS `require()`. If your existing `package.json` sets `"type": "module"`, save it as `verify.cjs` and run `node verify.cjs` instead.

```javascript
const { Connection, Request } = require('tedious');

const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-default'
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};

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

  const request = new Request('SELECT @@VERSION AS version', (err) => {
    connection.close();
    if (err) {
      console.error('Query failed:', err.message);
      process.exitCode = 1;
    }
  });

  request.on('row', (columns) => {
    console.log(columns[0].value);
  });

  connection.execSql(request);
});
```

Run the script with `node verify.js`. A successful run prints the database engine version banner. For more information about connection failures, see [Troubleshooting](troubleshooting.md).

## Diagnose the verification step

Installing the package doesn't test whether you can reach or authenticate to the database. Check Domain Name System (DNS) resolution and Transmission Control Protocol (TCP) access from the application host. Diagnose the failing stage before changing connection settings:

| Symptom | Check |
| --- | --- |
| `Cannot find module 'tedious'` | Run `npm list tedious` in the project directory. Confirm that you installed the package there rather than globally. |
| `require is not defined` | Use the `.cjs` filename for the CommonJS example in a module-based project. |
| `ENOTFOUND` in the connection error | Check the complete host name. Supply only the host name, without a URL scheme, port suffix, or appended DNS suffix. |
| Connection timeout | Verify name resolution and outbound TCP access from the machine running Node.js. Check server firewall or private-network rules. Increasing a timeout doesn't grant network access. |
| Credential acquisition or login failure | Check the selected identity and tenant, Microsoft Entra configuration, and target database access. Follow [authentication diagnostics](authentication.md#verify-the-identity-and-database-access). |
| Certificate validation failure | Fix the certificate chain or host name. Follow [certificate diagnostics](encryption-certificates.md#diagnose-certificate-failures) rather than disabling validation. |

The script sets a nonzero process exit code on failure. It closes the connection after the query, so a successful run exits without leaving a database session open.

<a id="windows"></a>
<a id="ubuntu-linux"></a>
<a id="macos"></a>

## Platform notes

Tedious runs anywhere Node.js runs. It doesn't need the Microsoft ODBC Driver for SQL Server, `unixODBC`, or a build toolchain.

On Linux, install a supported Node.js release from [NodeSource](https://github.com/nodesource/distributions) or [nodejs.org](https://nodejs.org/).

## Related content

- [Quickstart: Connect and query](quickstart.md)
- [Connection configuration](connection-configuration.md)
- [What's new](whats-new.md)
- [Support and lifecycle](support-lifecycle.md)
