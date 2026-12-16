---
title: "Authentication with Tedious"
description: "Configure Microsoft Entra ID, SQL, and Windows NTLM authentication with Tedious."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Authentication with Tedious

Tedious selects the authentication flow by using `config.authentication.type`. Place only authentication fields under `config.authentication.options`. Place everything else, including `database` and `port`, in `config.options`.

Prefer Microsoft Entra ID authentication where your database supports it. Use `azure-active-directory-default` for local development and verification. For production, [pass a specific credential object](#pass-a-credential-object) through `token-credential`, such as `ManagedIdentityCredential` for an Azure host with managed identity enabled.

Replace `<server>` in the examples with the complete host name from your database's connection details. For Azure SQL Database, use the full host name, such as `contoso.database.windows.net`. For SQL database in Microsoft Fabric, copy its full host name without appending `.database.windows.net`. Replace `<database>` with the database name.

## Authentication type reference

Tedious supports nine authentication types. Tedious ignores any option that the selected type doesn't accept.

| Authentication type | Accepted options | Use when |
| --- | --- | --- |
| [Default credential chain](#defaultazurecredential-for-local-development): `azure-active-directory-default` | `clientId` (optional) | You use the `DefaultAzureCredential` chain for local development or verification. Tedious passes `clientId` as the chain's `managedIdentityClientId`. Review its identity-selection and latency caveats. |
| Credential object: `token-credential` | `credential` | You select a [system-assigned managed identity](#system-assigned-managed-identity), [user-assigned managed identity](#user-assigned-managed-identity), or [another credential object](#other-credential-objects). Tedious acquires tokens through that object on each connection. |
| [Virtual machine managed identity](#azure-virtual-machine-managed-identity): `azure-active-directory-msi-vm` | `clientId` (optional) | You run on an Azure virtual machine with a managed identity. |
| [App Service managed identity](#azure-app-service-managed-identity): `azure-active-directory-msi-app-service` | `clientId` (optional) | You run on Azure App Service with a managed identity. |
| [Service principal secret](#service-principal-with-a-client-secret): `azure-active-directory-service-principal-secret` | `clientId`, `clientSecret`, `tenantId` | You connect with an application identity and client secret. All three are required. |
| [Access token](#access-token-authentication): `azure-active-directory-access-token` | `token` | You already acquired a Microsoft Entra access token. |
| [SQL authentication](#sql-authentication): `default` | `userName`, `password` | You connect with a SQL login. |
| [Windows NTLM](#windows-ntlm-authentication): `ntlm` | `userName`, `password`, `domain` | You connect to SQL Server with Windows NT LAN Manager (NTLM) credentials. `domain` is required. |
| [Microsoft Entra password](#microsoft-entra-password-authentication): `azure-active-directory-password` | `userName`, `password`, `clientId`, `tenantId` | Legacy Microsoft Entra ID password authentication through a deprecated credential. Deprecated in Tedious 20.5.0. `clientId` is required. |

The `domain` option applies only to `ntlm`. Tedious uppercases the value you supply.

## Grant database access to the identity

Token acquisition and database authorization are separate steps. Azure subscription roles don't automatically grant permission to query a database.

For Azure SQL Database, have an administrator complete these steps before running a Microsoft Entra example:

1. Configure the logical server's [Microsoft Entra administrator](/azure/azure-sql/database/authentication-aad-configure#azure-sql-database).
1. Connect directly to the application's target database as the Microsoft Entra administrator or an authorized Microsoft Entra principal.
1. Create a contained user for the intended user, group, managed identity, or service principal. In this Transact-SQL (T-SQL) example, replace `<identity-display-name>` with the identity's name:

   ```sql
   CREATE USER [<identity-display-name>] FROM EXTERNAL PROVIDER;
   ```

1. Grant the user only the object permissions the app needs, preferably through a database role. For more information, see [Grant least privilege](security-best-practices.md#grant-least-privilege).

For a human user, use the user principal name when creating the user. For a group or application identity, use its display name. The `clientId` in JavaScript selects an application identity; it isn't a substitute for creating the database principal. If display names are duplicated or the directory lookup fails, ask an administrator to resolve it. Don't grant the application broad directory or database permissions to bypass a setup error.

These steps describe Azure SQL Database contained users. For Azure SQL Managed Instance login-based access and directory permissions, follow [Configure Microsoft Entra authentication](/azure/azure-sql/database/authentication-aad-configure). For SQL database in Fabric, follow [Microsoft Entra authentication in SQL database](/fabric/database/sql/authentication) and the service's access-management requirements.

SQL database in Fabric requires the identity to have the **Read** item permission for the database, directly or through an applicable group or workspace role. This requirement is separate from the T-SQL permissions for reading or changing tables. A database user created through T-SQL alone doesn't grant the Fabric item permission.

## Verify the identity and database access

After connecting, run this T-SQL query with the same configuration as your application:

```sql
SELECT DB_NAME() AS database_name,
       ORIGINAL_LOGIN() AS original_login,
       USER_NAME() AS database_user,
       HAS_PERMS_BY_NAME(N'SalesLT.Product', N'OBJECT', N'SELECT') AS can_read_products;
```

Confirm the database and principal against the access the administrator granted. The permission check returns `1` for permission, `0` for no permission, or NULL when the object or permission can't be evaluated. Replace `SalesLT.Product` with an object in your application. If access comes through a Microsoft Entra group, `USER_NAME()` can identify that group instead of a separately created user.

| Failure stage | Action |
| --- | --- |
| The credential can't acquire a token. | Check tenant, developer sign-in, managed identity assignment, or secret configuration for the selected credential. Database grants can't fix a token-acquisition failure. |
| A token is acquired but database authentication fails. | Verify the target database, tenant, and principal mapping. With the default chain, check whether another available identity was selected. For a suspected chain-selection problem, test with an explicit credential for the intended identity. |
| Authentication succeeds but a query is denied. | Keep the credential unchanged and inspect the object's permissions for the database user. Grant only the required operation. |

For credential-chain diagnostics, use [Azure Identity logging](/azure/developer/javascript/sdk/authentication/credential-chains#debug-a-credential). Review diagnostic output before sharing it, and never log the access token or the complete authentication object.

## Install the credential dependency

Tedious includes `@azure/identity` as a runtime dependency. Add it as a direct dependency of your application when your code imports credential classes, as in the credential-object example:

```bash
npm install tedious@20.6.0 @azure/identity
```

<a id="use-defaultazurecredential"></a>

## DefaultAzureCredential for local development

Use `azure-active-directory-default` for local development with Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Tedious creates `DefaultAzureCredential` from `@azure/identity`.

> [!IMPORTANT]
> `DefaultAzureCredential` tries an ordered credential chain and can authenticate as an available identity you didn't intend to use. Environment credentials and workload identity precede managed identity in the default chain. Changes to environment variables or developer sign-ins can change the selected identity and its database permissions. Running in Azure doesn't guarantee managed identity, and the chain isn't guaranteed to be passwordless: environment credentials can use a client secret. For production, [select a specific credential](#pass-a-credential-object) instead of relying on discovery.

Each unavailable credential that the chain tries adds latency to token acquisition, including at application startup. Use a specific credential to avoid probing unrelated credential sources. For more information about chain behavior and diagnostics, see [Azure Identity credential chains](/azure/developer/javascript/sdk/authentication/credential-chains) and [authentication best practices](/azure/developer/javascript/sdk/authentication/best-practices).

For local development, sign in with `az login` through the [Azure CLI](/cli/azure/install-azure-cli). Your identity needs permission to connect to the target database, directly or through an authorized Microsoft Entra group. Signing in to Azure alone doesn't grant database access.

```javascript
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
```

To select a user-assigned managed identity within the chain, pass its client ID. This setting doesn't force the chain to use managed identity or exclude earlier credentials:

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-default',
    options: {
      clientId: process.env.AZURE_CLIENT_ID
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

<a id="pass-a-credential-object"></a>

## Managed identity authentication

Use `token-credential` with `ManagedIdentityCredential` to select a system-assigned or user-assigned managed identity. Tedious calls that object's `getToken()` method during each connection's authentication, including reconnects. Reuse the credential instance across connections. This credential doesn't fall back to Azure CLI or other developer sign-ins and isn't a local-development substitute for them.

### System-assigned managed identity

For production on an Azure host with a system-assigned managed identity enabled, use `ManagedIdentityCredential`. Grant that identity access to the target database before connecting:

```javascript
const { ManagedIdentityCredential } = require('@azure/identity');

const config = {
  server: '<server>',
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

### User-assigned managed identity

Assign the identity to the Azure host and grant it access to the target database. Set `AZURE_CLIENT_ID` to the intended identity's client ID, and pass it to `ManagedIdentityCredential`:

```javascript
const { ManagedIdentityCredential } = require('@azure/identity');

const config = {
  server: '<server>',
  authentication: {
    type: 'token-credential',
    options: {
      credential: new ManagedIdentityCredential({ clientId: process.env.AZURE_CLIENT_ID })
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

## Other credential objects

The `token-credential` type also accepts other objects that implement the `TokenCredential` interface, including `ClientSecretCredential` or a chain you build yourself. Choose the credential that matches your deployment's authentication requirements.

For local development, you can pass `DefaultAzureCredential` explicitly. It has the same [credential-chain caveats](#use-defaultazurecredential) as `azure-active-directory-default`:

```javascript
const { DefaultAzureCredential } = require('@azure/identity');

const config = {
  server: '<server>',
  authentication: {
    type: 'token-credential',
    options: {
      credential: new DefaultAzureCredential()
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

## Use host-specific managed identity types

Tedious also exposes managed identity types for Azure virtual machines and App Service. Both types create the same `ManagedIdentityCredential` from `@azure/identity` and behave identically on any Azure host. Both accept only the optional `clientId` setting. Set it when you use a user-assigned managed identity; omit it for the system-assigned identity. For new code, prefer `token-credential` with a [system-assigned](#system-assigned-managed-identity) or [user-assigned](#user-assigned-managed-identity) managed identity, so you construct the credential yourself and can pass its other options.

### Azure virtual machine managed identity

Use `azure-active-directory-msi-vm` on an Azure virtual machine with managed identity enabled and database access granted:

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-msi-vm',
    options: {
      clientId: process.env.AZURE_CLIENT_ID
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

### Azure App Service managed identity

Use `azure-active-directory-msi-app-service` on Azure App Service with managed identity enabled and database access granted:

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-msi-app-service',
    options: {
      clientId: process.env.AZURE_CLIENT_ID
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

<a id="use-a-service-principal-secret"></a>

## Service principal with a client secret

Use `azure-active-directory-service-principal-secret` for an application identity that signs in with a client secret.

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-service-principal-secret',
    options: {
      clientId: process.env.AZURE_CLIENT_ID,
      clientSecret: process.env.AZURE_CLIENT_SECRET,
      tenantId: process.env.AZURE_TENANT_ID
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

Store the client secret in your platform's secret store. Grant the service principal only the database permissions the application needs.

## Access token authentication

Use `azure-active-directory-access-token` when another component acquires the access token. Tedious doesn't refresh tokens passed this way. Your application owns token acquisition and refresh.

For Azure SQL and SQL database in Fabric in the Azure public cloud, request the `https://database.windows.net/.default` scope when using Azure Identity. Supply the token's string value without a `Bearer` prefix. Use the service's documented audience for other clouds.

Acquire a valid token before creating each new connection, including replacement connections in a pool. An expired token can't authenticate a new connection. Don't close a healthy connection solely because the token used to establish the session expires. Prefer `token-credential` when Tedious should acquire a token through your credential object for each new connection.

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-access-token',
    options: {
      token: process.env.SQL_ACCESS_TOKEN
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

## SQL authentication

Use `default` for SQL logins. Read the username and password from environment variables or a secret store. SQL database in Microsoft Fabric doesn't support SQL authentication.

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
    encrypt: true,
    trustServerCertificate: false
  }
};
```

Grant the login only the permissions the application needs. Prefer [Microsoft Entra ID authentication](#use-defaultazurecredential) for Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric.

## Windows NTLM authentication

Use `ntlm` when your SQL Server environment requires Windows NTLM credentials. Tedious requires explicit domain credentials for NTLM and doesn't use the currently signed-in Windows identity.

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'ntlm',
    options: {
      userName: process.env.SQL_USER,
      password: process.env.SQL_PASSWORD,
      domain: process.env.SQL_DOMAIN
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

Tedious computes the NTLM Message Digest 4 (MD4) hash in JavaScript. You don't need the Node.js `--openssl-legacy-provider` flag.

<a id="use-password-authentication"></a>

## Microsoft Entra password authentication

> [!IMPORTANT]
> Tedious 20.5.0 deprecates `azure-active-directory-password`, and Azure Identity deprecates the `UsernamePasswordCredential` it uses. This flow doesn't support multifactor authentication (MFA). Use a [managed identity](#system-assigned-managed-identity) for an Azure-hosted app or another [credential object](#other-credential-objects) appropriate for your environment. For more information, see [Mandatory MFA and client libraries](/entra/identity/authentication/concept-mandatory-multifactor-authentication#client-libraries).

```javascript
const config = {
  server: '<server>',
  authentication: {
    type: 'azure-active-directory-password',
    options: {
      userName: process.env.AZURE_SQL_USER,
      password: process.env.AZURE_SQL_PASSWORD,
      clientId: process.env.AZURE_CLIENT_ID,
      tenantId: process.env.AZURE_TENANT_ID
    }
  },
  options: {
    database: '<database>',
    encrypt: true,
    trustServerCertificate: false
  }
};
```

`clientId` is required. The application registration needs public client flows enabled and `user_impersonation` permission for Azure SQL Database.

This authentication type accepts only `userName`, `password`, `tenantId`, and `clientId`. The `domain` option applies only to Windows NTLM authentication.

In Tedious 20.5.0 and later versions, a connection that logs in with this authentication type emits a deprecation warning with the code `TEDIOUS_DEP_AAD_PASSWORD`. Tedious emits the warning once per process. To stop the warning, move to `token-credential` with a [credential object](#pass-a-credential-object) that fits your environment.

## Related content

- [Connection configuration](connection-configuration.md)
- [Connection options](connection-options.md)
- [Encryption and certificates](encryption-certificates.md)
- [Security best practices](security-best-practices.md)
