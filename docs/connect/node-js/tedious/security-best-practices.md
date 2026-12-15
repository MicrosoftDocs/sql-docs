---
title: "Security Best Practices for Tedious"
description: "Use safer authentication, query parameters, certificate validation, secret handling, least privilege, and current Tedious versions."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 11/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: best-practice
ai-usage: ai-assisted
---

# Security best practices for Tedious

Use the following practices when you connect Node.js applications to Microsoft SQL with Tedious. Apply them before you move an application to production.

## Parameterize every query

Pass user input through parameters. Never concatenate user input into Transact-SQL (T-SQL) text.

```javascript
const { Request, TYPES } = require('tedious');

const request = new Request(
  'SELECT ProductID, Name FROM SalesLT.Product WHERE ProductNumber = @productNumber',
  (err) => {
    if (err) {
      console.error('Query failed:', err.message);
    }
  }
);

request.addParameter('productNumber', TYPES.NVarChar, userInput);
connection.execSql(request);
```

For more information about queries, see [Queries and statements](queries-statements.md). For more information about SQL injection, see [SQL injection](../../../relational-databases/security/sql-injection.md).

<a id="allowlist-identifiers-separately"></a>

### Restrict identifiers to an allow list

Parameters represent values, not table names, column names, or sort directions. Map a user-facing choice to fixed, application-owned T-SQL text instead of interpolating the supplied identifier.

Use the [CommonJS sample project](install.md#create-a-project-and-install-tedious) and the quickstart's [config.js](quickstart.md#create-the-connection-configuration). If your application uses `"type": "module"`, use a separate sample project. Save this example as `products.js` in that directory. Run `node products.js name` or `node products.js price`:

```javascript
const { Connection, Request, TYPES } = require('tedious');
const config = require('./config');

const sortColumns = new Map([
  ['name', 'Name'],
  ['price', 'ListPrice']
]);
const sortColumn = sortColumns.get(process.argv[2] ?? 'name');
if (!sortColumn) {
  throw new Error('Choose name or price for the sort order');
}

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

  const request = new Request(
    `SELECT TOP (5) ProductID, Name, ListPrice
     FROM SalesLT.Product
     WHERE ListPrice >= @minimumPrice
     ORDER BY ${sortColumn}, ProductID`,
    (err) => {
      connection.close();
      if (err) {
        console.error('Query failed:', err.message);
        process.exitCode = 1;
      }
    }
  );
  request.addParameter('minimumPrice', TYPES.Decimal, 100, { precision: 18, scale: 2 });
  request.on('row', (columns) => console.log(columns.map((column) => column.value).join(' | ')));
  connection.execSql(request);
});
```

With AdventureWorksLT, expect five products priced at least `100.00`, ordered by the selected field and then product ID. An unrecognized sort choice throws before a connection opens. Only fixed strings from the map reach the identifier position; the numeric filter remains a parameter. Don't replace the map with a regular expression that accepts arbitrary identifier text.

## Prefer Microsoft Entra ID

Use [Microsoft Entra ID authentication](authentication.md) for Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. For production, [select a specific credential](authentication.md#pass-a-credential-object), such as `token-credential` with `ManagedIdentityCredential` on an Azure host with managed identity enabled.

Use `azure-active-directory-default` for local development, with its [credential-chain caveats](authentication.md#use-defaultazurecredential). It can select an unintended available identity, can add credential-probing latency, and doesn't guarantee passwordless authentication or managed identity in Azure.

Use SQL logins only when your environment requires them. If you use a SQL login, read credentials from environment variables or a secret store.

## Validate certificates

Keep `encrypt: true` and `trustServerCertificate: false`.

```javascript
const { ManagedIdentityCredential } = require('@azure/identity');

const config = {
  server: '<server>.database.windows.net',
  authentication: {
    type: 'token-credential',
    options: {
      credential: new ManagedIdentityCredential()
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

This example uses a system-assigned managed identity. Install the [credential dependency](authentication.md#install-the-credential-dependency), enable the identity on the Azure host, and grant it database access.

Don't use `trustServerCertificate: true` in production. Install a trusted certificate on the server, or pass the certificate authority bundle through `cryptoCredentialsDetails`. For more information, see [Encryption and certificates](encryption-certificates.md).

## Keep secrets out of source control

Don't commit usernames, passwords, client secrets, or access tokens. Don't place secrets directly in the config object.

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

Environment variables separate secrets from source code, but process dumps, diagnostics, and inherited child-process environments can still expose them. Restrict access to the host and secret store. Don't log configuration objects, access tokens, passwords, or parameter values containing personal data. Packet and payload debug logging can expose query data.

Rotate a client secret or SQL password through the deployment's secret-management process. New connections must use the replacement credential. Coordinate pool replacement with the rotation rather than assuming that changing an environment variable updates an already-running process or existing configuration object.

## Grant least privilege

Grant each login, user, managed identity, or service principal only the permissions the application needs. Use separate identities for development, testing, and production.

For example, have an administrator run these statements in an AdventureWorksLT development database after creating the application's database user. Replace `<database_user>` with that user's name:

```sql
CREATE ROLE [tedious_product_reader];
GRANT SELECT ON OBJECT::SalesLT.Product TO [tedious_product_reader];
ALTER ROLE [tedious_product_reader] ADD MEMBER [<database_user>];
```

This role permits the product-read example, but grants no `INSERT`, `UPDATE`, or `DELETE` permission. Don't add `db_owner` or `db_datawriter` to run a read-only application. A user can inherit additional permissions from other roles, groups, or direct grants, so test with the actual application identity rather than an administrator.

Check effective object permissions while connected as the application:

```sql
SELECT HAS_PERMS_BY_NAME(N'SalesLT.Product', N'OBJECT', N'SELECT') AS can_select,
       HAS_PERMS_BY_NAME(N'SalesLT.Product', N'OBJECT', N'INSERT') AS can_insert,
       HAS_PERMS_BY_NAME(N'SalesLT.Product', N'OBJECT', N'DELETE') AS can_delete;
```

For an identity with only this role and ordinary database access, expect `1`, `0`, and `0`. A result of `1` for a write permission means you need to inspect other grants. If the result is NULL, check the object name and whether the identity can see the object.

For a write application, grant only the required operations on its objects. For an application that calls stored procedures, consider granting `EXECUTE` on the specific procedures instead of direct table access, and test the procedures' execution context and dynamic T-SQL permissions.

To remove this example role, have an administrator remove its member first:

```sql
ALTER ROLE [tedious_product_reader] DROP MEMBER [<database_user>];
DROP ROLE [tedious_product_reader];
```

Don't run the cleanup if the application still relies on the role.

## Keep Tedious current

Keep Tedious current so you receive security fixes, dependency updates, and protocol fixes. Review [What's new](whats-new.md) before you upgrade across major versions.

## Related content

- [Queries and statements](queries-statements.md)
- [SQL injection](../../../relational-databases/security/sql-injection.md)
- [Authentication](authentication.md)
- [Encryption and certificates](encryption-certificates.md)
- [What's new](whats-new.md)
