---
title: "Connection Options for the PHP Drivers for SQL Server"
description: "Reference for the connection options that SQLSRV accepts in the sqlsrv_connect options array and PDO_SQLSRV accepts in the DSN, with types, defaults, and which layer handles each option."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/17/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
---
# Connection options

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

This article lists the connection options for the Microsoft Drivers for PHP for SQL Server. The SQLSRV extension takes them as keys in the options array of [sqlsrv_connect](sqlsrv-connect.md). The PDO_SQLSRV extension takes them as keywords in the data source name (DSN) of [PDO::__construct](pdo-construct.md).

## Pass connection options

In these snippets, `$server`, `$database`, `$user`, and `$password` come from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process).

For SQLSRV, pass each option as a key in the options array, the second parameter of `sqlsrv_connect()`:

```php
$conn = sqlsrv_connect($server, [
    'Driver' => 'ODBC Driver 18 for SQL Server',
    'Database' => $database,
    'UID' => $user,
    'PWD' => $password,
    'Encrypt' => true,
    'LoginTimeout' => 30,
    'APP' => 'options-sample',
]);
```

For PDO_SQLSRV, write each option as a `keyword=value` pair in the DSN, separated by semicolons. Pass the user name and password as constructor parameters, because PDO_SQLSRV rejects `UID` in the DSN:

```php
$dsn = "sqlsrv:Server=$server;Database=$database"
    . ';Driver={ODBC Driver 18 for SQL Server};Encrypt=yes;LoginTimeout=30;APP=options-sample';
$pdo = new PDO($dsn, $user, $password, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]);
```

When a value can contain a semicolon, a brace, or an equal sign, escape it as described in the next section. For a complete program that reads the options back from the server, see [Check option effects](#check-option-effects).

## How the extensions process options

- **Names are case-insensitive.** `multipleactiveresultsets` and `MultipleActiveResultSets` are the same option.
- **Unknown names fail.** Each extension checks every name against its own option table before it calls the ODBC driver. SQLSRV returns `false`, and `sqlsrv_errors()` reports SQLSTATE `IMSSP`, code `-1`, and `Invalid option <name> was passed to sqlsrv_connect.` PDO_SQLSRV throws `PDOException` with `errorInfo` set to `IMSSP`, `-42`, and `An invalid keyword '<name>' was specified in the DSN string.`
- **Aliases share one setting.** Starting with version 5.14.0, `ConnectTimeout`, `FailoverPartner`, and `WorkstationID` are aliases for `LoginTimeout`, `Failover_Partner`, and `WSID`. When a connection sets an option and its alias, the last one wins.
- **Most options pass through to ODBC.** For those options, the extension appends the keyword to the ODBC connection string or sets the matching ODBC connection attribute, and the [Microsoft ODBC Driver for SQL Server](../odbc/microsoft-odbc-driver-for-sql-server.md) validates the value. A value that the ODBC driver rejects, such as `ConnectRetryCount` set to `300`, fails with SQLSTATE `08001` and an ODBC message, not with SQLSTATE `IMSSP`. The **Handled by** column in the table lists the layer.
- **Escape values that can contain special characters.** Enclose a value in braces, and double any closing brace inside it, when the value can contain a semicolon, a brace, or an equal sign. For an example, see [Connect to Microsoft SQL from PHP](connecting-to-the-server.md).

The SQLSRV option table is in [source/sqlsrv/conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/sqlsrv/conn.cpp), and the PDO_SQLSRV DSN keyword table is in [source/pdo_sqlsrv/pdo_dbh.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_dbh.cpp). The option name constants are in [source/shared/core_sqlsrv.h](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_sqlsrv.h).

## Table of connection options

In the **API** column, *Both* means that SQLSRV accepts the key in the options array and PDO_SQLSRV accepts it in the DSN.

| Key | API | Value | Default | Handled by | Description |
| --- | --- | --- | --- | --- | --- |
| `AccessToken` | Both | String | Not set. | Extension, then ODBC | The Microsoft Entra access token. Don't combine it with a user ID, a password, or `Authentication`. When connection pooling is on, version 5.13.1 and later versions append a hash of the token to `APP` so that connections for different tokens don't share a pool. If you don't set `APP`, the hash appears in the `program_name` column of `sys.dm_exec_sessions`. For more information, see [Connect using Microsoft Entra authentication](azure-active-directory.md). |
| `APP` | Both | String | Not set. | ODBC | The application name. `APP_NAME()` and the `program_name` column of `sys.dm_exec_sessions` return it. Setting `APP` replaces the token hash described in the `AccessToken` row. |
| `ApplicationIntent` | Both | `ReadOnly` or `ReadWrite` | `ReadWrite` | ODBC | Declares the workload type. `ReadOnly` allows routing to a readable secondary replica. For more information, see [Support for high availability and disaster recovery](php-driver-for-sql-server-support-for-high-availability-disaster-recovery.md). |
| `AttachDBFileName` | Both | String | Not set. | ODBC | The database file for the server to attach. |
| `Authentication` | Both | `SqlPassword`, `ActiveDirectoryIntegrated`, `ActiveDirectoryPassword` (deprecated), `ActiveDirectoryMsi`, or `ActiveDirectoryServicePrincipal` | Not set. | Extension, then ODBC | The authentication mode. For more information, see [Connect using Microsoft Entra authentication](azure-active-directory.md). |
| `BatchErrorContinue` | SQLSRV only | Boolean | `false` | Extension | Version 5.13.0 and later versions. When `true`, `sqlsrv_next_result()` reports an error in a later result of a batch through `sqlsrv_errors()` and keeps the remaining results available, instead of returning `false`. PDO_SQLSRV uses the `PDO::SQLSRV_ATTR_BATCH_ERROR_CONTINUE` attribute instead, and rejects this DSN keyword. |
| `CharacterSet` | SQLSRV only | `SQLSRV_ENC_CHAR`, `UTF-8`, or `SQLSRV_ENC_UTF8_VARCHAR` | `SQLSRV_ENC_CHAR` | Extension | The encoding for strings sent to and read from the server. Version 5.14.0 adds `SQLSRV_ENC_UTF8_VARCHAR`. PDO_SQLSRV uses the `PDO::SQLSRV_ATTR_ENCODING` attribute instead, and rejects this DSN keyword. For more information, see [How to: Send and retrieve UTF-8 data using built-in UTF-8 support](how-to-send-and-retrieve-utf-8-data-using-built-in-utf-8-support.md). |
| `ColumnEncryption` | Both | `Enabled`, `Disabled`, or an attestation protocol and URL | `Disabled` | Extension, then ODBC | Turns on Always Encrypted. An attestation protocol and URL turn on Always Encrypted with secure enclaves. For more information, see [Using Always Encrypted with secure enclaves with the PHP drivers](always-encrypted-secure-enclaves.md). |
| `ComputePool` | Both | String | Not set. | ODBC | Passed to the ODBC driver unchanged. ODBC Driver 18.7 doesn't use the keyword. Against SQL Server, `sqlsrv_connect()` fails with SQLSTATE `01S00`, `Invalid connection string attribute`. Against Azure SQL Database and Microsoft Fabric, it connects. PDO_SQLSRV connects in both cases. Don't set this option. |
| `ConnectionPooling` | Both | Boolean | `true` | Extension | On Windows, `true` takes the connection from the ODBC Driver Manager pool and `false` opens a dedicated connection. On Linux and macOS, this option has no effect. Pooling is controlled by unixODBC `odbcinst.ini`, or by `pdo_odbc.connection_pooling` when PHP loads PDO_ODBC. For more information, see [Connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md). |
| `ConnectRetryCount` | Both | Integer from 0 through 255 | `1` | ODBC | The number of times the ODBC driver tries to reconnect a broken idle connection. `0` turns off reconnection. For more information, see [Connection resiliency](php-driver-for-sql-server-support-for-high-availability-disaster-recovery.md#connection-resiliency). |
| `ConnectRetryInterval` | Both | Integer from 1 through 60 | `10` | ODBC | The number of seconds between reconnection attempts. Ignored when `ConnectRetryCount` is `0`. |
| `ConnectTimeout` | Both | Integer | 15 seconds | ODBC | Version 5.14.0 and later versions. An alias for `LoginTimeout`. |
| `Database` | Both | String | The login's default database. | ODBC | The database for the connection. A query can still reach another database by a three-part name if the login has permission. |
| `DecimalPlaces` | SQLSRV only | Integer from 0 through 4 | Not set. | Extension | The number of decimal places for fetched `money` and `smallmoney` values. Applies only when `FormatDecimals` is `true`. Other values are ignored. PDO_SQLSRV uses the `PDO::SQLSRV_ATTR_DECIMAL_PLACES` attribute. |
| `Driver` | Both | `ODBC Driver 18 for SQL Server`, `ODBC Driver 17 for SQL Server`, or `ODBC Driver 13 for SQL Server` | Not set. | Extension | The ODBC driver to load. When you omit it, the extension tries ODBC Driver 17, then 18, then 13, and uses the first one that's installed. Set it to `ODBC Driver 18 for SQL Server` so that every computer uses the same driver. |
| `Encrypt` | Both | SQLSRV: Boolean, `yes`, or `no`. PDO_SQLSRV: `yes`, `no`, `true`, `false`, `1`, `0`, `mandatory`, `optional`, or `strict`. | Depends on the ODBC driver. ODBC Driver 18 requests encryption. | Extension, then ODBC | Whether the client requests encryption. A server that forces encryption encrypts the connection either way. For each value, see [Encryption and certificate validation](encryption-certificate-validation.md). |
| `Failover_Partner` | Both | String | Not set. | ODBC | The database mirroring partner to try when the primary is unavailable. Windows only, because the ODBC driver on Linux and macOS doesn't support database mirroring. Don't combine it with `MultiSubnetFailover`. |
| `FailoverPartner` | Both | String | Not set. | ODBC | Version 5.14.0 and later versions. An alias for `Failover_Partner`. |
| `FormatDecimals` | SQLSRV only | Boolean | `false` | Extension | Adds a leading zero to fetched decimal strings when needed, and turns on `DecimalPlaces`. PDO_SQLSRV uses the `PDO::SQLSRV_ATTR_FORMAT_DECIMALS` attribute. For more information, see [Formatting decimal strings and money values](formatting-decimals-sqlsrv-driver.md). |
| `HostNameInCertificate` | Both | String | Not set. | ODBC | The host name to expect in the server certificate, when it differs from the server name you connect to. Requires ODBC Driver 18. For more information, see [Encryption and certificate validation](encryption-certificate-validation.md). |
| `KeyStoreAuthentication` | Both | `KeyVaultPassword` or `KeyVaultClientSecret` | Not set. | Extension, then ODBC | How Always Encrypted authenticates to Azure Key Vault. For more information, see [Using Azure Key Vault](using-always-encrypted-php-drivers.md#using-azure-key-vault). |
| `KeyStorePrincipalId` | Both | String | Not set. | Extension, then ODBC | A Microsoft Entra user name for `KeyVaultPassword`, or an application client ID for `KeyVaultClientSecret`. |
| `KeyStoreSecret` | Both | String | Not set. | Extension, then ODBC | The password or client secret for `KeyStorePrincipalId`. |
| `Language` | Both | A language name from `sys.syslanguages` | The login's default language. | ODBC | The language of server messages and date formats. `@@LANGUAGE` returns it. Messages from the extension and the ODBC driver stay in English or the installed ODBC driver language. |
| `LoginTimeout` | Both | Integer | 15 seconds | ODBC | The number of seconds to wait for the login, including the Transport Layer Security (TLS) handshake. For [Azure SQL Database serverless](/azure/azure-sql/database/serverless-tier-overview) with auto-pause, use at least 60 seconds and retry on error 40613. For more information, see [Auto-pause and auto-resume](/azure/azure-sql/database/serverless-tier-auto-pause-resume). |
| `MultipleActiveResultSets` | Both | Boolean | `true` | Extension, then ODBC | Allows more than one pending result set on a connection. Turn it off for Warehouse in Microsoft Fabric, which doesn't support it. For more information, see [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md). |
| `MultiSubnetFailover` | Both | Boolean, `yes`, or `no` | `false` | ODBC | Tries every IP address of the server name in parallel and uses the first one that answers. Set it for availability group listeners, failover cluster instances, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Applies only to Transmission Control Protocol (TCP) connections. Don't combine it with `Failover_Partner`. For more information, see [Support for high availability and disaster recovery](php-driver-for-sql-server-support-for-high-availability-disaster-recovery.md). |
| `Password` | Both | String | Not set. | Extension, then ODBC | Version 5.14.0 and later versions. An alias for `PWD`. |
| `PWD` | Both | String | Not set. | Extension, then ODBC | The password for SQL authentication. SQLSRV requires `UID` and `PWD` together. In PDO_SQLSRV, prefer the constructor's password parameter: a non-null constructor password, including an empty string, takes precedence over the DSN value. PDO_SQLSRV accepts `PWD` and `Password` in the DSN starting with version 5.14.0. |
| `QuotedId` | Both | Boolean | `true` | ODBC | `true` uses ISO rules for quoted identifiers, the same as `SET QUOTED_IDENTIFIER ON`. `false` uses legacy Transact-SQL rules. |
| `ReturnDatesAsStrings` | SQLSRV only | Boolean | `false` | Extension | Returns date and time columns as strings instead of PHP `DateTime` objects. PDO_SQLSRV returns strings by default, uses the `PDO::SQLSRV_ATTR_FETCHES_DATETIME_TYPE` attribute to return objects, and rejects this DSN keyword. For more information, see [How to: Retrieve date and time types as strings using the SQLSRV driver](how-to-retrieve-date-and-time-type-as-strings-using-the-sqlsrv-driver.md). |
| `Server` | PDO_SQLSRV only | String | Required. | ODBC | The server to connect to: a host name or IP address, an optional instance name or port, an availability group listener, or `(localdb)\<instance>`. For example, `Server=tcp:sqlhost.contoso.com,1433`. SQLSRV takes the server as the first parameter of `sqlsrv_connect()` instead. |
| `TraceFile` | Both | String | Not set. | ODBC | The path for ODBC trace output. For more information, see [Logging activity](logging-activity.md#odbc-driver-tracing). |
| `TraceOn` | Both | Boolean | `false` | ODBC | Turns on ODBC tracing for the connection. |
| `TransactionIsolation` | Both | SQLSRV: `SQLSRV_TXN_READ_UNCOMMITTED`, `SQLSRV_TXN_READ_COMMITTED`, `SQLSRV_TXN_REPEATABLE_READ`, `SQLSRV_TXN_SNAPSHOT`, or `SQLSRV_TXN_SERIALIZABLE`. PDO_SQLSRV: the matching `PDO::SQLSRV_TXN_*` constant value. | Read committed | Extension, then ODBC | The transaction isolation level for the connection. For more information, see [SET TRANSACTION ISOLATION LEVEL](../../t-sql/statements/set-transaction-isolation-level-transact-sql.md). |
| `TransparentNetworkIPResolution` | Both | `Enabled` or `Disabled` | `Enabled` | ODBC | Legacy fallback across multiple IP addresses. It has no effect when `MultiSubnetFailover` is set. For more information, see [Using Transparent Network IP Resolution](../odbc/using-transparent-network-ip-resolution.md). |
| `TrustServerCertificate` | Both | Boolean, `yes`, or `no` | `false` | ODBC | `true` skips server certificate validation, so the client accepts any certificate, including one from an adversary-in-the-middle. Under `Encrypt=strict`, ODBC ignores it. For more information, see [Validate the server certificate](encryption-certificate-validation.md#validate-the-server-certificate). |
| `UID` | SQLSRV only | String | Not set. | Extension, then ODBC | The user name for SQL authentication. PDO_SQLSRV takes the user name from the constructor's user name parameter and rejects `UID` in the DSN. |
| `WorkstationID` | Both | String | Not set. | ODBC | Version 5.14.0 and later versions. An alias for `WSID`. |
| `WSID` | Both | String | The client computer name. | ODBC | The workstation name. `HOST_NAME()` and the `host_name` column of `sys.dm_exec_sessions` return it. |

`Scrollable` isn't a connection option. Pass it to `sqlsrv_query()` or `sqlsrv_prepare()`. For more information, see [Cursor types (SQLSRV driver)](cursor-types-sqlsrv-driver.md).

For the ODBC keywords behind the options that pass through, see [DSN and connection string keywords and attributes](../odbc/dsn-connection-string-attribute.md).

## Check option effects

Each program sets four options when it connects: `APP`, `WorkstationID`, `Language`, and `TransactionIsolation`. It then reads the session settings back from the server, so the output shows the values that the program sets. Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Run each program with `php -d zend.exception_ignore_args=1` so exception traces omit credentials.

For a test run, set the variables in the shell that runs PHP. Replace the placeholders. The password prompt keeps the value out of your shell history.

# [Bash](#tab/bash)

```bash
export SQL_SERVER='<server>'
export SQL_DATABASE='<database>'
export SQL_USER='<user_id>'
read -rsp 'Password: ' SQL_PASSWORD && export SQL_PASSWORD && echo
```

# [PowerShell](#tab/powershell)

```powershell
$env:SQL_SERVER = '<server>'
$env:SQL_DATABASE = '<database>'
$env:SQL_USER = '<user_id>'
$env:SQL_PASSWORD = [Net.NetworkCredential]::new('', (Read-Host 'Password' -AsSecureString)).Password
```

---

### SQLSRV options example

Save this program as `options-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 options-sqlsrv.php`.

```php
<?php
$config = [];
foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
$escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';
$conn = sqlsrv_connect($config['SQL_SERVER'], [
    'Driver' => 'ODBC Driver 18 for SQL Server',
    'Database' => $escape($config['SQL_DATABASE']),
    'UID' => $escape($config['SQL_USER']),
    'PWD' => $escape($config['SQL_PASSWORD']),
    'Encrypt' => true,
    'LoginTimeout' => 30,
    'CharacterSet' => 'UTF-8',
    'APP' => 'options-sample',
    'WorkstationID' => 'build-agent-07',
    'Language' => 'British',
    'TransactionIsolation' => SQLSRV_TXN_REPEATABLE_READ,
]);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$stmt = null;
try {
    $stmt = sqlsrv_query(
        $conn,
        'SELECT APP_NAME() AS app, HOST_NAME() AS host, @@LANGUAGE AS lang, transaction_isolation_level AS iso
         FROM sys.dm_exec_sessions WHERE session_id = @@SPID'
    );
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    $row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
    if (!is_array($row)) {
        throw new RuntimeException('The session query returned no row.');
    }
    printf("%s | %s | %s | %d\n", $row['app'], $row['host'], $row['lang'], $row['iso']);
} finally {
    if (is_resource($stmt)) {
        sqlsrv_free_stmt($stmt);
    }
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV options example

Save this program as `options-pdo.php`. Run `php -d zend.exception_ignore_args=1 options-pdo.php`.

```php
<?php
$config = [];
foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
$escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';
$dsn = 'sqlsrv:Server=' . $config['SQL_SERVER']
    . ';Database=' . $escape($config['SQL_DATABASE'])
    . ';Driver={ODBC Driver 18 for SQL Server};Encrypt=yes;LoginTimeout=30'
    . ';APP=options-sample;WorkstationID=build-agent-07;Language=British'
    . ';TransactionIsolation=' . PDO::SQLSRV_TXN_REPEATABLE_READ;
$pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']), [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]);

$row = $pdo->query(
    'SELECT APP_NAME() AS app, HOST_NAME() AS host, @@LANGUAGE AS lang, transaction_isolation_level AS iso
     FROM sys.dm_exec_sessions WHERE session_id = @@SPID'
)->fetch(PDO::FETCH_ASSOC);
if (!is_array($row)) {
    throw new RuntimeException('The session query returned no row.');
}
printf("%s | %s | %s | %d\n", $row['app'], $row['host'], $row['lang'], $row['iso']);
```

Both programs print:

```output
options-sample | build-agent-07 | British | 3
```

| Value | Server source | Option |
| --- | --- | --- |
| `options-sample` | `APP_NAME()` | `APP` |
| `build-agent-07` | `HOST_NAME()` | `WorkstationID` |
| `British` | `@@LANGUAGE` | `Language` |
| `3` | `transaction_isolation_level`, where `3` is repeatable read | `TransactionIsolation` |

Reading `sys.dm_exec_sessions` for your own session needs no extra permission.

## Troubleshoot connection options

| Symptom | Cause and fix |
| --- | --- |
| SQLSRV `IMSSP` code `-1`, `Invalid option <name> was passed to sqlsrv_connect.` | The key isn't in the SQLSRV option table. Check the spelling, and check whether the option is PDO_SQLSRV only or a statement option such as `Scrollable`. |
| PDO_SQLSRV `IMSSP` code `-42`, `An invalid keyword '<name>' was specified in the DSN string.` | The keyword isn't in the PDO_SQLSRV DSN table. `UID`, `CharacterSet`, `BatchErrorContinue`, `ReturnDatesAsStrings`, `FormatDecimals`, and `DecimalPlaces` aren't DSN keywords. Use the constructor's user name parameter or the matching `PDO::SQLSRV_ATTR_*` attribute. |
| `08001`, `Invalid value specified for connection string attribute '<name>'` | The ODBC driver rejected the value. Check the range in the table, for example `ConnectRetryCount` from 0 through 255. |
| `01S00`, `Invalid connection string attribute` from `sqlsrv_connect()` | The ODBC driver doesn't use a passed-through keyword, such as `ComputePool` with ODBC Driver 18.7 against SQL Server. Remove it. |
| A connection behaves differently on two computers | The extension picked a different ODBC driver because `Driver` wasn't set. Set `Driver` to `ODBC Driver 18 for SQL Server`. |
| `IMSSP` code `-131` (SQLSRV) or `-107` (PDO_SQLSRV) connecting to Warehouse in Microsoft Fabric | MARS is on. Set `MultipleActiveResultSets` to `false`. |

## Related content

- [Connect to Microsoft SQL from PHP](connecting-to-the-server.md)
- [Encryption and certificate validation](encryption-certificate-validation.md)
- [Connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md)
- [Handling errors and warnings](handling-errors-and-warnings.md)
- [DSN and connection string keywords and attributes](../odbc/dsn-connection-string-attribute.md)