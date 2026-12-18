---
title: "Using Always Encrypted with the PHP Drivers for SQL Server"
description: "Enable Always Encrypted in SQLSRV and PDO_SQLSRV, insert and query encrypted columns, choose a column master key store, and troubleshoot encryption errors."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "Always Encrypted, PHP drivers"
  - "ColumnEncryption, PHP driver"
  - "KeyStoreAuthentication, PHP driver"
---
# Use Always Encrypted with the PHP drivers

<a id="using-always-encrypted-with-the-php-drivers-for-sql-server"></a>

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

<a id="applicable-to"></a>
<a id="introduction"></a>

[Always Encrypted](../../relational-databases/security/encryption/always-encrypted-database-engine.md) keeps sensitive column values encrypted in the database and decrypts them only in the client. The database never sees the plaintext values or the keys that decrypt them, as long as the client encrypts every sensitive parameter. The client relies on encryption metadata from the server to decide which parameters to encrypt. ODBC can force a parameter's encryption through the `SQL_CA_SS_FORCE_ENCRYPT` descriptor field, but the PHP extensions don't set it in version 5.14.0. A compromised server that returns no encryption metadata for a parameter receives that value in plaintext. For more information, see [Force column encryption](../odbc/using-always-encrypted-with-the-odbc-driver.md#force-column-encryption).

The Microsoft ODBC Driver for SQL Server does the encryption and decryption. The SQLSRV extension and the PDO_SQLSRV driver for PHP Data Objects (PDO) turn it on, describe parameters so ODBC can encrypt them, and pass Azure Key Vault credentials to ODBC. This article covers what each extension adds and where it differs from ODBC.

| Requirement | Version |
| --- | --- |
| Microsoft Drivers for PHP for SQL Server | Current version. This article was verified against 5.14.0. |
| Microsoft ODBC Driver for SQL Server | ODBC Driver 18, which the examples use. ODBC Driver 17 also supports Always Encrypted. |
| Database | A target that supports Always Encrypted. For more information, see [Check target support](#check-target-support). |

For secure enclaves, see [Always Encrypted with secure enclaves](always-encrypted-secure-enclaves.md).

## Quick reference

Terms used in this article:

- *Column master key (CMK)*: a key that protects column encryption keys. It stays in a key store outside the database, such as the Windows certificate store or Azure Key Vault. The database stores only its location.
- *Column encryption key (CEK)*: the key that encrypts column data. The database stores it encrypted by the CMK.
- *Deterministic encryption* gives the same ciphertext for the same value, so equality lookups work. *Randomized encryption* doesn't, so it allows no comparisons without a secure enclave.

To use Always Encrypted from PHP:

1. Create the keys and the encrypted column in the database, and grant the key metadata permissions.
1. Give the PHP process access to the CMK.
1. Connect with `'ColumnEncryption' => 'Enabled'` in the SQLSRV options array, or `ColumnEncryption=Enabled` in the PDO_SQLSRV DSN.
1. Send every value for an encrypted column as a bound parameter. With SQLSRV `sqlsrv_query()`, give each parameter its SQL type, for example `SQLSRV_SQLTYPE_CHAR(11)`. With PDO_SQLSRV, use `PDO::prepare()` and leave `PDO::ATTR_EMULATE_PREPARES` and `PDO::SQLSRV_ATTR_DIRECT_QUERY` off.

A CMK in the Windows certificate store works only for PHP running on Windows. On Linux and macOS, use Azure Key Vault.

<a id="prerequisites"></a>

## Prepare the database and keys

Before a PHP application can read or write encrypted columns:

1. Provision a column master key (CMK), a column encryption key (CEK), and at least one encrypted column. For the steps, see [Tutorial: Getting started with Always Encrypted](../../relational-databases/security/encryption/always-encrypted-tutorial-getting-started.md).
1. Grant the application's database user `VIEW ANY COLUMN MASTER KEY DEFINITION` and `VIEW ANY COLUMN ENCRYPTION KEY DEFINITION`. ODBC needs them to read key metadata. For more information, see [Database permissions](../../relational-databases/security/encryption/always-encrypted-database-engine.md#database-permissions).
1. Give the PHP process access to the CMK in its key store. For more information, see [Choose a column master key store](#choose-a-column-master-key-store).

The examples in this article use this table. Replace `CEK1` with the name of your column encryption key.

```sql
CREATE TABLE dbo.Patients (
    PatientId int IDENTITY(1, 1) PRIMARY KEY,
    SSN char(11) COLLATE Latin1_General_BIN2
        ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = CEK1,
            ENCRYPTION_TYPE = DETERMINISTIC,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NOT NULL,
    FirstName nvarchar(50)
        ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = CEK1,
            ENCRYPTION_TYPE = RANDOMIZED,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NULL,
    LastName nvarchar(50) NULL,
    BirthDate date
        ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = CEK1,
            ENCRYPTION_TYPE = RANDOMIZED,
            ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NOT NULL
);
```

`SSN` uses deterministic encryption, so you can filter it with `=`. `FirstName` and `BirthDate` use randomized encryption, so you can read and write them but not filter them. `LastName` isn't encrypted.

<a id="enabling-always-encrypted-in-a-php-application"></a>

## Turn on Always Encrypted

Set `ColumnEncryption` to `Enabled` in the SQLSRV connection options array or the PDO_SQLSRV data source name (DSN).

| Option | SQLSRV | PDO_SQLSRV | Behavior |
| --- | --- | --- | --- |
| `ColumnEncryption` | `'ColumnEncryption' => 'Enabled'` in the options array | `ColumnEncryption=Enabled` in the DSN | `Enabled` turns on encryption and decryption. `Disabled` or omitting the option turns it off. |
| `KeyStoreAuthentication` | Options array | DSN | Azure Key Vault only. `KeyVaultPassword` or `KeyVaultClientSecret`. |
| `KeyStorePrincipalId` | Options array | DSN | Azure Key Vault only. A Microsoft Entra user name or application client ID. |
| `KeyStoreSecret` | Options array | DSN | Azure Key Vault only. The password or client secret. |

The extensions treat any `ColumnEncryption` value other than `Disabled`, compared without case, as enabled. They pass the value to ODBC as written. ODBC accepts `Enabled`, `Disabled`, or an attestation value for secure enclaves. For more information, see `column_encryption_set_func` in [core_conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_conn.cpp).

The extensions don't support Always Encrypted per statement. The setting applies to every statement on the connection.

<a id="retrieving-and-modifying-data-in-encrypted-columns"></a>

## How queries behave

With Always Encrypted on, ODBC calls [sys.sp_describe_parameter_encryption](../../relational-databases/system-stored-procedures/sp-describe-parameter-encryption-transact-sql.md) for each parameterized query, encrypts the parameters that target encrypted columns, and decrypts encrypted columns in results. Your code uses the same SQLSRV and PDO_SQLSRV calls it uses for plaintext columns.

| Query | Enabled, and the process can reach the keys | Enabled, but the process can't reach the keys and the CEK isn't cached | Disabled |
| --- | --- | --- | --- |
| Parameters that target encrypted columns | ODBC encrypts the values. | Error. | Error. |
| Read encrypted columns | ODBC decrypts the values. | Error. | You get ciphertext as a binary string. |
| Literal value compared with an encrypted column | Error. | Error. | Error. |

Send every value that targets an encrypted column as a bound parameter. A literal such as `WHERE SSN = '987-65-4320'` fails with SQLSTATE `22018` and native error `206`, `Operand type clash`.

### SQLSRV parameters need SQL types with sqlsrv_query

When Always Encrypted is enabled, `sqlsrv_query()` requires a SQL type for every parameter. Without one, it fails with IMSSP error `-63`, `Must specify the SQL type for each parameter in a parameterized query when using sqlsrv_query in a column encryption enabled connection.`

`sqlsrv_prepare()` doesn't need SQL types. When Always Encrypted is enabled, the extension calls [SQLDescribeParam](../../odbc/reference/syntax/sqldescribeparam-function.md) for each parameter after it prepares the statement and binds the parameter with the type, size, and precision that ODBC reports. ODBC answers from the metadata it already retrieved, so this step adds no round trip.

Supply the column's exact type and size. For a **char(11)** column, use `SQLSRV_SQLTYPE_CHAR(11)`.

### PDO_SQLSRV needs real prepared statements

PDO_SQLSRV binds parameters through `PDO::prepare()` without SQL types. ODBC supplies the metadata. Two attributes are incompatible with Always Encrypted when a query has parameters:

| Attribute | Error |
| --- | --- |
| `PDO::SQLSRV_ATTR_DIRECT_QUERY => true` | IMSSP `-81` |
| `PDO::ATTR_EMULATE_PREPARES => true` | IMSSP `-82` |

Input string declarations don't work with Always Encrypted. In version 5.14.0, a nonzero `PDO::SQLSRV_ATTR_DEFAULT_STR_LENGTH` on the connection makes `PDO::prepare()` and `PDO::query()` fail with IMSSP `-109`, even for a statement without parameters. If an existing connection sets it, set it back to `0` before you create statements. Explicit input string declarations on a bound parameter aren't supported either. For more information, see [Declare input string types and lengths](pdo-input-string-declarations.md).

## Run the examples

Each example connects with Always Encrypted enabled. It deletes any earlier row with the example's SSN, inserts one row, reads it back by SSN, and prints the decrypted values. Running it again gives the same output.

### Prepare the PHP process

1. Install a supported [PHP extension and ODBC Driver 18](system-requirements-for-the-php-sql-driver.md). Verify `sqlsrv`, or `PDO` and `pdo_sqlsrv`, in the process that runs the program. For more information, see [Load the drivers](loading-the-php-sql-driver.md).
1. Use a dedicated test database. The examples delete and insert rows in `dbo.Patients`, so don't run them against a production table with that name.
1. Create the `dbo.Patients` table from [Prepare the database and keys](#prepare-the-database-and-keys).
1. Grant the database user `SELECT`, `INSERT`, and `DELETE` on `dbo.Patients`, plus the two key metadata permissions.
1. Make the CMK available to the PHP process. With the Windows certificate store, the certificate and its private key must be in the store location named in the CMK's key path, for the account that runs PHP.
1. Supply these variables through protected configuration in the PHP process's environment.

| Variable | Value |
| --- | --- |
| `SQL_SERVER` | `<server>,<port>`. Use a host name covered by the server's certificate. |
| `SQL_DATABASE` | `<database>`, the database that contains `dbo.Patients`. |
| `SQL_USER` | `<user_id>`, a SQL login or contained database user. |
| `SQL_PASSWORD` | The password, from your secret store or protected host configuration. |
| `SQL_HOST_NAME_IN_CERTIFICATE` | Optional. The certificate name to expect when it differs from the name in `SQL_SERVER`. |

These examples use SQL authentication so that they run against SQL Server. For Azure SQL Database and Azure SQL Managed Instance, prefer [Microsoft Entra authentication](azure-active-directory.md). The Always Encrypted options are the same.

Don't copy angle-bracket placeholders literally. Don't place passwords in source control, a command-line argument, or diagnostic output. The programs escape the database and credential values once for ODBC connection syntax: they double closing braces and enclose each value in braces. Run the examples with `-d zend.exception_ignore_args=1` so exception traces omit function arguments, including credentials.

<a id="data-insertion-example"></a>
<a id="plaintext-data-retrieval-example"></a>

### SQLSRV Always Encrypted example

Save this program as `ae-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 ae-sqlsrv.php`.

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
    'ReturnDatesAsStrings' => true,
    'ColumnEncryption' => 'Enabled',
];
$hostName = getenv('SQL_HOST_NAME_IN_CERTIFICATE');
if ($hostName !== false && $hostName !== '') {
    $options['HostNameInCertificate'] = $hostName;
}
$conn = sqlsrv_connect($config['SQL_SERVER'], $options);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$ssn = '987-65-4321';
$ssnParam = [$ssn, SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_CHAR(11)];
$run = static function (string $sql, array $params) use ($conn) {
    $stmt = sqlsrv_query($conn, $sql, $params);
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    return $stmt;
};

$stmt = null;
try {
    sqlsrv_free_stmt($run('DELETE FROM dbo.Patients WHERE SSN = ?', [$ssnParam]));
    sqlsrv_free_stmt($run(
        'INSERT INTO dbo.Patients (SSN, FirstName, LastName, BirthDate) VALUES (?, ?, ?, ?)',
        [
            $ssnParam,
            ['Ken', SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_NVARCHAR(50)],
            ['Sánchez', SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_NVARCHAR(50)],
            ['1969-01-29', SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_DATE],
        ]
    ));

    $stmt = $run(
        'SELECT SSN, FirstName, LastName, BirthDate FROM dbo.Patients WHERE SSN = ?',
        [$ssnParam]
    );
    $rows = 0;
    while (($row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC)) !== null) {
        if ($row === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        $rows++;
        printf("%s %s %s %s\n", $row['SSN'], $row['FirstName'], $row['LastName'], $row['BirthDate']);
    }
    echo "Rows: $rows", PHP_EOL;
} finally {
    if (is_resource($stmt)) {
        sqlsrv_free_stmt($stmt);
    }
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV Always Encrypted example

Save this separate program as `ae-pdo.php`. Run `php -d zend.exception_ignore_args=1 ae-pdo.php`.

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
    . ';Driver={ODBC Driver 18 for SQL Server}'
    . ';Encrypt=yes;TrustServerCertificate=no;LoginTimeout=30'
    . ';ColumnEncryption=Enabled';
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

$ssn = '987-65-4322';
$stmt = null;
try {
    $stmt = $pdo->prepare('DELETE FROM dbo.Patients WHERE SSN = ?');
    $stmt->execute([$ssn]);

    $stmt = $pdo->prepare(
        'INSERT INTO dbo.Patients (SSN, FirstName, LastName, BirthDate) VALUES (?, ?, ?, ?)'
    );
    $stmt->execute([$ssn, 'Ken', 'Sánchez', '1969-01-29']);

    $stmt = $pdo->prepare(
        'SELECT SSN, FirstName, LastName, BirthDate FROM dbo.Patients WHERE SSN = ?'
    );
    $stmt->execute([$ssn]);
    $rows = 0;
    while (($row = $stmt->fetch(PDO::FETCH_ASSOC)) !== false) {
        $rows++;
        printf("%s %s %s %s\n", $row['SSN'], $row['FirstName'], $row['LastName'], $row['BirthDate']);
    }
    echo "Rows: $rows", PHP_EOL;
} finally {
    $stmt = null;
    $pdo = null;
}
```

### Check the results

The SQLSRV program prints:

```output
987-65-4321 Ken Sánchez 1969-01-29
Rows: 1
```

The PDO_SQLSRV program prints:

```output
987-65-4322 Ken Sánchez 1969-01-29
Rows: 1
```

Both programs send `Sánchez` as UTF-8 and read it back as UTF-8. The SQLSRV program sets `ReturnDatesAsStrings` so that `BirthDate` is a string. Without it, SQLSRV returns the date as `DateTime`. PDO_SQLSRV returns the date as a string.

If the CMK isn't reachable from the PHP process and ODBC hasn't cached the plaintext CEK, the first statement that touches an encrypted column fails. ODBC caches plaintext CEKs for the whole driver, not per connection, for two hours by default, so revoking access to the key store doesn't stop decryption in a process that already holds the CEK. For more information, see [Column encryption key caching](../odbc/using-always-encrypted-with-the-odbc-driver.md#column-encryption-key-caching). On Linux and macOS with a CMK in the Windows certificate store, the error is SQLSTATE `CE200`, `Keystore provider MSSQL_CERTIFICATE_STORE not found`.

The SQLSRV program releases its statement and connection in its `finally` block. The PDO_SQLSRV program releases them by clearing the last references.

<a id="ciphertext-data-retrieval-example"></a>

## Read ciphertext with Always Encrypted off

With `ColumnEncryption` set to `Disabled` or omitted, a query without parameters on encrypted columns still runs. The driver doesn't decrypt, and each encrypted value arrives as a binary string. For the `dbo.Patients` table, each encrypted value was 65 bytes and began with byte `0x01`. SQLSRV reports the field type as `SQL_VARBINARY` (`-3`) in `sqlsrv_field_metadata()`. Plaintext columns read normally.

Use this to confirm that a column is encrypted in the database. Don't use it to move ciphertext between databases. For that, see [Migrate data to or from columns using Always Encrypted with SQL Server Import and Export Wizard](../../relational-databases/security/encryption/always-encrypted-migrate-using-import-export-wizard.md).

<a id="avoiding-common-problems-when-querying-encrypted-columns"></a>
<a id="unsupported-data-type-conversion-errors"></a>
<a id="errors-due-to-passing-plaintext-instead-of-encrypted-values"></a>

## Troubleshoot Always Encrypted

| Symptom | Cause and fix |
| --- | --- |
| IMSSP `-63`, `Must specify the SQL type for each parameter` | SQLSRV only. `sqlsrv_query()` with parameters on an Always Encrypted connection. Supply the `SQLSRV_SQLTYPE_*` constant for every parameter, or use `sqlsrv_prepare()`. |
| SQLSTATE `22018`, native error `206`, `Operand type clash` | A literal value is compared with or assigned to an encrypted column, or a parameter's type doesn't match the column. Send the value as a bound parameter. Always Encrypted supports only limited data type conversions. Use the column's exact type, length, precision, and scale to avoid unsupported conversions. |
| SQLSTATE `42000`, native error `33277`, `Encryption scheme mismatch` | `LIKE` on a deterministic column, or `=` on a randomized column. Deterministic encryption supports equality only. Randomized encryption supports no comparison. For richer queries, see [Always Encrypted with secure enclaves](always-encrypted-secure-enclaves.md). |
| SQLSTATE `CE200`, `Keystore provider MSSQL_CERTIFICATE_STORE not found` | The CMK is in the Windows certificate store and the process runs on Linux or macOS. Store the CMK in Azure Key Vault. |
| IMSSP `-110` (SQLSRV) or `-85` (PDO_SQLSRV), `Invalid option for the KeyStoreAuthentication keyword` | `KeyStoreAuthentication` isn't `KeyVaultPassword` or `KeyVaultClientSecret`. |
| IMSSP `-111` (SQLSRV) or `-86` (PDO_SQLSRV), `The authentication method for Azure Key Vault is missing` | `KeyStorePrincipalId` or `KeyStoreSecret` is set without `KeyStoreAuthentication`. |
| IMSSP `-81` or `-82` | PDO_SQLSRV only. `PDO::SQLSRV_ATTR_DIRECT_QUERY` or `PDO::ATTR_EMULATE_PREPARES` with parameters. Turn the attribute off. |
| Encrypted columns return binary values | `ColumnEncryption` is missing or `Disabled`. Set it to `Enabled`. |
| Valid Azure Key Vault options have no effect | `ColumnEncryption` is `Disabled`. The extensions don't configure Azure Key Vault when Always Encrypted is disabled. Invalid or empty key store option values still cause connection errors. |

<a id="controlling-performance-impact-of-always-encrypted"></a>
<a id="round-trips-to-retrieve-metadata-for-query-parameters"></a>

## Performance

Most of the cost of Always Encrypted is in the client:

- ODBC makes one extra round trip per parameterized query to call `sys.sp_describe_parameter_encryption`. ODBC caches that metadata for prepared statements, so reusing a prepared statement avoids the round trip on later executions.
- The SQLSRV and PDO_SQLSRV calls to `SQLDescribeParam` read metadata ODBC already holds. They don't add round trips.
- ODBC calls the key store to decrypt a CEK the first time it needs that key.

To reduce the cost, prepare statements you run more than once and reuse them. For more information, see [Controlling the performance impact of Always Encrypted](../odbc/using-always-encrypted-with-the-odbc-driver.md#controlling-the-performance-impact-of-always-encrypted) in the ODBC article.

### Column encryption key caching

ODBC caches decrypted CEKs in memory, globally for the driver, and evicts each entry after two hours by default. ODBC can change that time through the `SQL_COPT_SS_CEKCACHETTL` connection attribute. Neither PHP extension exposes that attribute, so PHP applications use the default.

<a id="working-with-column-master-key-stores"></a>

## Choose a column master key store

CEKs are stored encrypted in the database. ODBC reads the CMK's key store name and key path from the database metadata, then asks that key store to decrypt the CEK. The PHP extensions support two of the ODBC key store providers:

| Key store | Provider name | Windows | Linux | macOS |
| --- | --- | --- | --- | --- |
| Windows certificate store | `MSSQL_CERTIFICATE_STORE` | Yes | No | No |
| Azure Key Vault | `AZURE_KEY_VAULT` | Yes | Yes | Yes |

The extensions don't support custom key store providers.

<a id="using-the-windows-certificate-store-provider"></a>

### Use the Windows certificate store

The ODBC driver on Windows includes the `MSSQL_CERTIFICATE_STORE` provider. The application doesn't set any key store options. The certificate with its private key must be in the store named in the CMK path, `CurrentUser` or `LocalMachine`, and readable by the account that runs PHP. Under Internet Information Services (IIS), that account is the application pool identity. For more information, see [Create and store column master keys](../../relational-databases/security/encryption/create-and-store-column-master-keys-always-encrypted.md).

<a id="using-azure-key-vault"></a>

### Use Azure Key Vault

Use Azure Key Vault when the application runs on Linux or macOS, or when more than one computer needs the CMK. Set `ColumnEncryption=Enabled` and all three key store options:

| `KeyStoreAuthentication` | `KeyStorePrincipalId` | `KeyStoreSecret` |
| --- | --- | --- |
| `KeyVaultPassword` | A Microsoft Entra user principal name. | That user's password. |
| `KeyVaultClientSecret` | An application client ID. | That application's client secret. |

The extensions accept only these two values. ODBC also supports `KeyVaultManagedIdentity` and `KeyVaultInteractive`, but the PHP extensions reject them with IMSSP `-110` or `-85`. The extensions don't add the key store options to the ODBC connection string. They pass them to the ODBC `AZURE_KEY_VAULT` provider through a connection attribute after the connection opens. For more information, see `load_azure_key_vault` in [core_conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_conn.cpp).

On Linux and macOS, ODBC needs `libcurl` to reach Azure Key Vault. For other ODBC requirements, see [Using the Azure Key Vault provider](../odbc/using-always-encrypted-with-the-odbc-driver.md#using-the-azure-key-vault-provider).

Keep the key store secret out of source code, the same as a database password. To use Azure Key Vault with an application client ID and secret, set `AKV_CLIENT_ID` and `AKV_CLIENT_SECRET` in the PHP process's environment and add these lines to either example before it connects.

The extensions copy the key store values to ODBC exactly as received. Don't escape them with braces. In a PDO_SQLSRV DSN, the parser keeps the braces as part of the value, so a braced secret reaches Azure Key Vault with the braces included. A PDO_SQLSRV DSN therefore can't carry a key store value that contains a semicolon or starts with `{`. The following code rejects those values. SQLSRV takes the values from the options array, but it rejects a key store value that contains an unpaired right brace (`}`) with IMSSP error `-4`, *An unescaped right brace (}) was found in option KeyStoreSecret.* Doubling the brace passes that check, but the extension then sends both braces to Azure Key Vault. SQLSRV therefore can't carry a key store value that contains a single `}`.

SQLSRV, after `$options` is defined:

```php
foreach (['AKV_CLIENT_ID', 'AKV_CLIENT_SECRET'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
$options['KeyStoreAuthentication'] = 'KeyVaultClientSecret';
$options['KeyStorePrincipalId'] = $config['AKV_CLIENT_ID'];
$options['KeyStoreSecret'] = $config['AKV_CLIENT_SECRET'];
```

PDO_SQLSRV, after `$dsn` is defined:

```php
foreach (['AKV_CLIENT_ID', 'AKV_CLIENT_SECRET'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    if (str_contains($value, ';') || str_starts_with($value, '{')) {
        throw new RuntimeException("$name can't be passed in a PDO_SQLSRV DSN.");
    }
    $config[$name] = $value;
}
$dsn .= ';KeyStoreAuthentication=KeyVaultClientSecret'
    . ';KeyStorePrincipalId=' . $config['AKV_CLIENT_ID']
    . ';KeyStoreSecret=' . $config['AKV_CLIENT_SECRET'];
```

## Limitations of the PHP drivers when using Always Encrypted

Both extensions:

- Don't support the Windows certificate store on Linux or macOS. Use Azure Key Vault.
- Don't support custom key store providers, or Azure Key Vault authentication by managed identity or interactive sign-in.
- Don't support forced parameter encryption or Always Encrypted per statement.
- Need an explicit column list in `INSERT` statements that target a table with an identity column. For more information, see msphpsql issue [#1050](https://github.com/microsoft/msphpsql/issues/1050).
- On glibc-based Linux distributions, depend on the glibc CP1252 converter for **char** and **varchar** data in a code page 1252 collation, such as `Latin1_General_BIN2`. The ODBC driver uses the glibc `iconv` CP1252 module for this conversion in every locale, with or without Always Encrypted. If the module is missing, any statement that sends such a parameter fails with `Unicode conversion failed`. The glibc packages in Ubuntu 24.04 and Red Hat Enterprise Linux 9 include the module. Alpine Linux uses musl, whose `iconv` differs from glibc. For more information, see [Programming guidelines](../odbc/linux-mac/programming-guidelines.md).

SQLSRV only:

- `sqlsrv_query()` with parameters needs a SQL type for each parameter.
- `sqlsrv_prepare()` doesn't support parameters in a batch of statements.

PDO_SQLSRV only:

- Parameters in subqueries aren't supported with Always Encrypted, whether you use named or positional placeholders. The extension calls ODBC's `SQLDescribeParam` to get each parameter's metadata, and `SQLDescribeParam` can't describe a parameter inside a subquery. Rewrite the query without the parameterized subquery, for example with [EXCEPT](../../t-sql/language-elements/set-operators-except-and-intersect-transact-sql.md), or run it on a connection without `ColumnEncryption` when it doesn't touch encrypted columns. For more information, see msphpsql issue [#716](https://github.com/microsoft/msphpsql/issues/716).
- `PDO::SQLSRV_ATTR_DIRECT_QUERY` and `PDO::ATTR_EMULATE_PREPARES` aren't supported with parameters.
- Binding parameters in a batch of statements isn't supported.

The extensions also inherit the [ODBC driver limitations](../odbc/using-always-encrypted-with-the-odbc-driver.md#limitations-of-the-odbc-driver-when-using-always-encrypted) and the [Always Encrypted feature limitations](../../relational-databases/security/encryption/always-encrypted-database-engine.md#limitations).

## Check target support

| Target | Always Encrypted |
| --- | --- |
| SQL Server | Supported in all supported versions of SQL Server. |
| Azure SQL Database | Supported. |
| Azure SQL Managed Instance | Supported. |
| Azure Synapse Analytics | Not supported. |
| SQL database in Microsoft Fabric | Not supported. For more information, see [Limitations in SQL database in Fabric](/fabric/database/sql/limitations). |
| Warehouse in Microsoft Fabric | Not supported. |

For the SQL Server and Azure SQL targets, see the applies-to list in [CREATE COLUMN MASTER KEY](../../t-sql/statements/create-column-master-key-transact-sql.md).

## Who owns each behavior

| Behavior | Owner |
| --- | --- |
| Parsing `ColumnEncryption` and the key store options, and rejecting unsupported key store authentication | PHP extension. |
| Requiring SQL types in `sqlsrv_query()`, and rejecting direct queries and emulated prepares | PHP extension. |
| Describing parameters with `SQLDescribeParam` | PHP extension, answered by the ODBC driver. |
| Encrypting parameters, decrypting results, parameter metadata round trips, and CEK caching | Microsoft ODBC Driver for SQL Server. |
| Windows certificate store and Azure Key Vault providers | Microsoft ODBC Driver for SQL Server. |
| Certificate and private key access | The operating system and the account that runs PHP. |
| Key vault access policy and credentials | Azure Key Vault and Microsoft Entra ID. |
| Which comparisons work on encrypted columns, and key metadata permissions | The SQL product. |

## Related content

- [Always Encrypted with secure enclaves](always-encrypted-secure-enclaves.md)
- [Using Always Encrypted with the ODBC Driver for SQL Server](../odbc/using-always-encrypted-with-the-odbc-driver.md)
- [Always Encrypted](../../relational-databases/security/encryption/always-encrypted-database-engine.md)
- [Encryption and certificate validation from PHP](encryption-certificate-validation.md)
- [Security considerations for the PHP drivers](security-considerations-for-php-sql-driver.md)
- [Connection options](connection-options.md)
