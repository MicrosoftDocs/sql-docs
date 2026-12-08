---
title: Using Microsoft Entra ID with the ODBC Driver
description: The Microsoft ODBC Driver for SQL Server allows ODBC applications to connect to Azure SQL Database or Azure SQL Managed Instance by authenticating with Microsoft Entra ID.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sunilbs, mcimfl
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
ms.custom:
  - linux-related-content
  - sfi-image-nochange
---
# Using Microsoft Entra ID with the ODBC Driver

[!INCLUDE[Driver_ODBC_Download](../../includes/driver_odbc_download.md)]

[!INCLUDE [entra-id](../../includes/entra-id-hard-coded.md)]

## Purpose

The Microsoft ODBC Driver for SQL Server supports Microsoft Entra ID authentication when you connect to Azure SQL Database or Azure SQL Managed Instance. Driver 18 is the current major version. Driver 17 remains supported and includes all authentication methods described in this article when you meet the version and platform requirements in the following table.

To use Microsoft Entra authentication, you must configure your Azure SQL data source. For more information, see [Configure and manage Microsoft Entra authentication with Azure SQL](/azure/azure-sql/database/authentication-aad-configure).

## Choose an authentication method

The `Authentication` connection string or data source name (DSN) keyword tells the driver which authentication method to use. You can also pass an access token programmatically with `SQL_COPT_SS_ACCESS_TOKEN`.

| Method | Setting | Minimum Driver 17 version and platform | Credentials |
| --- | --- | --- | --- |
| Integrated | `Authentication=ActiveDirectoryIntegrated` | Windows: 17.0. Linux and macOS: 17.6. | On Windows, the driver uses the signed-in Windows credential. On Linux and macOS, obtain a Kerberos ticket before connecting. |
| Interactive | `Authentication=ActiveDirectoryInteractive` | Windows: 17.1. Not supported on Linux or macOS. | For Driver 17.7 and earlier, provide `UID` and omit `PWD`. With Driver 17.8 and later versions, `UID` is optional and is a sign-in hint; `PWD` is ignored. The driver displays an interactive sign-in prompt and supports multifactor authentication. |
| Managed identity | `Authentication=ActiveDirectoryMsi` | Windows, Linux, and macOS: 17.3.1.1. Azure Arc and Azure Cloud Shell: 17.10.5 or 18.3.1. | For a system-assigned identity, omit `UID`. For a user-assigned identity, set `UID` as described in [Example connection strings](#example-connection-strings). |
| Service principal | `Authentication=ActiveDirectoryServicePrincipal` | Windows, Linux, and macOS: 17.7. | Set `UID` to the application client ID and `PWD` to the client secret. |
| Username and password | `Authentication=ActiveDirectoryPassword` | Windows, Linux, and macOS: 17.0. | Set `UID` and `PWD`. This method is deprecated. For more information, see [ActiveDirectoryPassword is deprecated](#activedirectorypassword-is-deprecated). |
| Access token | `SQL_COPT_SS_ACCESS_TOKEN` connection attribute | Windows, Linux, and macOS: 17.0. | Pass the token in an `ACCESSTOKEN` structure. Don't combine it with `UID`, `PWD`, `Authentication`, or `Trusted_Connection`. |

These requirements are method-specific. For example, installing Driver 17.5 on Linux doesn't add integrated authentication because Linux and macOS support for that method starts in 17.6.

> [!NOTE]
> On Linux and macOS before version 17.6, the driver supports Microsoft Entra authentication only when it authenticates directly with Microsoft Entra ID. Username and password authentication might fail when the configuration requires an Active Directory Federation Services (AD FS) endpoint. Driver 17.6 and later remove this limitation.

<a name='new-andor-modified-dsn-and-connection-string-keywords'></a>

## DSN and connection string keywords

Use the `Authentication` keyword in a DSN or connection string to control the authentication mode. A value in the connection string overrides the DSN value. The _pre-attribute value_ of `Authentication` is the value computed from the connection string and DSN.

|Name|Values/Default|Description|
|-|-|-|
|`Authentication`|`(not set)`(default), `(empty string)`, `SqlPassword`, `ActiveDirectoryIntegrated`, `ActiveDirectoryInteractive`, `ActiveDirectoryMsi`, `ActiveDirectoryServicePrincipal`, `ActiveDirectoryPassword` [DEPRECATED]|Controls the authentication mode.<br/><br/>`(not set)` - Authentication mode determined by other keywords (existing legacy connection options.)<br/><br/>`(empty string)` - (Connection string only.) Override and unset an `Authentication` value set in the DSN.<br/><br/>`SqlPassword` - Directly authenticate to SQL using a username and password.<br/><br/>`ActiveDirectoryIntegrated` - _Windows, and Linux/macOS 17.6 and later versions, driver only_. Authenticate with a Windows credential federated through Microsoft Entra ID with integrated authentication.<br/><br/>`ActiveDirectoryInteractive` - _Windows driver only_. Authenticate with a Microsoft Entra identity using interactive authentication.<br/><br/>`ActiveDirectoryMsi` - Authenticate with a Microsoft Entra managed identity. For a user-assigned identity, set UID to the identity's client ID for Azure App Service or Azure Container Instance; otherwise, use its object ID. For system-assigned identity, UID isn't required.<br/><br/>`ActiveDirectoryServicePrincipal` - (17.7 and later versions) Authenticate with a Microsoft Entra service principal. UID is set to the client ID of the service principal. PWD is set to the client secret.<br/><br/>`ActiveDirectoryPassword` - [DEPRECATED] Authenticate with a Microsoft Entra identity using a username and password.<br/><br/>`ActiveDirectoryPassword` is deprecated. For more information, see [ActiveDirectoryPassword is deprecated](#activedirectorypassword-is-deprecated).|
|`Encrypt`|`(not set)` (default), `Yes`/`Mandatory` (18.0 and later versions), `No`/`Optional` (18.0 and later versions), `Strict` (18.0 and later versions)|Controls encryption for a connection. When you don't explicitly set encryption, Driver 17 defaults to `Yes` if the pre-attribute value of `Authentication` isn't _`none`_ or `SQL_COPT_SS_ACCESS_TOKEN` is set; otherwise, the default is `No`. In Driver 18.0.1 and later versions, the default is `Yes` (`Mandatory`). Authentication and encryption remain separate settings. If `SQL_COPT_SS_AUTHENTICATION` overrides the pre-attribute value of `Authentication`, explicitly set encryption in the DSN, connection string, or `SQL_COPT_SS_ENCRYPT` connection attribute.|

<a name='new-andor-modified-connection-attributes'></a>

## Connection attributes

The following pre-connect connection attributes have either been introduced or modified to support Microsoft Entra authentication. When a connection attribute has a corresponding connection string or DSN keyword and is set, the connection attribute takes precedence.

|Attribute|Type|Values|Default|Description|
|-|-|-|-|-|
|`SQL_COPT_SS_AUTHENTICATION`|`SQL_IS_INTEGER`|`SQL_AU_NONE`, `SQL_AU_PASSWORD`, `SQL_AU_AD_INTEGRATED`, `SQL_AU_AD_PASSWORD`, `SQL_AU_AD_INTERACTIVE`, `SQL_AU_AD_MSI`, `SQL_AU_AD_SPA`, `SQL_AU_RESET`|(not set)|See description of `Authentication` keyword above. `SQL_AU_NONE` is provided to explicitly override a set `Authentication` value in the DSN and/or connection string, while `SQL_AU_RESET` unsets the attribute if it was set, allowing the DSN or connection string value to take precedence.|
|`SQL_COPT_SS_ACCESS_TOKEN`|`SQL_IS_POINTER`|Pointer to `ACCESSTOKEN` or NULL|NULL|If non-null, specifies the Microsoft Entra access token to use. It's an error to specify an access token and also `UID`, `PWD`, `Trusted_Connection`, or `Authentication` connection string keywords or their equivalent attributes. <br> **NOTE:** ODBC Driver version 13.1 only supports this setting on _Windows_.|
|`SQL_COPT_SS_ENCRYPT`|`SQL_IS_INTEGER`|`SQL_EN_OFF`, `SQL_EN_ON`|(see description)|Controls the client's encryption request. `SQL_EN_OFF` doesn't prevent the server from requiring encryption. In Driver 17, if you don't explicitly set encryption and the pre-attribute value of `Authentication` isn't _`none`_ or `SQL_COPT_SS_ACCESS_TOKEN` is set, the default is `SQL_EN_ON`. Otherwise, Driver 17 defaults to `SQL_EN_OFF`. In Driver 18.0.1 and later versions, the default is `SQL_EN_ON` regardless of authentication when you don't explicitly set encryption. If `SQL_COPT_SS_AUTHENTICATION` overrides the pre-attribute value of `Authentication`, explicitly set encryption in the DSN, connection string, or this attribute. For encryption and certificate-validation behavior, see [Example connection strings](#example-connection-strings).|
|`SQL_COPT_SS_OLDPWD`|\-|\-|\-|Not supported with Microsoft Entra ID, since password changes to Microsoft Entra principals can't be accomplished through an ODBC connection. <br><br>Password expiration for SQL Server Authentication was introduced in SQL Server 2005. The `SQL_COPT_SS_OLDPWD` attribute was added to allow the client to provide both the old and the new password for the connection. When this property is set, the provider won't use the connection pool for the first connection or for future connections, since the connection string contains the "old password", which has now changed.|
|`SQL_COPT_SS_INTEGRATED_SECURITY`|`SQL_IS_INTEGER`|`SQL_IS_OFF`,`SQL_IS_ON`|`SQL_IS_OFF`|_Deprecated_; use `SQL_COPT_SS_AUTHENTICATION` set to `SQL_AU_AD_INTEGRATED` instead. <br><br>Forces use of Windows Authentication (Kerberos on Linux and macOS) for access validation on server login. When Windows Authentication is used, the driver ignores user identifier and password values provided as part of `SQLConnect`, `SQLDriverConnect`, or `SQLBrowseConnect` processing.|

## ActiveDirectoryPassword is deprecated

[!INCLUDE [entra-password-auth-deprecation](../../includes/entra-password-auth-deprecation.md)]

<a name='ui-additions-for-azure-active-directory-windows-driver-only'></a>

## UI Additions for Microsoft Entra ID (Windows driver only)

The DSN setup and connection UIs of the driver have been enhanced with the extra options necessary to authenticate with Microsoft Entra ID.

### Creating and editing DSNs in the UI

It's possible to use Microsoft Entra authentication options when creating or editing an existing DSN using the driver's setup UI:

`Authentication=ActiveDirectoryIntegrated` for Microsoft Entra integrated authentication to Azure SQL

![The DSN creation and editing screen with Microsoft Entra integrated authentication selected.](windows/create-dsn-ad-integrated.png)

`Authentication=ActiveDirectoryPassword` for Microsoft Entra username/password authentication to Azure SQL

> [!NOTE]
> ActiveDirectoryPassword is deprecated. For more information, see [ActiveDirectoryPassword is deprecated](#activedirectorypassword-is-deprecated).

![The DSN creation and editing screen with Microsoft Entra Password authentication selected.](windows/create-dsn-ad-password.png)

`Authentication=ActiveDirectoryInteractive` for Microsoft Entra interactive authentication to Azure SQL

![The DSN creation and editing screen with Microsoft Entra Interactive authentication selected.](windows/create-dsn-ad-interactive.png)

> [!NOTE]
> As of driver version 17.9, the interactive authentication behavior has changed. Users will always be prompted for credentials unless the driver has a valid access token cached. This change prevents users on Microsoft Entra joined devices from skipping the prompt and automatically signing in with cached credentials when using `ActiveDirectoryInteractive` authentication.

`Authentication=SqlPassword` for username/password authentication to SQL Server and Azure SQL

![The DSN creation and editing screen with SQL Server authentication selected.](windows/create-dsn-ad-sql-server.png)

`Trusted_Connection=Yes` for Windows legacy SSPI-integrated authentication

![The DSN creation and editing screen with Integrated Windows authentication selected.](windows/create-dsn-win-sspi.png)

`Authentication=ActiveDirectoryMsi` for Microsoft Entra managed identity authentication

![The DSN creation and editing screen with Managed Service Identity authentication selected.](windows/create-dsn-ad-msi.png)

`Authentication=ActiveDirectoryServicePrincipal` for Microsoft Entra service principal authentication

![The DSN creation and editing screen with Microsoft Entra service principal authentication selected.](windows/create-dsn-ad-spa.png)

The seven options correspond to `Trusted_Connection=Yes` (existing legacy Windows SSPI-only integrated authentication) and `Authentication=` `ActiveDirectoryIntegrated`, `SqlPassword`, `ActiveDirectoryPassword`, `ActiveDirectoryInteractive`, `ActiveDirectoryMsi`, and `ActiveDirectoryServicePrincipal` respectively.

### SQLDriverConnect Prompt (Windows driver only)

The prompt dialog displayed by SQLDriverConnect when it requests information required to complete the connection contains four new options for Microsoft Entra authentication:

![The SQL Server Login dialog displayed by SQLDriverConnect.](windows/server-login.png)

These options correspond to the same six available in the DSN setup UI above.

### Example connection strings

> [!NOTE]
> The encryption and certificate-validation descriptions in these examples apply to ordinary remote connections without DSN or connection-attribute overrides, Windows **Force Protocol Encryption** registry settings, or internal Windows certificate-validation callbacks. They describe non-`Strict` encryption. Login-only encryption protects the login exchange, not subsequent application data.
>
> With `Encrypt=yes` and `TrustServerCertificate=no` (the default), Drivers 17 and 18 request full-session encryption and validate the server certificate. If the client sets `Encrypt=no` but the server requires full-session encryption, Driver 17 doesn't select normal certificate validation for that server-only request. Driver 18 checks the negotiated full-session encrypted state and validates the certificate unless `TrustServerCertificate=yes`. In the ordinary non-`Strict` path, `TrustServerCertificate=yes` suppresses normal validation; Windows registry-forced encryption can select validation independently of that setting, and an internal Windows callback can replace the normal validation path.

1. SQL Server Authentication - legacy syntax. Server certificate isn't validated, and encryption is used only if the server enforces it. The username/password is passed in the connection string.

   `server=Server;database=Database;UID=UserName;PWD=<password>;Encrypt=no;TrustServerCertificate=yes;`

1. SQL Authentication - new syntax. By using `Authentication=SqlPassword` and omitting encryption as shown, Drivers 17 and 18 default to requesting full-session encryption. The driver validates the server certificate with the default `TrustServerCertificate=no`. The username and password are in the connection string.

   `server=Server;database=Database;UID=UserName;PWD=<password>;Authentication=SqlPassword;`

1. Integrated Windows Authentication by using SSPI on Windows, or Kerberos by using GSSAPI on Linux and macOS (to SQL Server or SQL IaaS) - current syntax. With `Encrypt=no`, full-session encryption is used only if the server requires it. For that server-only request, Driver 17 doesn't select normal certificate validation; Driver 18 validates with the default `TrustServerCertificate=no`.

   `server=Server;database=Database;Trusted_Connection=yes;Encrypt=no;`

1. (_Windows driver only_.) Integrated Windows Authentication by using SSPI (if the target database is in SQL Server or SQL Server on Azure VMs) - new syntax. By using `Authentication=ActiveDirectoryIntegrated` and omitting encryption as shown, Drivers 17 and 18 default to requesting full-session encryption. The driver validates the server certificate with the default `TrustServerCertificate=no`.

   `server=Server;database=Database;Authentication=ActiveDirectoryIntegrated;`

1. Microsoft Entra username and password authentication (if the target database is in Azure SQL Database or Azure SQL Managed Instance). The explicit `Encrypt=yes` requests full-session encryption. The driver validates the server certificate with the default `TrustServerCertificate=no`. The username and password are in the connection string.

   > [!NOTE]
   > ActiveDirectoryPassword is deprecated. For more information, see [ActiveDirectoryPassword is deprecated](#activedirectorypassword-is-deprecated).

   `server=Server;database=Database;UID=UserName;PWD=<password>;Authentication=ActiveDirectoryPassword;Encrypt=yes;`

1. (_Windows, and Linux/macOS 17.6 and later versions, driver only_.) Integrated Windows Authentication by using ADAL or Kerberos, which involves redeeming Windows account credentials for a Microsoft Entra access token, assuming the target database is in Azure SQL. The explicit `Encrypt=yes` requests full-session encryption. The driver validates the server certificate with the default `TrustServerCertificate=no`. On Linux/macOS, a suitable Kerberos ticket needs to be available. For more information, see [Considerations for using ADFS Federated Accounts on Linux/macOS](#considerations-for-using-adfs-federated-accounts-on-linuxmacos) and [Using Integrated Authentication](linux-mac/using-integrated-authentication.md).

   `server=Server;database=Database;Authentication=ActiveDirectoryIntegrated;Encrypt=yes;`

1. (_Windows driver only_.) Microsoft Entra Interactive Authentication uses Microsoft Entra multifactor authentication technology to set up a connection. You can omit `UID` with Driver 17.8 and later versions, or set it to the user account to authenticate. When you supply `UID`, the sign-in dialog might not offer a way to select a different account. To use another account, change `UID` before connecting, or omit it with Driver 17.8 and later versions. The driver opens an Azure Authentication dialog so the user can complete any additional verification.

   `server=Server;database=Database;UID=UserName;Authentication=ActiveDirectoryInteractive;Encrypt=yes;`

   ![Windows Azure Authentication UI when using Active Directory Interactive authentication.](windows/WindowsAzureAuth.png)

1. Microsoft Entra managed identity authentication can use a system-assigned or user-assigned managed identity. For a user-assigned identity, set UID to the identity's client ID for Azure App Service or Azure Container Instance; otherwise, use its object ID. For system-assigned identity, UID isn't required.

   For system-assigned identity:

   `server=Server;database=Database;Authentication=ActiveDirectoryMsi;Encrypt=yes;`

   For user-assigned identity with object ID equals to `myObjectId`:

   `server=Server;database=Database;UID=myObjectId;Authentication=ActiveDirectoryMsi;Encrypt=yes;`

1. Microsoft Entra service principal authentication

   `server=Server;database=Database;UID=clientId;PWD=<password>;Authentication=ActiveDirectoryServicePrincipal;Encrypt=yes;`

### Remarks

- When using Microsoft Entra options with the Windows ODBC driver _prior to_ version 17.4.2, ensure that the Active Directory Authentication Library for SQL Server has been installed. When using the Linux and macOS drivers, ensure that `libcurl` has been installed. For driver version 17.2 and later, this is not an explicit dependency since it is not required for the other authentication methods or ODBC operations.

- When Microsoft Entra configuration includes conditional access policies, and the client is Windows 10 or Server 2016 or later, authentication via Integrated or username/password may fail. Conditional access policies require the use of Web Account Manager (WAM), which is supported in driver version 17.6 or later for Windows. To use WAM, create a new string value named `ADALuseWAM` in `HKLM\Software\ODBC\ODBCINST.INI\ODBC Driver 17 for SQL Server`, `HKCU\Software\ODBC\ODBC.INI\<your-user-DSN-name>`, or `HKLM\Software\ODBC\ODBC.INI\<your-system-DSN-name>` for global, user DSN, or system DSN-scoped configuration respectively, and set it to a value of 1. Note that authentication with WAM does not support running the application as a different user with `runas`. Scenarios which require Conditional Access policies are not supported for Linux or macOS.

- To connect using a SQL Server account username and password, you may now use the new `SqlPassword` option, which is recommended especially for Azure SQL since this option enables more secure connection defaults.

- To connect using a Microsoft Entra account username and password, specify `Authentication=ActiveDirectoryPassword` in the connection string and the `UID` and `PWD` keywords with the username and password, respectively.

  > [!NOTE]
  > ActiveDirectoryPassword is deprecated. For more information, see [ActiveDirectoryPassword is deprecated](#activedirectorypassword-is-deprecated).

- To connect using Windows Integrated or Microsoft Entra Integrated (Windows, and Linux/macOS 17.6+, driver only) authentication, specify `Authentication=ActiveDirectoryIntegrated` in the connection string. The driver will choose the correct authentication mode automatically. For driver versions 17.7 or earlier, `UID` and `PWD` must not be specified. Beginning with driver version 17.8, `UID` and `PWD` are ignored.

- To connect by using Microsoft Entra interactive authentication (Windows driver only), you can omit `UID` with Driver 17.8 and later versions, or set it to the user account to authenticate. The sign-in dialog might not let you change accounts when you supply `UID`. To use another account, change `UID` before connecting, or omit it with Driver 17.8 and later versions. Driver versions 17.7 and earlier require `UID` and prohibit `PWD`. Beginning with driver version 17.8, `PWD` is ignored.

- Starting with version 18.1, `Trusted_Connection=Yes` no longer uses Microsoft Entra ID federated authentication by default and uses SSPI-integrated instead. To use Microsoft Entra ID for this option, `TrustedConnection_UseAAD=Yes` should be configured.

- ODBC driver versions 17.7 and lower have a known issue with connection timeout when Microsoft Entra authentication and Force Encryption are enabled on a SQL Server instance. The SQL Server errorlog may contain error messages such as: "_Error: 33155, Severity: 20, State: 1. A disconnect event was raised when server is waiting for Federated Authentication token. This could be due to client close or server timeout expired_.". If you are using high availability solutions such Always On availability groups or failover cluster instances, the internal cluster communication for SQL Server may be affected by this behavior which can affect resource availability. In the cluster log, you may see error messages such as: `[hadrag] Connect to SQL Server ...ODBC Error: [HY000] [Microsoft][ODBC Driver 17 for SQL Server]An unknown error has occurred. Detailed error information is not available. (0)`. ODBC driver versions 17.10 and higher fix this issue and with SQL Server 2022 GDR KB5021522 /CU1 KB5022375, the latest driver which contains this fix is installed with SQL Server installation. You can verify which version of ODBC driver you have installed by referring to the ODBC Data Source Administrator.

- Starting with ODBC Driver 17.10.5 and ODBC Driver 18.3.1, managed identity (`ActiveDirectoryMsi`) authentication is supported on Azure Arc and Azure Cloud Shell.

## Authenticating with an access token

The `SQL_COPT_SS_ACCESS_TOKEN` pre-connection attribute allows the use of an access token obtained from Microsoft Entra ID for authentication instead of username and password, and also bypasses the negotiation and obtaining of an access token by the driver. To use an access token, set the `SQL_COPT_SS_ACCESS_TOKEN` connection attribute to a pointer to an `ACCESSTOKEN` structure:

```cpp
typedef struct AccessToken
{
    DWORD dataSize;
    BYTE data[];
} ACCESSTOKEN;
```

The `ACCESSTOKEN` is a variable-length structure consisting of a 4-byte _length_ followed by _length_ bytes of opaque data that form the access token. Because of how SQL Server handles access tokens, one obtained via an [OAuth 2.0](/azure/active-directory/develop/active-directory-authentication-scenarios) JSON response must be expanded so that each byte is followed by a zero padding byte, similar to a UCS-2 string containing only ASCII characters. However, the token is an opaque value and the length specified, in bytes, must NOT include any null terminator. Because of their considerable length and format constraints, this method of authentication is only available programmatically via the `SQL_COPT_SS_ACCESS_TOKEN` connection attribute.

You must keep the `ACCESSTOKEN` allocated for as long as the connection handle is allocated. Otherwise, access violations might occur. When you use the Windows ODBC Driver Manager, the token pointer is part of the connection pool key, so a different pointer selects a different pool. Keep the buffer associated with the same identity when you replace an expired token. Updating the buffer doesn't change the identity of an already authenticated connection.

> [!CAUTION]
> On Linux and macOS, unixODBC connection pooling doesn't use `SQL_COPT_SS_ACCESS_TOKEN` to distinguish identities. When you use the same connection string, a connection request with a different token can reuse a pooled connection authenticated as the previous identity. If your process connects with tokens for different identities, disable unixODBC pooling before starting it: set `Pooling=No` in the `[ODBC]` section of the effective `odbcinst.ini` file, and ensure your application and its libraries don't enable ODBC pooling. Restart existing application processes after changing the configuration. Don't rely on changing token pointers to isolate identities.

There's no corresponding DSN or connection string keyword. The connection string must not contain `UID`, `PWD`, `Authentication`, or `Trusted_Connection` keywords.

> [!NOTE]
> The ODBC Driver version 13.1 only supports this authentication on _Windows_. Subsequent versions support this authentication on all platforms.

<a name='azure-active-directory-authentication-sample-code'></a>

## Microsoft Entra authentication sample code

The following sample shows the code required to connect to SQL Server using Microsoft Entra ID with connection keywords. There's no need to change the application code itself. The connection string, or DSN if one is used, is the only modification needed to use Microsoft Entra ID for authentication:

```cpp
    ...
    SQLCHAR connString[] = "Driver={ODBC Driver 18 for SQL Server};Server={server};UID=myuser;PWD=<password>;Authentication=ActiveDirectoryInteractive;Encrypt=yes;"
    ...
    SQLDriverConnect(hDbc, NULL, connString, SQL_NTS, NULL, 0, NULL, SQL_DRIVER_NOPROMPT);
    ...
```

The following sample shows the code required to connect to SQL Server using Microsoft Entra access token authentication. In this case, it's necessary to modify application code to process the access token and set the associated connection attribute.

```cpp
    SQLCHAR connString[] = "Driver={ODBC Driver 18 for SQL Server};Server={server};Encrypt=yes;"
    SQLCHAR accessToken[] = "eyJ0eXAiOi..."; // In the format extracted from an OAuth JSON response
    ...
    DWORD dataSize = 2 * strlen(accessToken);
    ACCESSTOKEN *pAccToken = malloc(sizeof(ACCESSTOKEN) + dataSize);
    pAccToken->dataSize = dataSize;
    // Expand access token with padding bytes
    for(int i = 0, j = 0; i < dataSize; i += 2, j++) {
        pAccToken->data[i] = accessToken[j];
        pAccToken->data[i+1] = 0;
    }
    ...
    SQLSetConnectAttr(hDbc, SQL_COPT_SS_ACCESS_TOKEN, (SQLPOINTER)pAccToken, SQL_IS_POINTER);
    SQLDriverConnect(hDbc, NULL, connString, SQL_NTS, NULL, 0, NULL, SQL_DRIVER_NOPROMPT);
    ...
    free(pAccToken);
```

The following sample connection string is for use with Microsoft Entra interactive authentication. It doesn't contain PWD field as the password would be entered on the Azure Authentication screen.

```cpp
SQLCHAR connString[] = "Driver={ODBC Driver 18 for SQL Server};Server={server};UID=myuser;Authentication=ActiveDirectoryInteractive;Encrypt=yes;"
```

The following sample connection string is for use with Microsoft Entra managed identity authentication. UID is set to the object/client ID of the user identity when using a user-assigned identity.

```cpp
// For system-assigned identity,
SQLCHAR connString[] = "Driver={ODBC Driver 18 for SQL Server};Server={server};Authentication=ActiveDirectoryMsi;Encrypt=yes;"
...
// For user-assigned identity with object ID equals to myObjectId
SQLCHAR connString[] = "Driver={ODBC Driver 18 for SQL Server};Server={server};UID=myObjectId;Authentication=ActiveDirectoryMsi;Encrypt=yes;"
```

<a name='considerations-for-using-adfs-federated-accounts-on-linuxmacos'></a>

## Considerations for AD FS-federated accounts on Linux and macOS

Starting with version 17.6, the drivers for Linux and macOS support authentication with [Active Directory Federation Services (AD FS)-federated accounts](/azure/active-directory/hybrid/connect/whatis-fed) by using either username and password (`ActiveDirectoryPassword`) or Kerberos (`ActiveDirectoryIntegrated`). The integrated method has platform-specific limitations.

When authenticating with a user whose UPN suffix is different from the Kerberos realm, that is, an alternate UPN suffix is in use, it's necessary to use the Enterprise Principal option (use the `-E` option with `kinit`, and supply the principal name in the form `user@federated-domain`) when obtaining Kerberos tickets. This way, the driver can correctly determine both the federated domain and the Kerberos realm.

You can verify that a suitable Kerberos ticket is available by inspecting the output of the `klist` command. If the federated domain is the same as the Kerberos realm and UPN suffix, the principal name is of the form `user@realm`. If it's different, the principal name should be of the form `user@federated-domain@realm`.

### Linux

On SUSE 11, the default Kerberos library version of 1.6.x doesn't support the Enterprise Principal option necessary to use alternate UPN suffixes. To use alternate UPN suffixes with Microsoft Entra integrated authentication, upgrade the Kerberos library to 1.7 or newer.

On Alpine Linux, the default `libcurl` doesn't support the SPNEGO/Kerberos authentication required for Microsoft Entra integrated authentication.

### macOS

The system Kerberos library `kinit` supports Enterprise Principal with the `--enterprise` option, but also implicitly does name canonicalization, which prevents the use of alternate UPN suffixes. To use alternate UPN suffixes with Microsoft Entra integrated authentication, install a newer Kerberos library via `brew install krb5` and use its `kinit` with the `-E` option as described above.

## Related content

- [Token-based authentication support for Azure SQL Database using Microsoft Entra auth](/archive/blogs/sqlsecurity/token-based-authentication-support-for-azure-sql-db-using-azure-ad-auth)
- [Using Integrated Authentication](linux-mac/using-integrated-authentication.md)
