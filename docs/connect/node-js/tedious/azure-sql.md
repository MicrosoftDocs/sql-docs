---
title: "Azure SQL Database with Tedious"
description: "Connect Node.js applications to Azure SQL Database and Azure SQL Managed Instance with the Tedious driver."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 11/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Azure SQL Database with Tedious

Use Tedious to connect Node.js applications to Azure SQL Database and Azure SQL Managed Instance. For Azure SQL Database, use the server name format `<server>.database.windows.net` and port 1433.

## Configure the connection

Use Transport Layer Security (TLS) encryption and certificate validation for Azure SQL connections. Set `encrypt: true` and `trustServerCertificate: false`.

For production on an Azure host, enable managed identity and grant it database access. Install the [credential dependency](authentication.md#install-the-credential-dependency). These examples select the host's system-assigned managed identity explicitly:

```javascript
const { Connection } = require('tedious');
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
    port: 1433,
    encrypt: true,
    trustServerCertificate: false,
    connectTimeout: 30000,
    requestTimeout: 30000
  }
};

const connection = new Connection(config);
```

For a user-assigned managed identity, use `new ManagedIdentityCredential({ clientId: process.env.AZURE_CLIENT_ID })` with the intended identity's client ID. For local development, use `azure-active-directory-default` after reviewing its [credential-chain caveats](authentication.md#use-defaultazurecredential). It can select an unintended available identity and add probing latency; it doesn't guarantee passwordless authentication or managed identity in Azure. For more information about production credential selection, see [Pass a credential object](authentication.md#pass-a-credential-object).

## Allow network access

For connections through the Azure SQL Database public endpoint, configure a firewall rule that allows the client's Internet Protocol (IP) address. For a private endpoint, configure the private network path and name resolution instead.

For Azure SQL Managed Instance, connect through the network path configured for the managed instance, such as a virtual network or private endpoint.

### Choose the endpoint and network path

Copy the endpoint from the resource's connection details rather than constructing it from an IP address.

| Deployment | Connection requirements |
| --- | --- |
| Azure SQL Database public endpoint | Use the logical server host name and Transmission Control Protocol (TCP) port 1433. Allow the application's actual outbound public IP, which can differ from your workstation's IP. |
| Azure SQL Database private endpoint | Use the ordinary logical server host name. From the application host, verify it resolves to the private endpoint and that routing and network rules allow the connection. |
| Azure SQL Managed Instance | Use the configured instance endpoint and its port. A managed instance public endpoint uses port 3342, not the 1433 value in the Azure SQL Database examples. |

For Azure SQL Database with the Redirect connection policy, reaching the gateway on port 1433 isn't sufficient. Public Redirect connections also need outbound access to regional Azure SQL addresses on ports 11000 through 11999. Private endpoints have separate Redirect port requirements. Use the service's [connectivity architecture](/azure/azure-sql/database/connectivity-architecture) and [private endpoint guidance](/azure/azure-sql/database/private-endpoint-overview) for the applicable network rules.

Test from the deployed application environment, not only from a developer workstation. A valid token can't bypass firewall or private-network rules. Conversely, a successful TCP probe doesn't prove that authentication, redirection, or database authorization succeeds.

### Verify the deployment

1. Confirm name resolution and TCP reachability for the configured endpoint from the application host.
1. Run the [installation verification](install.md#verify-the-installation) using the deployment's explicit credential, database, and TLS settings.
1. Check the [authenticated database principal](authentication.md#verify-the-identity-and-database-access) and run a representative read or write under the application's permissions.
1. Record connection duration and failure codes without recording tokens or secrets. Check cold startup separately from requests on an already-open connection.

## Handle transient faults

Azure SQL connections can fail during failover, throttling, service movement, or network interruption. Tedious retries eligible transient errors reported during login with `maxRetriesOnTransientErrors`, which defaults to `3`, and `connectionRetryInterval`, which defaults to `500` milliseconds. These settings don't retry every network or connection-timeout error.

Request failures need application-level retry logic. Retry only operations that are safe to repeat, and use exponential backoff. For more information, see [Error handling and retry patterns](error-handling.md).

Tedious doesn't restore a broken session's transaction, temporary tables, or session settings onto a new connection. Remove a failed connection from the pool, establish a new connection, and retry the whole logical operation only when its outcome is known or repeating it is safe.

For a write that loses its response, the server might already have committed. Use a unique operation key and a database constraint or another application-specific way to detect a completed operation before retrying. Don't replay individual statements from a failed transaction on a different connection.

Limit both the retry count and the elapsed time, and add randomized delay to the backoff. Stop retrying when the caller cancels. Avoid multiplying the driver's connection retries by unbounded pool and application retries. Don't retry authentication configuration errors, certificate failures, or permission denials. Fix the configuration instead.

Set a connection budget across replicas. For example, 10 connections per process across six processes can open 60 sessions. Include deployment overlap and background jobs in the budget. Pooling reduces connection-setup overhead, but it doesn't remove service resource limits or make one Tedious connection accept concurrent requests.

## Use read scale-out replicas

Set `readOnlyIntent: true` when you want to request read-only routing to a readable replica. This option applies when the Azure SQL configuration supports read scale-out or read-only routing.

Connect to the intended database and verify that its service tier and replica configuration support this routing. The option requests routing; it doesn't create a replica or replace database permissions. A read replica can lag behind the primary. Keep read-after-write operations on the primary when the application requires the latest committed value.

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
    port: 1433,
    encrypt: true,
    trustServerCertificate: false,
    readOnlyIntent: true
  }
};
```

## Connect to failover group listeners

Set `multiSubnetFailover: true` when you connect to a failover group listener. This option reduces client recovery latency on failover.

Replace the sample host name with the failover group's read-write listener, not an individual server host name. Maintain permissions and network access for the secondary region. The option doesn't replay in-flight requests or preserve a transaction through failover. Test failover with the application's retry and connection-discard logic before relying on it for recovery.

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
    port: 1433,
    encrypt: true,
    trustServerCertificate: false,
    multiSubnetFailover: true
  }
};
```

## Related content

- [Quickstart: Connect and query](quickstart.md)
- [Authentication](authentication.md)
- [Encryption and certificates](encryption-certificates.md)
- [Connection options](connection-options.md)
- [Error handling and retry patterns](error-handling.md)
- [Troubleshooting](troubleshooting.md)
