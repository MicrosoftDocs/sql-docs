---
title: "Configure a report server database connection (Report Server Configuration Manager)"
description: "Learn about how each instance requires a connection to the report server database that stores reports, shared data sources, and metadata managed by the server."
ms.date: 09/25/2024
ms.service: reporting-services
ms.subservice: report-server
ms.topic: concept-article
ms.custom:
  - updatefrequency5
# customer-intent: As a SQL Server administrator, I want to understand how to configure and manage a SQL Server report server database connection so that I can ensure seamless report server operations.
---

# Configure a report server database connection (Report Server Configuration Manager)

[!INCLUDE [ssrs-appliesto](../../includes/ssrs-appliesto.md)] [!INCLUDE [ssrs-appliesto-2016-and-later](../../includes/ssrs-appliesto-2016-and-later.md)] [!INCLUDE[ssrs-appliesto-pbirsi](../../includes/ssrs-appliesto-pbirs.md)]

[!INCLUDE [ssrs-previous-versions](../../includes/ssrs-previous-versions.md)]

In this article, you learn how to configure the SQL Server connection that a report server uses to access its report server database, including credentials, encryption, and failover options.

Each report server instance requires a connection to the report server database that stores the reports, shared data sources, resources, and metadata managed by the server. You can create the initial connection during a report server installation if you install the default configuration. In most cases, use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool to configure the connection after setup is complete. Modify the connection at any time to change the account type or reset credentials. For more information on how to create the database and configure the connection, see [Create a Native mode report server database (Report Server Configuration Manager)](../../reporting-services/install-windows/ssrs-report-server-create-a-native-mode-report-server-database.md).

## When to configure a report server database connection

Configure a report server database connection in the following circumstances:

- **First-time configuration**: When you first use the report server.
- **Database changes**: When you need a report server to use a different report server database.
- **Account changes**: When the user account or password that's used for the database connection changes.
   > [!NOTE]
   > Update the connection when the account information is stored in the `RSReportServer.config` file. If you use the service account, which uses Windows integrated security, the password isn't stored. For more information about changing accounts, see [Configure the report server service account (Report Server Configuration Manager)](../../reporting-services/install-windows/configure-the-report-server-service-account-ssrs-configuration-manager.md).
- **Connection security changes**: When you need to change the catalog connection's encryption mode or update the configuration to meet SQL Server certificate requirements.
- **Scale-out deployment**: If you configure a scale-out deployment, create multiple connections to a report server database. For more information about how to perform this multi-step operation, see [Configure a Native mode report server scale-out deployment (Report Server Configuration Manager)](../../reporting-services/install-windows/configure-a-native-mode-report-server-scale-out-deployment.md).

## How Reporting Services connects to the database engine

Report server access to a report server database depends on:

- **Credentials and connection information**: Specified for the report server database and used exclusively by the report server.
- **Encryption keys**: Necessary for storing and retrieving sensitive data. Created automatically when you configure the database for the first time. After you create the keys, you must update them if you change the Report Server service identity. For more information about working with encryption keys, see [Configure and manage encryption keys (Report Server Configuration Manager)](../../reporting-services/install-windows/ssrs-encryption-keys-manage-encryption-keys.md).

The report server database is an internal component that only the report server can access. The report server exclusively uses the credentials and connection information you specify for the report server database. Users who request reports don't need database permissions or a database sign-in for the report server database.

The report server uses a SQL Server client provider to connect to the [!INCLUDE[ssDE](../../includes/ssde-md.md)] that hosts the report server database. The provider and supported connection options depend on the report server release. A local connection can use shared memory. For remote connections, or when using the SQL high-availability connection options described in this article, configure TCP/IP connectivity to SQL Server.

You can verify that the instance accepts TCP/IP connections by opening SQL Server Configuration Manager. Go to **SQL Server Network Configuration** and choose **Protocols for MSSQLSERVER**, or the corresponding entry for your named instance. Confirm that **TCP/IP** is enabled. For more information, see [Enable or disable a server network protocol](../../database-engine/configure-windows/enable-or-disable-a-server-network-protocol.md) in [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)].

## Define a report server database connection

To configure the connection, use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration Manager tool or the **rsconfig** command-line utility. A report server requires the following connection information:

- **[!INCLUDE[ssDE](../../includes/ssde-md.md)] instance name**: The name of the [!INCLUDE[ssDE](../../includes/ssde-md.md)] instance hosting the report server database.
- **Report server database name**: When creating a connection for the first time, you can create a new report server database or select an existing database. For more information, see [Create a report server database, Report Server Configuration Manager](../../reporting-services/install-windows/ssrs-report-server-create-a-report-server-database.md).
- **Credential type**: Use the service account, a Windows domain account, or [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] database sign-in credentials.
- **User name and password**: Required only if you're using Windows domain account or [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] sign-in credentials.

The credentials you provide must have access to the report server database. If you use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool, this step occurs automatically. For more information, see [Database permissions](#database-permissions).

## Configure encryption and failover options

> [!NOTE]
> Power BI Report Server September 2026 and later versions include the Configuration Manager controls in this section. Earlier Power BI Report Server releases and SQL Server Reporting Services releases might not expose these controls. The options described here are Configuration Manager controls, not additional command-line switches for `rsconfig.exe`.

In Power BI Report Server Configuration Manager, select **Database**, select **Change Database**, and create a new report server database or choose an existing one. On the page where you specify the SQL Server instance and connection credentials, select an encryption mode and, if appropriate, enable **MultiSubnetFailover** before selecting **Test Connection**.

These settings apply to the SQL connection used by the wizard and the catalog connection it configures for the report server. Complete the wizard to save the configuration.

> [!IMPORTANT]
> These options control connections from Power BI Report Server to its catalog databases, normally named `ReportServer` and `ReportServerTempDB`. They don't configure browser-to-report-server HTTPS, connections to report data sources, or encryption of database files at rest. For incoming HTTPS connections, see [Configure TLS connections on a native mode report server](../security/configure-ssl-connections-on-a-native-mode-report-server.md).

### Choose an encryption mode

Transport Layer Security (TLS) protects SQL connection traffic in transit. Select one of the following modes:

| Mode | Behavior | When to use |
|---|---|---|
| **Recommended** | During the connection test, first tries **Required (True)**. If that attempt fails with a SQL connection exception, tries **Optional (False)**. If the optional connection succeeds, the wizard displays a warning and selects Optional. It doesn't try Strict. | Use when you want the wizard to try required encryption first and can review a compatibility fallback. This choice doesn't guarantee encryption. |
| **Required (True)** | Sets `Encrypt=True`, also called Mandatory encryption. Requires encrypted SQL traffic and, with the wizard's certificate-validation settings, a valid server certificate trusted by the computer making the connection and matching the SQL connection name. Doesn't fall back to Optional. | Use when encryption is required and you don't require the newer TDS 8.0 connection protocol. |
| **Strict** | Sets `Encrypt=Strict`. Requires encryption using Tabular Data Stream (TDS) 8.0 and server certificate validation. The SQL endpoint must support TDS 8.0, such as a suitably configured SQL Server 2022 or later endpoint. Doesn't fall back to Required or Optional. | Use when you require Strict encryption, including when SQL Server is configured with **Force Strict Encryption**. |
| **Optional (False)** | Sets `Encrypt=False`, also called Optional encryption. The client doesn't require full-connection encryption. SQL Server can still require encryption; otherwise, application traffic can be unencrypted. | Use only when you deliberately accept optional encryption for compatibility. This setting doesn't force encryption off at SQL Server. |

> [!WARNING]
> **Recommended** is a connection-selection step in the wizard, not a permanent automatic security mode. The wizard saves the resulting encryption setting. If Recommended selects Optional, the catalog connection can be unencrypted unless SQL Server requires encryption. The report server doesn't retry the Recommended selection process on every connection. If your policy requires encryption, select **Required (True)** or **Strict** and resolve connection or certificate errors instead of accepting the fallback.

Strict uses TDS 8.0, but doesn't require TLS 1.3 specifically. TDS 8.0 can use TLS 1.2 or TLS 1.3, depending on client, server, and operating system capabilities and configuration. Selecting Strict in Configuration Manager doesn't enable **Force Strict Encryption** on SQL Server.

For details about encryption modes and certificate validation, see [Encryption and certificate validation in Microsoft.Data.SqlClient](../../connect/ado-net/encryption-and-certificate-validation.md).

### Configure a trusted SQL Server certificate

To set up an encrypted connection with server identity validation:

1. Configure SQL Server with a certificate that meets the [SQL Server certificate requirements](../../database-engine/configure-windows/certificate-requirements.md).
1. Ensure that the certificate includes the name Power BI Report Server uses to connect. If you connect through an availability-group listener, the certificate must cover the listener name.
1. Ensure that the Power BI Report Server computer trusts the issuing certificate authority and any required intermediate certificates. If you run Configuration Manager from a different computer, that computer must also trust the certificate chain for its connection tests.
1. Select **Required (True)** or **Strict**, as appropriate, and test the connection before completing the wizard.

If certificate validation fails, correct the trust chain, certificate name, or certificate validity problem. Don't treat an optional fallback as a resolution when encryption is required.

For certificate setup instructions, see [Configure SQL Server encryption](../../database-engine/configure-windows/configure-sql-server-encryption.md).

### Enable MultiSubnetFailover

Select **Enable MultiSubnetFailover** when connecting to a catalog database through an Always On availability-group listener or a failover-cluster instance's virtual server name, particularly when the endpoint spans multiple subnets.

This option sets `MultiSubnetFailover=True`. When the endpoint resolves to multiple IP addresses, the SQL client can attempt TCP connections to those addresses in parallel and use the first successful connection. It also accelerates TCP connection retries. This behavior can reduce connection delays when an address is unavailable after a failover.

- Use the listener or virtual server name, rather than the name of an individual replica.
- Configure TCP/IP connectivity and the required SQL Server ports.
- Choose the encryption mode separately. MultiSubnetFailover doesn't enable or disable encryption.
- Configure SQL Server high availability separately. This checkbox doesn't create an availability group or initiate a failover.
- Allow for interrupted work during failover. The option helps establish connections; it doesn't preserve an in-flight report operation or transaction when its connection breaks.

For supported endpoints, connection-string limitations, and reconnect behavior, see [High availability and disaster recovery with Microsoft.Data.SqlClient](../../connect/ado-net/sql/sqlclient-support-high-availability-disaster-recovery.md).

## Store database connection information

[!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] stores and encrypts the connection information in the following `RSReportServer.config` settings. Use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool or **rsconfig** utility to create encrypted values for these settings.

Not all values are set for every connection type. If you configure the connection to use the service account, `LogonUser`, `LogonDomain`, and `LogonCred` are empty, as follows:

```xml
<Dsn></Dsn>
<ConnectionType></ConnectionType>
<LogonUser></LogonUser>
<LogonDomain></LogonDomain>
<LogonCred></LogonCred>
```

If you configure the connection to use a specific Windows account or database sign-in credentials and you then change the account or sign-in credentials, remember to update the stored values.

## Choose a credential type

There are three types of credentials that you can use in a connection to a report server database:

- **Windows integrated security with the Report Server service account**: Because the report server is implemented as a single service, only the account under which the service runs requires database access.
- **Windows user account**: If the report server and the report server database are installed on the same computer, you can use a local account. Otherwise, use a domain account.
- **SQL Server sign-in credentials**: Use SQL Server sign-in credentials to authenticate and connect to the report server database. This option is useful when the database server is in a different domain or when you use workgroup security instead of domain security.

> [!NOTE]
> You can't use a custom authentication extension to connect to a report server database. Custom authentication extensions are used only to authenticate a principal to a report server. They don't affect connections to the report server database or to external data sources that provide content to reports.

::: moniker range="<=sql-server-ver15"
> [!NOTE]
> When you use Azure SQL Managed Instance to host report server databases, SQL Server authentication is the only supported credential type. In addition, Managed Instance can't host a report server instance.
::: moniker-end

### Use Windows integrated security with the Report Server service account

You can use Windows integrated security to connect through the Report Server service account. The account is granted sign-in rights to the report server database. This credential type is the default chosen by Setup if you install [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] in the default configuration.

The service account is a trusted account that provides a low-maintenance approach to managing a report server database connection. Because the service account uses Windows integrated security to make the connection, the credentials don't have to be stored. However, if you then change the service account password or identity, be sure to use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool to make the change. The tool automatically updates the database permissions to use the revised account information. For more information, see [Configure the report server service account (Report Server Configuration Manager)](../../reporting-services/install-windows/configure-the-report-server-service-account-ssrs-configuration-manager.md).

If you configure the database connection to use the service account and the report server database is on a remote computer, the account must have network permissions. Don't use the service account if the report server database is on a different domain, behind a firewall, or if you use workgroup security instead of domain security. Use a [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] database user account instead.

If you configure the instance of the [!INCLUDE[ssDE](../../includes/ssde-md.md)] for Windows Authentication, ensure the instance is in the same domain or a trusted domain with the report server computer. You can then configure the connection to use the service account. Alternatively, you can use a domain user account that you manage as a connection property through the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool. If the database server is in a different domain, or if you use workgroup security, configure the connection to use [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] database sign-in credentials. In this case, be sure to encrypt the connection.

### Use a Windows user account

You can specify a Windows user account for the report server connection to the report server database. If you use a local or domain account, update the report server database connection every time you change the password or the account. Always use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool to update the connection.

### Use SQL Server sign-in credentials

You can specify one set of [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] sign-in credentials to connect to the report server database. If you use [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] authentication and the report server database is on a remote computer, protect the connection with encryption. For the Power BI Report Server releases described in this article, see [Configure encryption and failover options](#configure-encryption-and-failover-options). If you use database sign-in credentials, update the report server database connection every time you change the password or the account.

## Database permissions

Accounts used to connect to the report server database are granted the following roles:

| Database | Role |
|---|---|
| `ReportServer` | `public`<br>`RSExecRole` |
| `master`<br>`msdb`<br>`ReportServerTempDB` | `RSExecRole` |

When you use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool to create or modify the connection, these permissions are granted automatically. If you use the **rsconfig** utility, and you specify a different account for the connection, update the [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] sign-in credentials for that new account. You can create script files in the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool that update the [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] sign-in credentials for the report server.

## Verify the database name

Use the [!INCLUDE[ssRSnoversion](../../includes/ssrsnoversion-md.md)] Configuration tool to determine which report server database a particular report server instance uses. To find the name, connect to the report server instance and open the **Database** page.

## Use a different report server database or move a report server database

You can configure a report server instance to use a different report server database by changing the connection information. A common case for switching databases is when you deploy a production report server. Switching from a test report server database to a production report server database is typically how production servers are rolled out. You can also move a report server database to another computer. For more information, see [Upgrade and migrate Reporting Services](../../reporting-services/install-windows/upgrade-and-migrate-reporting-services.md) in [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)].

## Configure multiple report servers to use the same report server database

You can configure multiple report servers to use the same report server database. This deployment configuration is called a scale-out deployment. This configuration is a prerequisite if you want to run multiple report servers in a server cluster. However, you can also use this configuration if you want to segment service applications. You can use it to test the installation and settings of a new report server instance to compare it with an existing report server installation. For more information, see [Configure a Native mode report server scale-out deployment](../../reporting-services/install-windows/configure-a-native-mode-report-server-scale-out-deployment.md).

## Related content

- [Create a report server database, Report Server Configuration Manager](ssrs-report-server-create-a-report-server-database.md)
- [Manage a Reporting Services native mode report server](../report-server/manage-a-reporting-services-native-mode-report-server.md)
- [Configure the Report Server Service Account (Report Server Configuration Manager)](configure-the-report-server-service-account-ssrs-configuration-manager.md)
- [Configure TLS connections on a native mode report server](../security/configure-ssl-connections-on-a-native-mode-report-server.md)
- [Encryption and certificate validation in Microsoft.Data.SqlClient](../../connect/ado-net/encryption-and-certificate-validation.md)
- [High availability and disaster recovery with Microsoft.Data.SqlClient](../../connect/ado-net/sql/sqlclient-support-high-availability-disaster-recovery.md)
- [Reporting Services forum](https://go.microsoft.com/fwlink/?LinkId=620231)