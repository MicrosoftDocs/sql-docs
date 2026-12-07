---
title: "Use Always Encrypted with Secure Enclaves with the PHP Drivers for SQL Server"
description: "Connect SQLSRV and PDO_SQLSRV to a database with a secure enclave, encrypt columns in place, run range and LIKE queries on encrypted columns, and troubleshoot attestation errors."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "Always Encrypted with secure enclaves, PHP drivers"
  - "ColumnEncryption, attestation, PHP driver"
---
# Use Always Encrypted with secure enclaves with the PHP drivers

<a id="using-always-encrypted-with-secure-enclaves-with-the-php-drivers-for-sql-server"></a>

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

<a id="applicable-to"></a>
<a id="introduction"></a>

[Always Encrypted with secure enclaves](../../relational-databases/security/encryption/always-encrypted-enclaves.md) lets the database engine compute on encrypted columns inside a protected region of server memory. With an enclave, you can encrypt existing columns in place and run range comparisons, `LIKE`, and other operations on encrypted columns that use randomized encryption.

The Microsoft ODBC Driver for SQL Server talks to the enclave and, when attestation is used, checks the enclave with the attestation service. The SQLSRV extension and the PDO_SQLSRV driver for PHP Data Objects (PDO) pass the `ColumnEncryption` value to ODBC and bind parameters the same way they do for [Always Encrypted](using-always-encrypted-php-drivers.md). Read that article first. This article covers what the enclave adds.

| Requirement | Version |
| --- | --- |
| Microsoft Drivers for PHP for SQL Server | Current version. This article was verified against 5.14.0. |
| Microsoft ODBC Driver for SQL Server | ODBC Driver 18, which the examples use. `VBS-NONE` requires ODBC Driver 18.1 or a later version. |
| ODBC on Linux and macOS | OpenSSL 1.0.1 and later versions. |
| Database | SQL Server 2019 and later versions on Windows, or Azure SQL Database. For more information, see [Check target support](#check-target-support). |

## Quick reference

Terms used in this article:

- *Secure enclave*: a protected region of memory in the database engine that can see plaintext values of encrypted columns. The rest of the engine can't.
- *Attestation*: the client checks with an attestation service that the enclave is genuine before it sends keys to the enclave.
- *Enclave-enabled key*: a column master key (CMK) created with `ENCLAVE_COMPUTATIONS`, and the column encryption key (CEK) that it protects. Only these keys can be used inside the enclave.

To use a secure enclave from PHP:

1. Do everything that [Always Encrypted](using-always-encrypted-php-drivers.md) requires.
1. Turn on the enclave on the server, and create enclave-enabled keys.
1. Set `ColumnEncryption` to an attestation protocol instead of `Enabled`. For example, use `'ColumnEncryption' => 'VBS-NONE'` in the SQLSRV options array, or `ColumnEncryption=VBS-HGS,<attestation_url>` in the PDO_SQLSRV DSN.
1. Run range comparisons and `LIKE` on columns that use randomized encryption, with every value sent as a bound parameter. With SQLSRV, bind a `LIKE` pattern sized to the pattern, not to the column.

With `ColumnEncryption=Enabled`, Always Encrypted works, but every statement that needs the enclave fails.

<a id="enabling-always-encrypted-with-secure-enclaves"></a>

## Turn on secure enclaves

Set `ColumnEncryption` to an attestation protocol, followed by a comma and the attestation service's URL when the protocol uses one. Specify the value in the SQLSRV options array or the PDO_SQLSRV data source name (DSN).

| `ColumnEncryption` value | Enclave and attestation | Target |
| --- | --- | --- |
| `VBS-HGS,<attestation_url>` | Virtualization-based security (VBS) enclave attested by Host Guardian Service (HGS) | SQL Server 2019 and later versions |
| `SGX-AAS,<attestation_url>` | Intel Software Guard Extensions (SGX) enclave attested by Microsoft Azure Attestation | Azure SQL Database with DC-series hardware |
| `VBS-NONE` | VBS enclave without attestation. Don't add a URL or a comma. | SQL Server 2019 and later versions, and Azure SQL Database |

`VBS-NONE` is suited to development and testing. Without attestation, the client can't detect a malicious OS administrator who tampers with the enclave library on the server. For production on SQL Server, consider attestation with Host Guardian Service. For more information, see [Plan for Always Encrypted with secure enclaves in SQL Server without attestation](../../relational-databases/security/encryption/always-encrypted-enclaves-no-attestation-plan.md).

Get the attestation URL from your attestation service administrator. For more information, see [Secure enclave attestation](../../relational-databases/security/encryption/always-encrypted-enclaves.md#secure-enclave-attestation).

> [!IMPORTANT]
> Always Encrypted with Intel SGX enclaves reaches the end of support on October 31, 2027. For options, see [Always Encrypted with Intel SGX enclaves migration guide](../../relational-databases/security/encryption/always-encrypted-enclaves-migration.md).

The extensions treat any value other than `Disabled`, compared without case, as turning Always Encrypted on. They don't check the protocol or URL. They add `ColumnEncryption=<value>;` to the ODBC connection string as written, and ODBC validates it. For more information, see `column_encryption_set_func` in [core_conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_conn.cpp). Because the value isn't escaped, it can't contain a semicolon or a brace. The examples reject those characters.

The upstream tests for 5.14.0 check how each setting behaves against a server with a configured enclave:

| Setting | Result |
| --- | --- |
| An attestation protocol ODBC doesn't recognize | The connection fails with SQLSTATE `CE400`. |
| A valid protocol with a wrong attestation URL | The connection opens. The first statement that needs the enclave fails with SQLSTATE `CE405`. Queries that don't need the enclave run as they do with `Enabled`. |
| `Enabled` | Always Encrypted works without the enclave. A statement that needs the enclave fails with SQLSTATE `42000`. |

For more information, see `sqlsrv_aev2_keywords.phpt`, `sqlsrv_aev2_ce_enabled.phpt`, and `sqlsrv_aev2_wrong_attestation.phpt` in [the msphpsql functional tests](https://github.com/microsoft/msphpsql/tree/v5.14.0/test/functional/sqlsrv).

When the server has no enclave, the connection opens for every one of these settings, including an unrecognized protocol. The first statement that needs the enclave fails with SQLSTATE `42000`, native error `33545`.

## Prepare the server, database, and keys

1. Configure the enclave. For SQL Server, set the **column encryption enclave type** server configuration option and restart the instance. For more information, see [Configure the secure enclave in SQL Server](../../relational-databases/security/encryption/always-encrypted-enclaves-configure-enclave-type.md). For Azure SQL Database, see [Set up the secure enclave and attestation](../../relational-databases/security/encryption/configure-always-encrypted-enclaves.md#set-up-the-secure-enclave-and-attestation).
1. For SQL Server 2022 and later versions and Azure SQL Database, set the database [compatibility level](../../t-sql/statements/alter-database-transact-sql-compatibility-level.md) to 160 or higher. Upgrading the server doesn't change the level of an existing database. SQL Server 2019 doesn't support level 160, and the SQL Server 2019 limits in [Confidential queries](../../relational-databases/security/encryption/always-encrypted-enclaves-query-columns.md) apply there.
1. If you use attestation, set up Host Guardian Service or Microsoft Azure Attestation, and register the server.
1. Create an enclave-enabled column master key (CMK) and a column encryption key (CEK) that it protects. A CMK created without `ENCLAVE_COMPUTATIONS` can't be used in the enclave. For more information, see [Provision enclave-enabled keys](../../relational-databases/security/encryption/always-encrypted-enclaves-provision-keys.md).
1. Grant the application's database user `VIEW ANY COLUMN MASTER KEY DEFINITION` and `VIEW ANY COLUMN ENCRYPTION KEY DEFINITION`. To encrypt columns in place, the user also needs permission to alter the table.
1. Give the PHP process access to the CMK in its key store, the same as for Always Encrypted. For more information, see [Choose a column master key store](using-always-encrypted-php-drivers.md#choose-a-column-master-key-store).

In-place encryption works with deterministic or randomized encryption, as long as the keys are enclave-enabled. Confidential queries, such as range comparisons and `LIKE`, run in the enclave only on columns that use randomized encryption with an enclave-enabled key. String columns compared in the enclave need a binary code point (`_BIN2`) collation. In SQL Server 2022 and Azure SQL Database, a UTF-8 collation also works for **char** and **nchar**. For the full list of operations, see [Confidential queries](../../relational-databases/security/encryption/always-encrypted-enclaves.md#confidential-queries).

<a id="examples"></a>

## Run the examples

Each example creates `dbo.EnclaveDemo` with plaintext columns and inserts four rows. It encrypts `Name` and `Score` in place, then queries the encrypted columns with a range comparison and with `LIKE`. It drops the table when it finishes. Running it again gives the same output.

The table:

```sql
CREATE TABLE dbo.EnclaveDemo (
    Id int NOT NULL PRIMARY KEY,
    Name nvarchar(40) COLLATE Latin1_General_BIN2 NOT NULL,
    Score int NOT NULL
);
```

Things to know before you adapt the examples:

- Each `ALTER TABLE ... ALTER COLUMN` encrypts one column. Encrypt more columns with more statements.
- The examples don't use `WITH (ONLINE = ON)`. Online operations require an edition that supports them. For more information, see [Configure column encryption in-place with Transact-SQL (T-SQL)](../../relational-databases/security/encryption/always-encrypted-enclaves-configure-encryption-tsql.md).
- After you encrypt columns of an existing table that applications already query, clear cached plans with `ALTER DATABASE SCOPED CONFIGURATION CLEAR PROCEDURE_CACHE`. Clearing the plan cache can temporarily degrade query performance, so consider removing only the plans for the affected queries. Then call `sp_refresh_parameter_encryption` for each stored procedure, function, view, or trigger whose parameters the change affects. That procedure drops any signatures on the module, so re-sign signed modules afterward. For more information, see [Configure column encryption in-place with Transact-SQL](../../relational-databases/security/encryption/always-encrypted-enclaves-configure-encryption-tsql.md) and [sp_refresh_parameter_encryption](../../relational-databases/system-stored-procedures/sp-refresh-parameter-encryption-transact-sql.md). The examples create a new table and no modules, so they don't do either step.

### Prepare the PHP process

1. Complete [Prepare the server, database, and keys](#prepare-the-server-database-and-keys).
1. Install a supported [PHP extension and ODBC Driver 18](system-requirements-for-the-php-sql-driver.md). Verify `sqlsrv`, or `PDO` and `pdo_sqlsrv`, in the process that runs the program. The SQLSRV example also needs `iconv`.
1. Use a dedicated test database. Grant the database user `CREATE TABLE` in that database and `ALTER`, `INSERT`, and `SELECT` on its `dbo` schema. These permissions let the examples create, populate, query, alter, and drop `dbo.EnclaveDemo`. Don't grant these schema-wide permissions in a production database.
1. Supply these variables through protected configuration in the PHP process's environment.

| Variable | Value |
| --- | --- |
| `SQL_SERVER` | `<server>,<port>`. Use a host name covered by the server's certificate. |
| `SQL_DATABASE` | `<database>`. |
| `SQL_USER` | `<user_id>`, a SQL login or contained database user. |
| `SQL_PASSWORD` | The password, from your secret store or protected host configuration. |
| `SQL_COLUMN_ENCRYPTION` | The `ColumnEncryption` value, such as `VBS-NONE` or `VBS-HGS,<attestation_url>`. |
| `SQL_ENCLAVE_CEK` | The name of the enclave-enabled CEK, without brackets. |
| `SQL_HOST_NAME_IN_CERTIFICATE` | Optional. The certificate name to expect when it differs from the name in `SQL_SERVER`. |

Don't copy angle-bracket placeholders literally. Don't place passwords in source control, a command-line argument, or diagnostic output. The programs escape the database and credential values once for ODBC connection syntax, and they quote the CEK name as a Transact-SQL identifier. Run the examples with `-d zend.exception_ignore_args=1` so exception traces omit function arguments, including credentials.

<a id="sqlsrv"></a>

### SQLSRV secure enclave example

Save this program as `enclave-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 enclave-sqlsrv.php`.

```php
<?php
$config = [];
foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD', 'SQL_COLUMN_ENCRYPTION', 'SQL_ENCLAVE_CEK'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
if (strpbrk($config['SQL_COLUMN_ENCRYPTION'], ';{}') !== false) {
    throw new RuntimeException('SQL_COLUMN_ENCRYPTION can\'t contain a semicolon or a brace.');
}
$escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';
$cek = '[' . str_replace(']', ']]', $config['SQL_ENCLAVE_CEK']) . ']';
$options = [
    'Driver' => 'ODBC Driver 18 for SQL Server',
    'Database' => $escape($config['SQL_DATABASE']),
    'UID' => $escape($config['SQL_USER']),
    'PWD' => $escape($config['SQL_PASSWORD']),
    'Encrypt' => true,
    'TrustServerCertificate' => false,
    'LoginTimeout' => 30,
    'CharacterSet' => 'UTF-8',
    'ColumnEncryption' => $config['SQL_COLUMN_ENCRYPTION'],
];
$hostName = getenv('SQL_HOST_NAME_IN_CERTIFICATE');
if ($hostName !== false && $hostName !== '') {
    $options['HostNameInCertificate'] = $hostName;
}
$conn = sqlsrv_connect($config['SQL_SERVER'], $options);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$run = static function (string $sql, array $params = []) use ($conn) {
    $stmt = sqlsrv_query($conn, $sql, $params);
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    return $stmt;
};
$printRows = static function ($stmt): void {
    $rows = 0;
    while (($row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC)) !== null) {
        if ($row === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        $rows++;
        printf("%d %s %d\n", $row['Id'], $row['Name'], $row['Score']);
    }
    sqlsrv_free_stmt($stmt);
    echo "Rows: $rows", PHP_EOL;
};
$nameType = SQLSRV_SQLTYPE_NVARCHAR(40);
$utf8 = SQLSRV_PHPTYPE_STRING('UTF-8');

try {
    sqlsrv_free_stmt($run('DROP TABLE IF EXISTS dbo.EnclaveDemo'));
    sqlsrv_free_stmt($run(
        'CREATE TABLE dbo.EnclaveDemo (Id int NOT NULL PRIMARY KEY, '
        . 'Name nvarchar(40) COLLATE Latin1_General_BIN2 NOT NULL, Score int NOT NULL)'
    ));
    $rows = [[1, 'Ken Sánchez', 72], [2, 'Terri Duffy', 45], [3, 'Cesar Sánchez', 88], [4, 'Anders Skjønaa', 30]];
    foreach ($rows as [$id, $name, $score]) {
        sqlsrv_free_stmt($run('INSERT INTO dbo.EnclaveDemo (Id, Name, Score) VALUES (?, ?, ?)', [
            [$id, SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_INT],
            [$name, SQLSRV_PARAM_IN, $utf8, $nameType],
            [$score, SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_INT],
        ]));
    }

    $encryptWith = " ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = $cek, ENCRYPTION_TYPE = RANDOMIZED,"
        . " ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NOT NULL";
    sqlsrv_free_stmt($run('ALTER TABLE dbo.EnclaveDemo ALTER COLUMN Name nvarchar(40) COLLATE Latin1_General_BIN2' . $encryptWith));
    sqlsrv_free_stmt($run('ALTER TABLE dbo.EnclaveDemo ALTER COLUMN Score int' . $encryptWith));
    echo 'Encrypted Name and Score in place.', PHP_EOL;

    echo 'Score > 40:', PHP_EOL;
    $printRows($run(
        'SELECT Id, Name, Score FROM dbo.EnclaveDemo WHERE Score > ? ORDER BY Id',
        [[40, SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_INT]]
    ));

    $pattern = '%Sánchez';
    echo "Name LIKE '$pattern':", PHP_EOL;
    $printRows($run(
        'SELECT Id, Name, Score FROM dbo.EnclaveDemo WHERE Name LIKE ? ORDER BY Id',
        [[$pattern, SQLSRV_PARAM_IN, $utf8, SQLSRV_SQLTYPE_NCHAR(iconv_strlen($pattern, 'UTF-8'))]]
    ));
} finally {
    $drop = sqlsrv_query($conn, 'DROP TABLE IF EXISTS dbo.EnclaveDemo');
    if ($drop === false) {
        error_log('Cleanup failed: ' . print_r(sqlsrv_errors(), true));
    } else {
        sqlsrv_free_stmt($drop);
    }
    sqlsrv_close($conn);
}
```

<a id="pdo_sqlsrv"></a>

### PDO_SQLSRV secure enclave example

Save this separate program as `enclave-pdo.php`. Run `php -d zend.exception_ignore_args=1 enclave-pdo.php`.

```php
<?php
$config = [];
foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD', 'SQL_COLUMN_ENCRYPTION', 'SQL_ENCLAVE_CEK'] as $name) {
    $value = getenv($name);
    if ($value === false || $value === '') {
        throw new RuntimeException("Set $name before running this example.");
    }
    $config[$name] = $value;
}
if (strpbrk($config['SQL_COLUMN_ENCRYPTION'], ';{}') !== false) {
    throw new RuntimeException('SQL_COLUMN_ENCRYPTION can\'t contain a semicolon or a brace.');
}
$escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';
$cek = '[' . str_replace(']', ']]', $config['SQL_ENCLAVE_CEK']) . ']';
$dsn = 'sqlsrv:Server=' . $config['SQL_SERVER']
    . ';Database=' . $escape($config['SQL_DATABASE'])
    . ';Driver={ODBC Driver 18 for SQL Server}'
    . ';Encrypt=yes;TrustServerCertificate=no;LoginTimeout=30'
    . ';ColumnEncryption=' . $config['SQL_COLUMN_ENCRYPTION'];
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

$printRows = static function (PDOStatement $stmt): void {
    $rows = 0;
    while (($row = $stmt->fetch(PDO::FETCH_ASSOC)) !== false) {
        $rows++;
        printf("%d %s %d\n", $row['Id'], $row['Name'], $row['Score']);
    }
    echo "Rows: $rows", PHP_EOL;
};

$stmt = null;
try {
    $pdo->exec('DROP TABLE IF EXISTS dbo.EnclaveDemo');
    $pdo->exec(
        'CREATE TABLE dbo.EnclaveDemo (Id int NOT NULL PRIMARY KEY, '
        . 'Name nvarchar(40) COLLATE Latin1_General_BIN2 NOT NULL, Score int NOT NULL)'
    );
    $stmt = $pdo->prepare('INSERT INTO dbo.EnclaveDemo (Id, Name, Score) VALUES (?, ?, ?)');
    $rows = [[1, 'Ken Sánchez', 72], [2, 'Terri Duffy', 45], [3, 'Cesar Sánchez', 88], [4, 'Anders Skjønaa', 30]];
    foreach ($rows as [$id, $name, $score]) {
        $stmt->bindValue(1, $id, PDO::PARAM_INT);
        $stmt->bindValue(2, $name, PDO::PARAM_STR);
        $stmt->bindValue(3, $score, PDO::PARAM_INT);
        $stmt->execute();
    }

    $encryptWith = " ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = $cek, ENCRYPTION_TYPE = RANDOMIZED,"
        . " ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NOT NULL";
    $pdo->exec('ALTER TABLE dbo.EnclaveDemo ALTER COLUMN Name nvarchar(40) COLLATE Latin1_General_BIN2' . $encryptWith);
    $pdo->exec('ALTER TABLE dbo.EnclaveDemo ALTER COLUMN Score int' . $encryptWith);
    echo 'Encrypted Name and Score in place.', PHP_EOL;

    echo 'Score > 40:', PHP_EOL;
    $stmt = $pdo->prepare('SELECT Id, Name, Score FROM dbo.EnclaveDemo WHERE Score > ? ORDER BY Id');
    $stmt->bindValue(1, 40, PDO::PARAM_INT);
    $stmt->execute();
    $printRows($stmt);

    echo "Name LIKE '%Sánchez':", PHP_EOL;
    $stmt = $pdo->prepare('SELECT Id, Name, Score FROM dbo.EnclaveDemo WHERE Name LIKE ? ORDER BY Id');
    $stmt->bindValue(1, '%Sánchez', PDO::PARAM_STR);
    $stmt->execute();
    $printRows($stmt);
} finally {
    $stmt = null;
    try {
        $pdo->exec('DROP TABLE IF EXISTS dbo.EnclaveDemo');
    } catch (PDOException $e) {
        error_log('Cleanup failed: ' . $e->getMessage());
    }
    $pdo = null;
}
```

### Check the results

When the server, keys, and attestation are configured, each program prints:

```output
Encrypted Name and Score in place.
Score > 40:
1 Ken Sánchez 72
2 Terri Duffy 45
3 Cesar Sánchez 88
Rows: 3
Name LIKE '%Sánchez':
1 Ken Sánchez 72
3 Cesar Sánchez 88
Rows: 2
```

The `ALTER TABLE` statements run in the enclave because the columns already hold data. The `WHERE` clauses run in the enclave because `Score > ?` and `Name LIKE ?` compare randomized columns.

### Bind parameters for enclave queries

The parameter rules from [How queries behave](using-always-encrypted-php-drivers.md#how-queries-behave) apply, plus these:

- SQLSRV: with `sqlsrv_query()`, supply a SQL type for every parameter. For range comparisons, match the column's type and size. For `LIKE`, use the pattern-binding rule in the next item. With `sqlsrv_prepare()`, the extension gets parameter metadata from ODBC.
- SQLSRV: bind the `LIKE` pattern as **char** or **nchar** sized to the pattern, not the column width. For **nchar**, the size is the number of UTF-16 byte-pairs, and a character outside the Basic Multilingual Plane, such as an emoji, takes two. For **char**, the size is the number of bytes in the column's code page. For more information, see [nchar and nvarchar](../../t-sql/data-types/nchar-and-nvarchar-transact-sql.md) and [char and varchar](../../t-sql/data-types/char-and-varchar-transact-sql.md). The example uses `SQLSRV_SQLTYPE_NCHAR(iconv_strlen($pattern, 'UTF-8'))`, which needs the `iconv` extension. `iconv_strlen()` counts characters, so it matches the **nchar** size only when every character is in the Basic Multilingual Plane, as in `%Sánchez`. For any UTF-8 pattern, use `intdiv(strlen(iconv('UTF-8', 'UTF-16LE', $pattern)), 2)`. The upstream enclave tests bind patterns this way for **char**, **varchar**, **nchar**, and **nvarchar** columns, and note that binding the column width returns no rows. For more information, see `sqlsrv_AE_functions.inc` in [the msphpsql functional tests](https://github.com/microsoft/msphpsql/tree/v5.14.0/test/functional/sqlsrv).
- PDO_SQLSRV: you can't set a parameter's SQL type or size. The extension uses the type and size that ODBC describes for the parameter. In `PDOStatement::bindParam()`, leave the length out or pass `0` or `null`. A positive length makes the parameter an output parameter. For more information, see `pdo_sqlsrv_stmt_param_hook` in [pdo_stmt.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_stmt.cpp).
- `LIKE` works only on string columns. It doesn't work on encrypted numeric or date columns.

## Troubleshoot secure enclaves

| Symptom | Cause and fix |
| --- | --- |
| SQLSTATE `CE400` when the connection opens | ODBC doesn't recognize the attestation protocol in `ColumnEncryption`. Use `VBS-HGS`, `SGX-AAS`, or `VBS-NONE`. |
| SQLSTATE `CE405` on the first enclave query | Attestation failed. Check the attestation URL and the attestation service. The ODBC error message includes a step number. For more information, see [Troubleshooting](../odbc/using-always-encrypted-with-the-odbc-driver.md#troubleshooting) in the ODBC article. |
| SQLSTATE `42000`, native error `33277`, `Encryption scheme mismatch` | The query needs the enclave and the connection or the column can't use it. Set `ColumnEncryption` to an attestation protocol, not `Enabled`. Check that the column uses randomized encryption with an enclave-enabled CEK. |
| SQLSTATE `42000`, native error `33545`, `The statement requires a secure enclave, but the enclave is not available for the target database` | The server has no enclave. For SQL Server, check the **column encryption enclave type** option. Restart the instance after you change this option. Confirm that `sys.dm_column_encryption_enclave` returns a row. For Azure SQL Database, check the database's enclave setting. |
| SQLSTATE `42000`, native error `33543` or `33546` on `ALTER TABLE` | In-place encryption needs an enclave-enabled CEK and a connection with an attestation protocol. |
| SQLSTATE `CE403`, `Error verifying the signature of the CMK`, or SQLSTATE `CE200`, `Keystore provider MSSQL_CERTIFICATE_STORE not found` | The CMK is in the Windows certificate store and the process runs on Linux or macOS. ODBC can't read that store there, so it can't verify the enclave-enabled CMK's signature or decrypt the CEK. Store the CMK in Azure Key Vault. |
| SQLSRV `LIKE` on an encrypted column returns no rows | The pattern was bound with the column width. Bind it as **char** or **nchar** with the pattern's length. |

For the errors that the extensions raise for any Always Encrypted connection, see [Troubleshoot Always Encrypted](using-always-encrypted-php-drivers.md#troubleshoot-always-encrypted).

## Check target support

| Target | Secure enclaves | `ColumnEncryption` values |
| --- | --- | --- |
| SQL Server | SQL Server 2019 and later versions, on Windows. VBS enclaves only. | `VBS-HGS,<attestation_url>` or `VBS-NONE` |
| Azure SQL Database | Supported. | `SGX-AAS,<attestation_url>` for DC-series. `VBS-NONE` for VBS enclaves. |
| Azure SQL Managed Instance | Not supported. | Not applicable. |
| Azure Synapse Analytics | Not supported. | Not applicable. |
| SQL database in Microsoft Fabric | Not supported. Always Encrypted isn't supported. | Not applicable. |
| Warehouse in Microsoft Fabric | Not supported. Always Encrypted isn't supported. | Not applicable. |

For the hosting product and enclave type combinations, see [Always Encrypted with secure enclaves](../../relational-databases/security/encryption/always-encrypted-enclaves.md).

## Who owns each behavior

| Behavior | Owner |
| --- | --- |
| Passing `ColumnEncryption` to ODBC without validation | PHP extension. |
| Parameter binding, SQL types in SQLSRV, and described sizes in PDO_SQLSRV | PHP extension, with metadata from the ODBC driver. |
| Parsing the attestation protocol, attestation, the secure channel to the enclave, and encrypting parameters | Microsoft ODBC Driver for SQL Server. |
| OpenSSL on Linux and macOS | The operating system. |
| Checking the enclave's identity | Host Guardian Service or Microsoft Azure Attestation. |
| Enclave type, in-place encryption, confidential queries, and collation rules | The SQL product. |

## Related content

- [Use Always Encrypted with the PHP drivers](using-always-encrypted-php-drivers.md)
- [Always Encrypted with secure enclaves](../../relational-databases/security/encryption/always-encrypted-enclaves.md)
- [Configure and use Always Encrypted with secure enclaves](../../relational-databases/security/encryption/configure-always-encrypted-enclaves.md)
- [Run Transact-SQL statements using secure enclaves](../../relational-databases/security/encryption/always-encrypted-enclaves-query-columns.md)
- [Using Always Encrypted with the ODBC Driver for SQL Server](../odbc/using-always-encrypted-with-the-odbc-driver.md)
- [Encryption and certificate validation from PHP](encryption-certificate-validation.md)
