---
title: "Application Roles"
description: Use application roles to enable access to data only for those users who connect through a specific application in SQL Server.
author: VanMSFT
ms.author: vanto
ms.reviewer: jopilov
ms.date: 12/11/2026
ai-usage: ai-assisted
ms.service: sql
ms.subservice: security
ms.topic: concept-article
helpviewer_keywords:
  - "application roles [SQL Server], about application roles"
  - "principals [SQL Server], application roles"
  - "credentials [SQL Server], roles"
  - "application roles [SQL Server]"
  - "roles [SQL Server], application"
  - "permissions [SQL Server], roles"
  - "users [SQL Server], application roles"
  - "authentication [SQL Server], roles"
  - "groups [SQL Server], roles"
monikerRange: "=azuresqldb-current || >=sql-server-2017 || >=sql-server-linux-2017 || =azuresqldb-mi-current"
---
# Application Roles

[!INCLUDE [SQL Server Azure SQL Database Azure SQL Managed Instance](../../../includes/applies-to-version/sql-asdb-asdbmi.md)]

An application role is a database principal that enables an application to run with its own, user-like permissions. You can use application roles to enable access to specific data to only those users who connect through a particular application. Unlike database roles, application roles contain no members and are inactive by default. Application roles are enabled by using **sp_setapprole**, which requires a password. Because application roles are a database-level principal, they can access other databases only through permissions granted in those databases to **guest**. Therefore, any database in which **guest** has been disabled is inaccessible to application roles in other databases.

In [!INCLUDE[ssNoVersion](../../../includes/ssnoversion-md.md)], application roles can't access server-level metadata because they aren't associated with a server-level principal. To disable this restriction and thereby allow application roles to access server-level metadata, set the global [trace flag 4616](../../../t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql.md#tf4616) by using -T4616 or `DBCC TRACEON (4616, -1)`. If you prefer to not enable this trace flag, you can use a certificate-signed stored procedure to allow application roles to view server state, as shown in the following example.

## Example: View server information with an application role

The following example uses a certificate-signed stored procedure to give an application role access to server principals and active requests without enabling trace flag 4616. For the requests DMV, it grants `VIEW SERVER PERFORMANCE STATE` on SQL Server 2022 (16.x) and later versions, or `VIEW SERVER STATE` on earlier versions.

> [!IMPORTANT]
> Run this example only in a test SQL Server instance with an account that has permission to create databases and logins and grant server-level permissions. Run the setup, test, and cleanup steps in the connections specified.

Before running the example, replace each password placeholder, including the angle brackets, with a strong password. Use a different password for each login, the application role, and the certificate. Use the same replacement wherever a placeholder repeats.

1. In the original connection, create the database, application role, signed stored procedure, and certificate-based login. The certificate file is written to the instance's default data directory. Ensure a file named `signing_cert.cer` doesn't already exist there.

   ```sql
   USE master;
   GO

   CREATE DATABASE approle_db;
   GO

   CREATE LOGIN some_login WITH PASSWORD = '<SomeLoginPassword>';
   GO

   USE approle_db;
   GO

   CREATE USER some_user FOR LOGIN some_login;
   GO

   CREATE APPLICATION ROLE an_approle WITH PASSWORD = '<ApplicationRolePassword>';
   GO

   CREATE LOGIN execute_as_login WITH PASSWORD = '<ExecuteAsLoginPassword>';
   GO

   USE master;
   GO

   GRANT VIEW ANY DEFINITION TO execute_as_login;
   IF CONVERT(int, SERVERPROPERTY('ProductMajorVersion')) >= 16
       EXEC ('GRANT VIEW SERVER PERFORMANCE STATE TO execute_as_login;');
   ELSE
       GRANT VIEW SERVER STATE TO execute_as_login;
   GO

   USE approle_db;
   GO

   CREATE USER execute_as_user FOR LOGIN execute_as_login;
   GO

   -- The application role has no server identity, so use an execution
   -- context with the required server-level permissions.
   CREATE PROC usp_access_server_system_tables
     WITH EXECUTE AS 'execute_as_user'
   AS
     SELECT * FROM master.sys.server_principals;
     SELECT * FROM master.sys.dm_exec_requests;
   GO

   GRANT EXECUTE ON usp_access_server_system_tables TO an_approle;
   GO

   CREATE CERTIFICATE signing_cert ENCRYPTION BY PASSWORD = '<CertificatePassword>'
       WITH SUBJECT = 'Signing Cert';
   GO

   BACKUP CERTIFICATE signing_cert TO FILE = 'signing_cert.cer';
   GO

   ADD SIGNATURE TO usp_access_server_system_tables
       BY CERTIFICATE signing_cert WITH PASSWORD = '<CertificatePassword>';
   GO

   -- Copy the signing certificate into master to authenticate
   -- execution contexts that enter from the signed procedure.
   USE master;
   GO

   CREATE CERTIFICATE signing_cert FROM FILE = 'signing_cert.cer';
   GO

   -- Server-level permissions require AUTHENTICATE SERVER
   -- on a login mapped to the certificate.
   CREATE LOGIN signing_cert_login FROM CERTIFICATE signing_cert;
   GO

   GRANT AUTHENTICATE SERVER TO signing_cert_login;
   GO
   ```

1. Open a new connection as `some_login`. Enable the application role and run the stored procedure to verify that the application role can access server information.

   ```sql
   USE approle_db;
   GO

   EXEC sp_setapprole 'an_approle', '<ApplicationRolePassword>';
   GO

   EXEC usp_access_server_system_tables;
   GO
   ```

1. Close the test connection. Return to the original connection and remove the objects created by the example.

   ```sql
   USE master;
   GO

   DROP DATABASE approle_db;
   GO

   DROP LOGIN some_login;
   GO

   DROP LOGIN execute_as_login;
   GO

   DROP LOGIN signing_cert_login;
   GO

   DROP CERTIFICATE signing_cert;
   GO
   ```

1. Delete the `signing_cert.cer` file from the instance's default data directory.

## Connect with an Application Role

The following steps make up the process by which an application role switches security contexts:

1. A user executes a client application.

1. The client application connects to an instance of [!INCLUDE[ssNoVersion](../../../includes/ssnoversion-md.md)] as the user.

1. The application then executes the `sp_setapprole` stored procedure with a password known only to the application.

1. If the application role name and password are valid, the application role is enabled.

1. At this point, the connection loses the permissions of the user and assumes the permissions of the application role.

The permissions acquired through the application role remain in effect for the duration of the connection.

In earlier versions of [!INCLUDE[ssNoVersion](../../../includes/ssnoversion-md.md)], the only way for a user to reacquire its original security context after starting an application role is to disconnect and reconnect to [!INCLUDE[ssNoVersion](../../../includes/ssnoversion-md.md)]. Beginning with [!INCLUDE[ssVersion2005](../../../includes/ssversion2005-md.md)], `sp_setapprole` has an option that creates a cookie. The cookie contains context information before the application role is enabled. The `sp_unsetapprole` stored procedure then uses the cookie to revert the session to its original context. For information about this new option and an example, see [sp_setapprole (Transact-SQL)](../../../relational-databases/system-stored-procedures/sp-setapprole-transact-sql.md) and [sp_unsetapprole (Transaction-SQL)](../../system-stored-procedures/sp-unsetapprole-transact-sql.md).

> [!IMPORTANT]  
> The ODBC **encrypt** option is not supported by **SqlClient**. When you are transmitting confidential information over a network, use Transport Layer Security (TLS), previously known as Secure Sockets Layer (SSL), or IPsec to encrypt the channel. If you must persist credentials in the client application, encrypt the credentials by using the crypto API functions. In [!INCLUDE[ssVersion2005](../../../includes/ssversion2005-md.md)] and later versions, the parameter *password* is stored as a one-way hash.

## Related Tasks

| Task | Type |
| --- | --- |
| Create an application role. | [Create an Application Role](../../../relational-databases/security/authentication-access/create-an-application-role.md) and [CREATE APPLICATION ROLE (Transact-SQL)](../../../t-sql/statements/create-application-role-transact-sql.md) |
| Alter an application role. | [ALTER APPLICATION ROLE (Transact-SQL)](../../../t-sql/statements/alter-application-role-transact-sql.md) |
| Delete an application role. | [DROP APPLICATION ROLE (Transact-SQL)](../../../t-sql/statements/drop-application-role-transact-sql.md) |
| Using an application role. | [sp_setapprole (Transact-SQL)](../../../relational-databases/system-stored-procedures/sp-setapprole-transact-sql.md) |

## Related content

- [Securing SQL Server](../securing-sql-server.md)
