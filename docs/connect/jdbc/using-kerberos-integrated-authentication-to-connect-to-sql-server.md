---
title: Using Kerberos integrated authentication to connect to SQL Server
description: Learn how to configure Kerberos integrated authentication to connect to SQL Server on Windows, Linux, and macOS.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, machavan, sunilbs
ms.date: 11/27/2026
ms.service: sql
ms.subservice: connectivity
ms.custom: linux-related-content
ms.topic: how-to
ai-usage: ai-assisted
---

# Using Kerberos integrated authentication to connect to SQL Server

[!INCLUDE[Driver_JDBC_Download](../../includes/driver_jdbc_download.md)]

Beginning in [!INCLUDE[jdbc-40](../../includes/jdbc-40-md.md)], an application can use the **authenticationScheme** connection property to indicate that it wants to connect to a database using type 4 Kerberos integrated authentication. For more information on connection properties, see [Setting the Connection Properties](../../connect/jdbc/setting-the-connection-properties.md). For more information on Kerberos, see [Microsoft Kerberos](/windows/win32/secauthn/microsoft-kerberos).

When using integrated authentication with the Java **Krb5LoginModule**, you can configure the module using [Class Krb5LoginModule](https://docs.oracle.com/javase/8/docs/jre/api/security/jaas/spec/com/sun/security/auth/module/Krb5LoginModule.html).

The [!INCLUDE[jdbcNoVersion](../../includes/jdbcnoversion_md.md)] sets the following properties for IBM Java VMs:

- **useDefaultCcache = true**
- **moduleBanner = false**

The [!INCLUDE[jdbcNoVersion](../../includes/jdbcnoversion_md.md)] sets the following properties for all other Java VMs:

- **useTicketCache = true**
- **doNotPrompt = true**

## Remarks

Prior to [!INCLUDE[jdbc-40](../../includes/jdbc-40-md.md)], applications could specify integrated authentication (using Kerberos or NTLM, depending on which is available) by using the **integratedSecurity** connection property and by referencing **mssql-jdbc_auth-\<version>-\<arch>.dll**, as described in [Building the connection URL](../../connect/jdbc/building-the-connection-url.md).

Beginning in [!INCLUDE[jdbc-40](../../includes/jdbc-40-md.md)], an application can use the **authenticationScheme** connection property to indicate that it wants to connect to a database using Kerberos integrated authentication using the pure Java Kerberos implementation:

- If you want integrated authentication using **Krb5LoginModule**, you must still specify the **integratedSecurity=true** connection property. You would then also specify the **authenticationScheme=JavaKerberos** connection property.

- To continue using integrated authentication with **mssql-jdbc_auth-\<version>-\<arch>.dll**, just specify **integratedSecurity=true** connection property (and optionally **authenticationScheme=NativeAuthentication**).

- If you specify **authenticationScheme=JavaKerberos** but don't also specify **integratedSecurity=true**, the driver will ignore the **authenticationScheme** connection property and it will expect to find user name and password credentials in the connection string.

When using a datasource to create connections, you can programmatically set the authentication scheme using **setAuthenticationScheme** and (optionally) set the SPN for Kerberos connections using **setServerSpn**.

A new logger has been added to support Kerberos authentication: com.microsoft.sqlserver.jdbc.internals.KerbAuthentication. For more information, see [Tracing driver operation](../../connect/jdbc/tracing-driver-operation.md).

The following guidelines will help you to configure Kerberos:

1. Set **AllowTgtSessionKey** to 1 in the registry for Windows. For more information, see [Kerberos protocol registry entries and KDC configuration keys in Windows Server 2003](https://support.microsoft.com/kb/837361).
2. Make sure that the Kerberos configuration (krb5.conf in UNIX environments), points to the correct realm and KDC for your environment.
3. Initialize the TGT cache by using kinit or logging into the domain.
4. When an application that uses **authenticationScheme=JavaKerberos** runs on the Windows Vista or Windows 7 operating systems, you should use a standard user account. However if you run the application under an administrator's account, the application must run with administrator privileges.

> [!NOTE]  
> The serverSpn connection attribute is only supported by Microsoft JDBC Drivers 4.2 and higher.

## Service principal names

A service principal name (SPN) is the name by which a client uniquely identifies an instance of a service.

You can specify the SPN using the **serverSpn** connection property, or let the driver build it for you (the default). This property is in the form of: "MSSQLSvc/fqdn:port\@REALM" where fqdn is the fully qualified domain name, port is the port number, and REALM is the Kerberos realm of the SQL Server in upper-case letters. The realm portion of this property is optional if your Kerberos configuration's default realm is the same realm as the Server and isn't included by default. If you want to support a cross-realm authentication scenario where the default realm in the Kerberos configuration is different than the realm of the Server, then you must set the SPN with the serverSpn property.

For example, your SPN might look like: `MSSQLSvc/some-server.zzz.corp.contoso.com:1433@ZZZZ.CORP.CONTOSO.COM`

For more information about service principal names (SPNs), see:

- [Register a Service Principal Name for Kerberos Connections](../../database-engine/configure-windows/register-a-service-principal-name-for-kerberos-connections.md)

- [Using Kerberos with SQL Server](/archive/blogs/sql_protocols/using-kerberos-with-sql-server)

> [!NOTE]  
> Before 6.2 release of JDBC driver, for proper use of Cross Realm Kerberos, you would need to explicitly set the **serverSpn**.
>
> As of the 6.2 release, the driver will be able to build the **serverSpn** by default, even when using Cross Realm Kerberos. Although one can use **serverSpn** explicitly too.

## Kerberos JAAS configuration change in 13.2

> [!IMPORTANT]
> **Breaking change in 13.2.0:** The driver no longer installs a JVM-wide Java Authentication and Authorization Service (JAAS) configuration override during Kerberos authentication initialization. This change preserves application-managed JAAS settings and avoids interference with other JAAS-based libraries or application servers.

If your application uses `integratedSecurity=true;authenticationScheme=JavaKerberos` and previously relied on the driver's implicit JAAS fallback, upgrading to 13.2.0 can cause authentication to fail. When the driver needs to perform a JAAS authentication and the JVM configuration doesn't provide a usable `SQLJDBCDriver` entry, you might see an error containing:

```text
Kerberos Login failed: Integrated authentication failed ...
javax.security.auth.login.LoginException: No LoginModules configured for SQLJDBCDriver
```

The default value of `useDefaultJaasConfig` remains `false`. An existing Kerberos ticket alone doesn't supply the missing JAAS authentication module configuration.

Choose one of the following mitigations:

- **Use application-managed JAAS configuration.** Define a nonempty `SQLJDBCDriver` entry in your JAAS authentication configuration, as shown in [Create a login module configuration file](#creating-a-login-module-configuration-file). Load the file with `-Djava.security.auth.login.config=SQLJDBCDriver.conf`, as shown in [Enable the configuration files](#enabling-the-domain-configuration-file-and-the-login-module-configuration-file). Keep `useDefaultJaasConfig=false`. If your entry has a different name, set `jaasConfigurationName` to that name. If your application server manages JAAS programmatically, configure the entry through that server instead.

- **Use the driver's built-in JAAS configuration.** Set `useDefaultJaasConfig=true` and leave `jaasConfigurationName` at its default value, `SQLJDBCDriver`. This setting selects the driver's built-in authentication module configuration for the connection without replacing the JVM-wide JAAS configuration. For example:

   ```text
   jdbc:sqlserver://server.contoso.com:14481;encrypt=true;integratedSecurity=true;authenticationScheme=JavaKerberos;useDefaultJaasConfig=true
   ```

   The built-in configuration uses `useTicketCache=true` on non-IBM JVMs and includes `useDefaultCcache=true` on IBM JVMs. You still need valid Kerberos credentials and the appropriate realm, KDC, and service principal name configuration.

For more information, see [useDefaultJaasConfig](setting-the-connection-properties.md#usedefaultjaasconfig) and [jaasConfigurationName](setting-the-connection-properties.md#jaasconfigurationname).

## Creating a login module configuration file

To use application-managed JAAS configuration, specify a login module configuration file or provide the entry through your application's JAAS configuration provider. The file must follow this format:

```java
<name> {  
    <LoginModule> <flag> <LoginModule options>;  
    <optional_additional_LoginModules, flags_and_options>;  
};  
```

A login configuration file consists of one or more entries, each specifying which underlying authentication technology should be used for a particular application or applications. For example,

```java
SQLJDBCDriver {  
   com.sun.security.auth.module.Krb5LoginModule required useTicketCache=true;  
};  
```

Each login module configuration file entry consists of a name followed by one or more LoginModule-specific entries. Each LoginModule-specific entry is terminated by a semicolon and the entire group of LoginModule-specific entries is enclosed in braces. Each configuration file entry is terminated by a semicolon.

In addition to allowing the driver to acquire Kerberos credentials using the settings specified in the login module configuration file, the driver can use existing credentials. This method can be useful when your application needs to create connections using more than one user's credentials.

The driver will attempt to use existing credentials if they're available, before attempting to log in using the specified login module. Thus, when using the `Subject.doAs` method for executing code under a specific context, a connection will be created with the credentials passed to the `Subject.doAs` call.

For more information, see [JAAS Login Configuration File](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jgss/tutorials/LoginConfigFile.html) and [Class Krb5LoginModule](https://docs.oracle.com/javase/8/docs/jre/api/security/jaas/spec/com/sun/security/auth/module/Krb5LoginModule.html).

Beginning in Microsoft JDBC Driver 6.2, the entry name of the login module configuration can be passed using the connection property `jaasConfigurationName`. This method allows each connection to have its own login configuration or use a name other than `SQLJDBCDriver`.

## Creating a Kerberos configuration file

For more information about Kerberos configuration files, see [Kerberos Requirements](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jgss/tutorials/KerberosReq.html).

This sample is a domain configuration file, where `YYYY` and `ZZZZ` are the domain names.

```ini
[libdefaults]  
default_realm = YYYY.CORP.CONTOSO.COM  
dns_lookup_realm = false  
dns_lookup_kdc = true  
ticket_lifetime = 24h  
forwardable = yes  

[domain_realm]  
.yyyy.corp.contoso.com = YYYY.CORP.CONTOSO.COM  
.zzzz.corp.contoso.com = ZZZZ.CORP.CONTOSO.COM  

[realms]  
        YYYY.CORP.CONTOSO.COM = {  
  kdc = krbtgt/YYYY.CORP. CONTOSO.COM @ YYYY.CORP. CONTOSO.COM  
  default_domain = YYYY.CORP. CONTOSO.COM  
}  

        ZZZZ.CORP. CONTOSO.COM = {  
  kdc = krbtgt/ZZZZ.CORP. CONTOSO.COM @ ZZZZ.CORP. CONTOSO.COM  
  default_domain = ZZZZ.CORP. CONTOSO.COM  
}  

```

## Enabling the domain configuration file and the login module configuration file

You can enable a domain configuration file with -Djava.security.krb5.conf. You can enable a login module configuration file with **-Djava.security.auth.login.config**.

> [!IMPORTANT]
> Starting with Microsoft JDBC Driver 13.6, the `java.security.auth.login.config` system property must specify a filesystem path or `file:` URI. Relative paths, absolute paths, mounted or mapped drives, and UNC paths are supported. The driver rejects non-file URLs, including `http:`, `https:`, `ldap:`, `jar:`, and `rmi:` URLs. To bypass the JVM-wide JAAS configuration and use the driver's default configuration, set the `useDefaultJaasConfig` connection property to `true`.

For example, the following command can be used to start the application:

```bash
Java.exe -Djava.security.auth.login.config=SQLJDBCDriver.conf -Djava.security.krb5.conf=krb5.ini <APPLICATION_NAME>  

```

## Verifying that SQL Server can be accessed via Kerberos

Run the following query in SQL Server Management Studio:

```sql
select auth_scheme from sys.dm_exec_connections where session_id=@@spid
```

Make sure that you have the necessary permission to run this query.

## Constrained delegation

Beginning in Microsoft JDBC Driver 6.2, the driver supports Kerberos Constrained Delegation. The delegated credential can be passed in as org.ietf.jgss.GSSCredential object, these credentials are used by driver to establish connection.

```java
Properties driverProperties = new Properties();
GSSCredential impersonatedUserCredential = [userCredential]
driverProperties.setProperty("integratedSecurity", "true");
driverProperties.setProperty("authenticationScheme", "JavaKerberos");
driverProperties.put("gsscredential", impersonatedUserCredential);
Connection conn = DriverManager.getConnection(CONNECTION_URI, driverProperties);
```

## Kerberos connection using principal name, password, and realm

Beginning in Microsoft JDBC Driver 6.2, the driver can establish a Kerberos connection using the Principal Name and Password passed in the connection string.

```java
jdbc:sqlserver://servername=server_name;encrypt=true;integratedSecurity=true;authenticationScheme=JavaKerberos;userName=user@REALM;password=<password>
```

The username property doesn't require a REALM if the user belongs to the default_realm set in krb5.conf file. When `userName` and `password` are set along with `integratedSecurity=true;` and the `authenticationScheme=JavaKerberos;` property, the connection is established with a value of userName as the Kerberos Principal along with the password supplied.

Beginning in Microsoft JDBC Driver 9.4, the user can specify the realm for Kerberos authentication in the connection string.

```java
jdbc:sqlserver://servername=server_name;encrypt=true;integratedSecurity=true;authenticationScheme=JavaKerberos;userName=user;password=<password>;realm=REALM
```

## Using Kerberos authentication from Unix Machines on the same domain

This guide assumes you already have a working Kerberos setup. Run the following code on a Windows machine with working Kerberos authentication to verify the connection. The code prints "Authentication Scheme: KERBEROS" to the console if successful. The sample explicitly uses the driver's built-in JAAS configuration. You still need valid Kerberos credentials and the appropriate realm, KDC, and service principal name configuration. You can run the same code on Linux to verify successful connections.

```java
SQLServerDataSource ds = new SQLServerDataSource();
ds.setServerName("<server>");
ds.setPortNumber(1433); // change if necessary
ds.setIntegratedSecurity(true);
ds.setAuthenticationScheme("JavaKerberos");
ds.setUseDefaultJaasConfig(true);
ds.setDatabaseName("<database>");

try (Connection c = ds.getConnection(); Statement s = c.createStatement();
        ResultSet rs = s.executeQuery("select auth_scheme from sys.dm_exec_connections where session_id=@@spid")) {
    while (rs.next()) {
        System.out.println("Authentication Scheme: " + rs.getString(1));
    }
}
```

1. Domain-join the client machine to the same domain as the server.
2. (Optional) Set the default Kerberos ticket location. This step is most conveniently done by setting the `KRB5CCNAME` environment variable.
3. Get the Kerberos ticket, either by generating a new one or placing an existing one in the default Kerberos ticket location. To generate a ticket, use a terminal and initialize the ticket via `kinit USER@DOMAIN.AD` where "USER" and "DOMAIN.AD" is the principal and domain respectively. For example: `kinit SQL_SERVER_USER03@EXAMPLE.COM`. The ticket will be generated in the default ticket location or in the `KRB5CCNAME` path if set.
4. The terminal will prompt for a password, enter the password.
5. Verify the credentials in the ticket via `klist` and confirm the credentials are the ones you intend to use for authentication.
6. Run the above sample code and confirm that Kerberos Authentication was successful.

## Native platform GSS integration

Native platform GSS integration allows Java applications to use the native GSS-API rather than the cryptographic mechanisms of the JDK implementation of the GSS-API. For example, the following sample code demonstrates how to enable use of the native GSS-API within the driver:

```java
GSSCredential credential = GSSManager.getInstance().createCredential(null, GSSCredential.DEFAULT_LIFETIME, new Oid("1.2.840.113554.1.2.2"), GSSCredential.INITIATE_ONLY);

SQLServerDataSource ds = new SQLServerDataSource();
ds.setURL("jdbc:sqlserver://<server>;databaseName=<database>;integratedSecurity=true;authenticationScheme=JavaKerberos;");
ds.setGSSCredentials(credential);
ds.getConnection();

try (Connection conn = ds.getConnection()) {
    ResultSet rs = conn.executeQuery("select auth_scheme from sys.dm_exec_connections where session_id=@@spid")) {
    while (rs.next()) {
        System.out.println("Authentication Scheme: " + rs.getString(1));
    }
}
```

In addition, the following JVM arguments are also required:

```bash
-Dsun.security.jgss.native=true
-Djavax.security.auth.useSubjectCredsOnly=false
```

You may also optionally provide the path to the native GSS library.

```bash
-Dsun.security.jgss.lib=path/to/native/gss/library // This is optional
```

For more information on JVM arguments, see the official Java documentation.

## Extended Protection with Kerberos

You can also enable Extended Protection for Kerberos when using the JDBC driver. The one restriction being that for the JDBC driver, when using Extended Protection, Force Encryption must not be enabled.

For more information on how to enable Extended Protection, see:


- [Connect to the Database Engine Using Extended Protection](../../database-engine/configure-windows/connect-to-the-database-engine-using-extended-protection.md)

For more information on connecting with encryption, see:

- [Connecting with encryption](connecting-with-ssl-encryption.md)

## Related content

- [Connecting to SQL Server with the JDBC driver](connecting-to-sql-server-with-the-jdbc-driver.md)
