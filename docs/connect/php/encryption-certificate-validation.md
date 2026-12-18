---
title: "Encryption and Certificate Validation with the PHP Drivers for SQL Server"
description: "Encrypt PHP connections to Microsoft SQL with SQLSRV or PDO_SQLSRV, validate the server certificate, choose strict encryption, and troubleshoot TLS failures."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "encryption, PHP driver connections"
  - "TrustServerCertificate, PHP driver"
  - "HostNameInCertificate, PHP driver"
---
# Encryption and certificate validation from PHP

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

Encrypt the network connection between your PHP application and Microsoft SQL, and validate the certificate the server presents. Encryption without certificate validation protects against passive capture but not against an adversary-in-the-middle who presents their own certificate. Validation proves that the endpoint is the server you meant to reach.

Configure encryption for every connection that carries credentials, query text, or results across a network you don't fully control. If you get it wrong, the connection can succeed with no encryption, or with encryption to an impostor, and the application gives no sign of it. The examples in this article check the result on the server instead of trusting the settings.

The SQLSRV and PDO_SQLSRV extensions accept the same option names but parse `Encrypt` differently. Read the section for your API before you copy a value from the other.

## Quick reference

Use these settings for most applications:

| Setting | SQLSRV options array | PDO_SQLSRV DSN |
| --- | --- | --- |
| ODBC driver | `'Driver' => 'ODBC Driver 18 for SQL Server'` | `Driver={ODBC Driver 18 for SQL Server}` |
| Encryption | `'Encrypt' => true` | `Encrypt=yes`, or `Encrypt=strict` when the target supports TDS 8.0 |
| Certificate validation | `'TrustServerCertificate' => false` | `TrustServerCertificate=no` |
| Certificate name, only when `Server` isn't a name in the certificate | `'HostNameInCertificate' => '<name>'` | `HostNameInCertificate=<name>` |

Key facts:

- The SQLSRV extension doesn't support strict encryption. It converts `'Encrypt' => 'strict'` to an unencrypted request without an error.
- When you omit `Driver`, the extensions use ODBC Driver 17 if it's installed, and ODBC Driver 17 doesn't encrypt SQL authentication or Windows authentication connections by default.
- A certificate error means the client doesn't trust the server's certificate or the name doesn't match. Fix the trust store or the name. Setting `TrustServerCertificate` to true hides the error and turns off the protection.
- To confirm encryption, query `encrypt_option` in `sys.dm_exec_connections`, as the examples in this article do.

Terms used in this article:

- *Transport Layer Security (TLS)*: the protocol that encrypts the network connection.
- *Certificate validation*: the client checks that the server's certificate chains to a trusted certificate authority (CA) and contains the server's name.
- *Tabular Data Stream (TDS)*: the protocol that SQL clients and servers use. *Strict encryption* uses TDS 8.0, which starts TLS before any TDS traffic.

## Choose an encryption mode

The Microsoft ODBC Driver for SQL Server negotiates encryption. The PHP extensions convert your option to an ODBC `Encrypt` value and pass it on.

| Mode | ODBC behavior | SQLSRV value | PDO_SQLSRV value |
| --- | --- | --- | --- |
| Encrypt and validate the certificate | TLS during login, then TDS 7.4 over the encrypted channel. The driver validates the certificate chain and host name unless `TrustServerCertificate` is set. | `'Encrypt' => true`, `1`, or `'yes'`. | `Encrypt=true`, `Encrypt=1`, `Encrypt=yes`, or `Encrypt=mandatory`. |
| Strict encryption | TDS 8.0. TLS starts before any TDS traffic, the driver always validates the certificate, and it ignores `TrustServerCertificate`. Requires PDO_SQLSRV 5.10.0 or a later version, ODBC Driver 18, and a target that supports TDS 8.0. | Not available. For more information, see the following caution. | `Encrypt=strict`. |
| No client request | The server can still require encryption. When the server forces encryption, ODBC Driver 18 encrypts the connection and validates the certificate, even with `Encrypt=no`, unless `TrustServerCertificate` is set. | `'Encrypt' => false`, `0`, or `'no'`. | `Encrypt=false`, `Encrypt=0`, `Encrypt=no`, or `Encrypt=optional`. |

> [!CAUTION]
> The SQLSRV extension converts any `Encrypt` value other than `true`, `1`, or `yes` to `Encrypt=no`. `'Encrypt' => 'strict'` and `'Encrypt' => 'mandatory'` don't raise an error. They request an unencrypted TDS 7.4 connection. Unless the server forces encryption, the connection isn't encrypted and certificate validation doesn't run. Use `'Encrypt' => true` with SQLSRV, and use PDO_SQLSRV when you need strict encryption.

The extensions differ because they use different conversion functions in version 5.14.0:

- SQLSRV converts the value to a lowercase string and sends `Encrypt={yes}` only for `true`, `1`, or `yes`. It sends `Encrypt={no}` for everything else. PHP converts the Boolean `true` to `"1"` and `false` to an empty string. For more information, see `bool_conn_str_func` in [source/sqlsrv/conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/sqlsrv/conn.cpp).
- PDO_SQLSRV trims trailing white space, lowercases the value, maps `true`, `1`, and `yes` to `yes`, maps `false`, `0`, and `no` to `no`, and passes any other value through to ODBC. ODBC then accepts `mandatory`, `optional`, and `strict`, or rejects the value. Versions before 5.10.0 accept only Boolean values for `Encrypt`. For more information, see `pdo_encrypt_set_func` in [source/pdo_sqlsrv/pdo_dbh.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_dbh.cpp).

### Pin the ODBC driver version

The default depends on the ODBC driver, and the PHP extensions don't always pick the newest one:

- ODBC Driver 18 defaults to `Encrypt=yes`.
- ODBC Driver 17 defaults to `Encrypt=no`, unless the connection supplies a nonempty `Authentication` value or an access token.
- When you omit the `Driver` option, the PHP extensions try ODBC Driver 17 first, then 18, then 13. On a computer with both 17 and 18 installed, the connection uses 17. For more information, see the driver search in [source/shared/core_conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_conn.cpp).

Set `Driver` to `ODBC Driver 18 for SQL Server` and set `Encrypt` explicitly. Don't rely on either default. For the ODBC rules, see [Encrypt](../odbc/dsn-connection-string-attribute.md#encrypt) in the ODBC keyword reference.

## Validate the server certificate

When encryption is on and `TrustServerCertificate` is false, the ODBC driver checks two things:

- The certificate chains to a root that the client trusts.
- A name in the certificate matches the expected host name. By default, that name comes from `Server`. Set `HostNameInCertificate` when you connect by an IP address, an alias, a tunnel, or a load balancer whose name isn't in the certificate.

The TLS library on the client performs the chain check against the operating system's trust store:

| Client OS | TLS library | Trust store |
| --- | --- | --- |
| Windows | Schannel | Windows certificate store for the account that runs PHP. |
| Linux | OpenSSL | The distribution's CA bundle, for example under `/etc/ssl/certs`. |
| macOS | OpenSSL, installed as a dependency of the ODBC driver | The CA bundle configured for that OpenSSL installation. |

On Linux and macOS, OpenSSL also reads a CA bundle path from the `SSL_CERT_FILE` environment variable of the PHP process. Use it to trust a private CA for one worker without changing the system store.

For Azure and Fabric targets, connect with the host name from the connection string the service provides. For SQL Server, have the server administrator install a certificate whose subject alternative name covers the host name your clients use. For more information, see [Configure SQL Server Database Engine for encrypting connections](../../database-engine/configure-windows/configure-sql-server-encryption.md). Don't change the server's certificate configuration just to run a sample.

Use the Domain Name System (DNS) name in the certificate as the server name. In tests against SQL Server 2025 with ODBC Driver 18.7 on Linux and macOS, a certificate with an IP address subject alternative name didn't match `Server=<ip-address>`, and the connection failed with `subject name does not match host name`. Setting `HostNameInCertificate` to the certificate's DNS name fixed it.

> [!CAUTION]
> `TrustServerCertificate=true` turns off certificate validation. The traffic is encrypted, but the client accepts any certificate, including one from an adversary-in-the-middle. Use it only for a short local test against a server you control. Fix the trust store or `HostNameInCertificate` instead. Under `Encrypt=strict`, ODBC ignores `TrustServerCertificate`.

### Certificate pinning isn't available

ODBC Driver 18 accepts the `ServerCertificate` keyword that pins the server's certificate under strict encryption. Neither PHP extension lists it in version 5.14.0:

- SQLSRV returns error `-1`, `Invalid option ServerCertificate was passed to sqlsrv_connect.`
- PDO_SQLSRV throws `SQLSTATE[IMSSP]` with error `-42`, `An invalid keyword 'ServerCertificate' was specified in the DSN string.`

Use a trusted certificate and host-name validation instead.

## Encryption options

| Purpose | SQLSRV | PDO_SQLSRV | Owner |
| --- | --- | --- | --- |
| Select ODBC Driver 18 | `'Driver' => 'ODBC Driver 18 for SQL Server'` | `Driver={ODBC Driver 18 for SQL Server}` in the DSN | PHP extension selects the driver. |
| Encrypt and validate | `'Encrypt' => true` | `Encrypt=yes` or `Encrypt=mandatory` | Extension parses, ODBC negotiates. |
| Strict encryption, TDS 8.0 | Not supported. Any other value becomes `no`. | `Encrypt=strict` | ODBC and the SQL target. |
| Skip certificate validation | `'TrustServerCertificate' => true`. Avoid. | `TrustServerCertificate=yes`. Avoid. Ignored under `strict`. | ODBC. |
| Expected certificate name | `'HostNameInCertificate' => '<name>'` | `HostNameInCertificate=<name>` in the DSN | ODBC Driver 18. Passed through by the extension. |
| Certificate pinning | Not supported. Error `-1`. | Not supported. Error `-42`. | Extension rejects the key. |
| Login timeout | `'LoginTimeout' => 30` | `LoginTimeout=30` in the DSN | ODBC. Covers the TLS handshake. |

The SQLSRV option table is in [source/sqlsrv/conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/sqlsrv/conn.cpp), and the PDO_SQLSRV DSN keyword table is in [source/pdo_sqlsrv/pdo_dbh.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_dbh.cpp). For other connection keywords, see [Connection options](connection-options.md).

## Check target support

| Target | Server-side encryption | Strict encryption (TDS 8.0) | Notes |
| --- | --- | --- | --- |
| SQL Server | Depends on the instance's **Force Encryption** and **Force Strict Encryption** settings. | SQL Server 2022 and later versions. | Install a certificate trusted by your clients. When **Force Strict Encryption** is on, the instance accepts only TDS 8.0, so only PDO_SQLSRV with `Encrypt=strict` can connect. For more information, see [TDS 8.0](../../relational-databases/security/networking/tds-8.md) and [Force strict encryption](../../relational-databases/security/networking/connect-with-strict-encryption.md#force-strict-encryption-with-sql-server-configuration-manager). |
| Azure SQL Database | Always forces encryption. | Supported. | Don't set `TrustServerCertificate`. For more information, see [Azure SQL security overview](/azure/azure-sql/database/security-overview). |
| Azure SQL Managed Instance | Always forces encryption. | Supported. | Don't set `TrustServerCertificate`. |
| Azure Synapse Analytics | Always forces encryption. | Recommended by the service. | For more information, see [Synapse dedicated SQL pool security](/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-overview-manage-security#encryption). |
| SQL database in Microsoft Fabric | Always forces encryption. Fabric requires TLS 1.2 or later on inbound connections. | Supported. | Use the SQL database connection string, not its SQL analytics endpoint. For more information, see [Fabric data in transit](/fabric/security/security-fundamentals#data-in-transit). |
| Warehouse in Microsoft Fabric | Always forces encryption. Fabric requires TLS 1.2 or later on inbound connections. | Use `Encrypt=yes`. | Microsoft Entra authentication only. Turn off Multiple Active Result Sets (MARS), which both extensions turn on by default and Warehouse doesn't support. For more information, see [Warehouse connectivity](/fabric/data-warehouse/connectivity). |

The SQL target decides whether it forces encryption and whether it accepts TDS 8.0. A client setting can't enable a protocol the target doesn't support.

## Run the examples

Each example is a complete command-line program. It connects with encryption and certificate validation, then reads `sys.dm_exec_connections` for its own session and fails unless the server reports an encrypted connection. It doesn't create objects or read application tables.

Dedicated SQL pools in Azure Synapse Analytics don't support `sys.dm_exec_connections` and return error 104385. On a dedicated SQL pool, replace the verification query with `SELECT encrypt_option FROM sys.dm_pdw_exec_connections WHERE session_id = SESSION_ID()`, and remove the `protocol_version` output, which that view doesn't return. For more information, see [sys.dm_pdw_exec_connections](../../relational-databases/system-dynamic-management-objects/sys-dm-pdw-exec-connections-transact-sql.md).

Warehouse in Microsoft Fabric doesn't support MARS, and both extensions turn MARS on unless the connection turns it off. For Warehouse, add `'MultipleActiveResultSets' => false` to the SQLSRV options, or append `;MultipleActiveResultSets=false` to the PDO_SQLSRV DSN.

[!INCLUDE [prereq-create-sql-database](../../includes/paragraph-content/prereq-create-sql-database.md)]

### Prepare the PHP process

1. Install a supported [PHP extension and ODBC Driver 18](system-requirements-for-the-php-sql-driver.md). Confirm that the process that runs the program loads `sqlsrv`, or `PDO` and `pdo_sqlsrv`. For more information, see [Load the drivers](loading-the-php-sql-driver.md).
1. Confirm that the client trusts the server's certificate and that you know a host name in it.
1. Ask your database administrator for a SQL login or contained database user. The verification query reads `sys.dm_exec_connections`, which needs a server or database state permission that depends on the target and version. For the list, see [sys.dm_exec_connections permissions](../../relational-databases/system-dynamic-management-objects/sys-dm-exec-connections-transact-sql.md#permissions). Without that permission, the query fails and the program reports the error.
1. Supply these variables through protected configuration in the PHP process's environment.

| Variable | Value |
| --- | --- |
| `SQL_SERVER` | `<server>,<port>`. Use a host name covered by the certificate. |
| `SQL_DATABASE` | `<database>`, an existing database the identity can open. To create one, see [Create a SQL database](#create-a-sql-database). |
| `SQL_USER` | `<user_id>`, a SQL login or contained database user. |
| `SQL_PASSWORD` | The password, from your secret store or protected host configuration. |
| `SQL_HOST_NAME_IN_CERTIFICATE` | Optional. The certificate name to expect when it differs from the name in `SQL_SERVER`. |
| `SQL_ENCRYPT` | PDO_SQLSRV example only. `yes` or `strict`. |

These examples use SQL authentication so that they run against SQL Server. For Azure and Fabric targets, prefer [Microsoft Entra authentication](azure-active-directory.md). The encryption options are the same.

Don't copy angle-bracket placeholders literally. Don't place passwords in source control, a command-line argument, or diagnostic output. The programs escape the database and credential values once for ODBC connection syntax: they double closing braces and enclose each value in braces. Run the examples with `-d zend.exception_ignore_args=1` so exception traces omit function arguments, including credentials.

### SQLSRV encryption example

Save this program as `encrypt-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 encrypt-sqlsrv.php`.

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
$options = [
    'Driver' => 'ODBC Driver 18 for SQL Server',
    'Database' => $escape($config['SQL_DATABASE']),
    'UID' => $escape($config['SQL_USER']),
    'PWD' => $escape($config['SQL_PASSWORD']),
    'Encrypt' => true,
    'TrustServerCertificate' => false,
    'LoginTimeout' => 30,
    'CharacterSet' => 'UTF-8',
];
$hostName = getenv('SQL_HOST_NAME_IN_CERTIFICATE');
if ($hostName !== false && $hostName !== '') {
    $options['HostNameInCertificate'] = $hostName;
}
$conn = sqlsrv_connect($config['SQL_SERVER'], $options);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$stmt = null;
try {
    $stmt = sqlsrv_query(
        $conn,
        'SELECT encrypt_option, protocol_version FROM sys.dm_exec_connections WHERE session_id = @@SPID'
    );
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    $row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
    if ($row === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    if (!is_array($row)) {
        throw new RuntimeException('The connection query returned no row.');
    }
    if ($row['encrypt_option'] !== 'TRUE') {
        throw new RuntimeException('The server reports an unencrypted connection.');
    }
    echo 'Encrypted: ', $row['encrypt_option'], PHP_EOL;
    printf("TDS protocol: 0x%08X\n", $row['protocol_version']);
} finally {
    if (is_resource($stmt)) {
        sqlsrv_free_stmt($stmt);
    }
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV encryption example

Save this separate program as `encrypt-pdo.php`. Set `SQL_ENCRYPT` to `yes`, or to `strict` for TDS 8.0, and run `php -d zend.exception_ignore_args=1 encrypt-pdo.php`.

```php
<?php
$config = [];
foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD', 'SQL_ENCRYPT'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
if (!in_array($config['SQL_ENCRYPT'], ['yes', 'strict'], true)) {
    throw new RuntimeException('Set SQL_ENCRYPT to yes or strict.');
}
$escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';
$dsn = 'sqlsrv:Server=' . $config['SQL_SERVER']
    . ';Database=' . $escape($config['SQL_DATABASE'])
    . ';Driver={ODBC Driver 18 for SQL Server}'
    . ';Encrypt=' . $config['SQL_ENCRYPT']
    . ';TrustServerCertificate=no;LoginTimeout=30';
$hostName = getenv('SQL_HOST_NAME_IN_CERTIFICATE');
if ($hostName !== false && $hostName !== '') {
    $dsn .= ';HostNameInCertificate=' . $escape($hostName);
}
$pdo = new PDO(
    $dsn,
    $escape($config['SQL_USER']),
    $escape($config['SQL_PASSWORD']),
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::SQLSRV_ATTR_ENCODING => PDO::SQLSRV_ENCODING_UTF8,
    ]
);

$stmt = null;
try {
    $stmt = $pdo->query(
        'SELECT encrypt_option, protocol_version FROM sys.dm_exec_connections WHERE session_id = @@SPID'
    );
    $row = $stmt->fetch(PDO::FETCH_ASSOC);
    if (!is_array($row)) {
        throw new RuntimeException('The connection query returned no row.');
    }
    if ($row['encrypt_option'] !== 'TRUE') {
        throw new RuntimeException('The server reports an unencrypted connection.');
    }
    echo 'Encrypted: ', $row['encrypt_option'], PHP_EOL;
    printf("TDS protocol: 0x%08X\n", (int) $row['protocol_version']);
} finally {
    $stmt = null;
    $pdo = null;
}
```

The SQLSRV program and the PDO_SQLSRV program with `SQL_ENCRYPT=yes` print:

```output
Encrypted: TRUE
TDS protocol: 0x74000004
```

With `SQL_ENCRYPT=strict` against a target that supports TDS 8.0, the PDO_SQLSRV program prints:

```output
Encrypted: TRUE
TDS protocol: 0x08000000
```

A `protocol_version` of `0x74000004` is TDS 7.4, and `0x08000000` is TDS 8.0. Azure SQL Database and SQL database in Fabric can report `0x74000004` when you connect with `Encrypt=strict`, so on those targets the protocol value doesn't confirm TDS 8.0. SQLSRV returns `encrypt_option` as a PHP string and `protocol_version` as a PHP integer. PDO_SQLSRV returns both as strings by default, so the program casts the protocol value. A connection that uses an unsupported protocol or an untrusted certificate fails during `sqlsrv_connect()` or `new PDO()`, before the query runs. SQLSRV returns `false` and reports details through `sqlsrv_errors()`. PDO_SQLSRV throws `PDOException` regardless of the error mode.

The SQLSRV program releases its statement and connection in its `finally` block. The PDO_SQLSRV program releases them by clearing the last references.

## Troubleshoot encryption

| Symptom | Cause and fix |
| --- | --- |
| `08001` with `certificate verify failed:self-signed certificate` on Linux or macOS | OpenSSL doesn't trust the certificate's issuer. Add the issuing CA to the trust store used by the PHP process. Don't set `TrustServerCertificate`. |
| `08001` with `certificate verify failed:subject name does not match host name` | The name in `Server` isn't in the certificate. Connect by a name in the certificate, or set `HostNameInCertificate`. |
| A certificate chain or trust error on Windows | Schannel doesn't trust the issuer for the account that runs PHP. Install the issuing CA in that account's trusted root store, or the computer store for a service. |
| SQLSRV connects but `encrypt_option` is `FALSE` with `'Encrypt' => 'strict'` | SQLSRV converts `strict` to `no`. Use `'Encrypt' => true`, or PDO_SQLSRV with `Encrypt=strict`. |
| A connection works on one computer and is unencrypted on another | The extension might have picked ODBC Driver 17 because `Driver` wasn't set. Set `Driver` to ODBC Driver 18 and set `Encrypt` explicitly. |
| PDO_SQLSRV with `Encrypt=strict` and `TrustServerCertificate=yes` still fails certificate validation | Strict mode ignores `TrustServerCertificate`. Fix the trust store or `HostNameInCertificate`. |
| `Encrypt=strict` fails against an older SQL Server | The target doesn't support TDS 8.0, which requires SQL Server 2022 and later versions. Use `Encrypt=yes`, or upgrade the server. |
| SQLSRV error `-1` or PDO_SQLSRV error `-42` naming `ServerCertificate` | The extension doesn't support the key. Remove it. |
| `08001` or `HYT00` timeout during login | Check name resolution, routing, firewall rules, and port before changing encryption settings. `LoginTimeout` includes the TLS handshake. |
| `IMSSP` error `-131`, `The ODBC operation failed. Diagnostic information is not available from the driver.`, when connecting to Warehouse in Microsoft Fabric | MARS is on. Set `MultipleActiveResultSets` to `false`. |
| Error 104385, `Catalog view 'dm_exec_connections' is not supported in this version`, on a Synapse dedicated SQL pool | Query `sys.dm_pdw_exec_connections` instead, as described in [Run the examples](#run-the-examples). |

## Who owns each behavior

| Behavior | Owner |
| --- | --- |
| Parsing `Encrypt`, and rejecting keys not in the option table | PHP extension: SQLSRV and PDO_SQLSRV differ. |
| Choosing an ODBC driver when `Driver` is omitted | PHP extension. |
| Encryption defaults, `strict`, `HostNameInCertificate`, and `TrustServerCertificate` | Microsoft ODBC Driver for SQL Server. |
| Certificate chain validation and TLS version | Schannel on Windows, OpenSSL on Linux and macOS, using the operating system or OpenSSL trust store. |
| Forced encryption and TDS 8.0 support | SQL target. |
| Environment variables seen by the PHP worker, and exception argument redaction | PHP runtime. |
| `PDOException` on connection failure | PDO. |

## Related content

- [Security considerations for the PHP drivers](security-considerations-for-php-sql-driver.md)
- [Connect to Microsoft SQL from PHP](connecting-to-the-server.md)
- [Connection options](connection-options.md)
- [TDS 8.0](../../relational-databases/security/networking/tds-8.md)
- [DSN and connection string keywords and attributes](../odbc/dsn-connection-string-attribute.md)
