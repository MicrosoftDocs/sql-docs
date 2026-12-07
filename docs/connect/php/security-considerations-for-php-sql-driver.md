---
title: "Security Considerations for the Microsoft Drivers for PHP for SQL Server"
description: "Secure PHP applications that use SQLSRV or PDO_SQLSRV: choose an identity without stored passwords, encrypt connections, parameterize queries, and protect errors and logs."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: best-practice
ai-usage: ai-assisted
helpviewer_keywords:
  - "security considerations"
  - "SQL injection, PHP driver"
  - "parameterized queries, PHP driver"
---
# Security considerations for the Microsoft Drivers for PHP for SQL Server

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

Apply these practices to every PHP application that uses the SQLSRV extension or the PDO_SQLSRV driver for PHP Data Objects (PDO). Most of these mistakes don't cause a visible failure. The application keeps working while it leaks credentials or runs Transact-SQL (T-SQL) supplied by an attacker.

| Practice | What it prevents | Section |
| --- | --- | --- |
| Use an identity that doesn't need a stored password. | Password theft from configuration files and source control. | [Use an identity without a stored password](#use-an-identity-without-a-stored-password) |
| Encrypt the connection and validate the server certificate. | Capture or change of traffic, and connections to an impostor server. | [Encrypt every connection](#encrypt-every-connection) |
| Keep the PHP extensions, PHP, the ODBC driver, and the TLS library current. | Exposure to vulnerabilities that later releases fix. | [Keep the drivers and runtime current](#keep-the-drivers-and-runtime-current) |
| Send user input as parameters. | SQL injection. | [Use parameterized queries](#use-parameterized-queries) |
| Keep connection details out of user control. | Redirection to an attacker's server and option injection. | [Don't accept connection information from users](#dont-accept-connection-information-from-users) |
| Keep secrets out of errors, traces, and output. | Credential disclosure in pages, logs, and crash reports. | [Keep secrets out of errors and output](#keep-secrets-out-of-errors-and-output) |
| Treat warnings as errors during development. | Silent data truncation and ignored conditions. | [Keep warnings visible during development](#keep-warnings-visible-during-development) |
| Protect or turn off driver logging. | Disclosure of server, user, and object names from log files. | [Protect driver logs](#protect-driver-logs) |

For SQL Server security in general, see [Securing SQL Server](../../relational-databases/security/securing-sql-server.md).

<a id="connect-using-windows-authentication"></a>

## Use an identity without a stored password

A password in a configuration file or environment variable can be copied by anyone who can read that file or inspect the process. Use an identity the platform manages instead:

- **SQL Server from a domain-joined host:** Windows authentication. The client proves its identity with Kerberos or NT LAN Manager (NTLM), and no password appears in the connection options. Configure a service principal name so the connection uses Kerberos. For more information, see [Windows authentication](sql-windows-authentication.md#windows-authentication) and [Register a service principal name for Kerberos connections](../../database-engine/configure-windows/register-a-service-principal-name-for-kerberos-connections.md).
- **Azure SQL Database, Azure SQL Managed Instance, Azure Synapse Analytics, SQL database in Microsoft Fabric, and Warehouse in Microsoft Fabric from Azure-hosted PHP:** Microsoft Entra managed identity. For more information, see [Managed identity authentication](azure-active-directory.md#managed-identity-authentication).

When you must use SQL authentication or a client secret, keep the value in a secret store or protected host configuration, and grant the login only the permissions the application needs. For Windows authentication, domain administrators manage account policies centrally. For managed identities, Azure manages the credentials, and database administrators grant or revoke database permissions.

<a id="use-encrypted-connections-when-transferring-sensitive-data"></a>

## Encrypt every connection

Set `Driver` to `ODBC Driver 18 for SQL Server`. For SQLSRV, use `'Encrypt' => true` and `'TrustServerCertificate' => false`. For PDO_SQLSRV, use `Encrypt=yes;TrustServerCertificate=no`. SQLSRV doesn't support `Encrypt=strict` and silently converts it to `no`. When you omit `Driver`, the PHP extensions prefer ODBC Driver 17. That driver defaults to unencrypted connections unless the connection supplies a nonempty `Authentication` value or an access token. For the modes, the certificate checks, complete examples, and troubleshooting, see [Encryption and certificate validation from PHP](encryption-certificate-validation.md).

To protect selected columns from the database administrator and from anyone with access to the database files, use [Always Encrypted](using-always-encrypted-php-drivers.md).

## Keep the drivers and runtime current

Each layer under your PHP code ships its own security fixes. Update all of them:

| Component | Use | Where to check |
| --- | --- | --- |
| PHP extensions (SQLSRV and PDO_SQLSRV) | Version 5.14.0, the latest release. It supports PHP 8.4, 8.5, and 8.6. | [Download the Microsoft Drivers for PHP for SQL Server](download-drivers-php-sql-server.md) |
| PHP runtime | A PHP branch that still receives security fixes and that version 5.14.0 supports. | [PHP supported versions](https://www.php.net/supported-versions.php) |
| ODBC driver | The latest ODBC Driver 18 release. | [Release notes for Windows](../odbc/windows/release-notes-odbc-sql-server-windows.md) and [Release notes for Linux and macOS](../odbc/linux-mac/release-notes-odbc-sql-server-linux-mac.md) |
| TLS library on Windows | Schannel, which is part of Windows. Install Windows updates. | Windows Update |
| TLS library on Linux and macOS | A patched OpenSSL version that your ODBC driver version supports. | [OpenSSL](../odbc/linux-mac/programming-guidelines.md#bkmk-openssl) |

Strict encryption (`Encrypt=strict`) requires PDO_SQLSRV 5.10.0 or a later version and ODBC Driver 18. SQLSRV doesn't support it in any version. For more information, see [Encryption and certificate validation from PHP](encryption-certificate-validation.md).

To check the PHP and extension versions in the process that runs your program, run these commands with the same PHP binary and configuration:

```console
php -v
php --ri sqlsrv
php --ri pdo_sqlsrv
```

The `ExtensionVer` line shows the extension version, for example `5.14.0+21120`.

## Use parameterized queries

Pass every value that comes from outside the program as a parameter. Don't build T-SQL text by concatenating or interpolating input. With a bound parameter, the ODBC driver sends the statement text and the value separately. The database engine compares input such as `' OR 1=1 --` as data instead of interpreting it as part of the `WHERE` clause.

Parameters replace values, not identifiers or keywords. When input chooses a table, a column, or a sort direction, map it to one of a fixed set of names in your code and reject anything else.

The extensions bind parameters differently:

| Task | SQLSRV | PDO_SQLSRV |
| --- | --- | --- |
| Run a statement once | `sqlsrv_query($conn, $sql, $params)` | `$pdo->prepare($sql)`, then `$stmt->execute($params)` |
| Run a statement many times | `sqlsrv_prepare($conn, $sql, $params)`, then `sqlsrv_execute($stmt)` | Call `execute()` again on the same statement. |
| Placeholders | `?` | `?` or `:name` |
| Declare the SQL type | Optional array form `[$value, SQLSRV_PARAM_IN, $phpType, $sqlType]`. Required for every parameter passed to `sqlsrv_query()` when Always Encrypted is enabled. | `PDO::PARAM_*` constants select PDO parameter types, not SQL types. In version 5.14.0 and later, you can declare **varchar** or **nvarchar** and a length for input strings. For more information, see [Declare input string types and lengths](pdo-input-string-declarations.md). Those declarations aren't supported with Always Encrypted, where ODBC supplies the SQL parameter metadata. |
| Client-side substitution | Not available. | `PDO::ATTR_EMULATE_PREPARES => true` makes PDO substitute quoted values into the T-SQL text on the client. The default is `false`. Keep it. |

The PDO_SQLSRV default is set in the connection constructor in [source/pdo_sqlsrv/pdo_dbh.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_dbh.cpp). For more parameter examples, see [How to: Perform parameterized queries](how-to-perform-parameterized-queries.md) and [PDO::prepare](pdo-prepare.md). For background, see [SQL injection](../../relational-databases/security/sql-injection.md).

[!INCLUDE [prereq-create-sql-database](../../includes/paragraph-content/prereq-create-sql-database.md)]

### Prepare the PHP process

Each example is a complete command-line program. It takes one name from the command line, which stands in for untrusted input, and counts the matching rows in a two-row table constructor. It doesn't create objects or read application tables, so any login that can connect can run it.

Dedicated SQL pools in Azure Synapse Analytics don't support the table value constructor and return error 103010. On a dedicated SQL pool, replace `(VALUES (N'Alice'), (N'Bob')) AS people(name)` with `(SELECT N'Alice' AS name UNION ALL SELECT N'Bob' AS name) AS people`. The parameter code doesn't change. For more information, see [Table value constructor](../../t-sql/queries/table-value-constructor-transact-sql.md).

Warehouse in Microsoft Fabric doesn't support Multiple Active Result Sets (MARS), and both extensions turn MARS on unless the connection turns it off. For Warehouse, add `'MultipleActiveResultSets' => false` to the SQLSRV options, or append `;MultipleActiveResultSets=false` to the PDO_SQLSRV DSN. For more information, see [Warehouse connectivity](/fabric/data-warehouse/connectivity).

1. Install a supported [PHP extension and ODBC Driver 18](system-requirements-for-the-php-sql-driver.md). Verify `sqlsrv`, or `PDO` and `pdo_sqlsrv`, in the process that runs the program. For more information, see [Load the drivers](loading-the-php-sql-driver.md).
1. Confirm that the client trusts the server's certificate. For more information, see [Validate the server certificate](encryption-certificate-validation.md#validate-the-server-certificate).
1. Supply these variables through protected configuration in the PHP process's environment.

| Variable | Value |
| --- | --- |
| `SQL_SERVER` | `<server>,<port>`. Use a host name covered by the certificate. |
| `SQL_DATABASE` | `<database>`, an existing database the identity can open. To create one, see [Create a SQL database](#create-a-sql-database). |
| `SQL_USER` | `<user_id>`, a SQL login or contained database user. |
| `SQL_PASSWORD` | The password, from your secret store or protected host configuration. |
| `SQL_HOST_NAME_IN_CERTIFICATE` | Optional. The certificate name to expect when it differs from the name in `SQL_SERVER`. |

These examples use SQL authentication so that they run against SQL Server. Replace the credential options with the options from [Use an identity without a stored password](#use-an-identity-without-a-stored-password) in production. The query and parameter code doesn't change.

Don't copy angle-bracket placeholders literally. The programs escape the database and credential values once for ODBC connection syntax: they double closing braces and enclose each value in braces. Run them with `-d zend.exception_ignore_args=1` so exception traces omit function arguments, including credentials.

### SQLSRV parameterized query example

Save this program as `search-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 search-sqlsrv.php Alice`.

```php
<?php
if ($argc !== 2) {
    fwrite(STDERR, "Pass one name to search for.\n");
    exit(2);
}
$search = $argv[1];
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

$sql = "SELECT name FROM (VALUES (N'Alice'), (N'Bob')) AS people(name) WHERE name = ?";
$stmt = null;
try {
    $stmt = sqlsrv_query($conn, $sql, [$search]);
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    $count = 0;
    while (($row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC)) !== null) {
        if ($row === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        if (!is_string($row['name'])) {
            throw new RuntimeException('Expected a string name.');
        }
        $count++;
    }
    echo 'Matching rows: ', $count, PHP_EOL;
} finally {
    if (is_resource($stmt)) {
        sqlsrv_free_stmt($stmt);
    }
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV parameterized query example

Save this separate program as `search-pdo.php`. Run `php -d zend.exception_ignore_args=1 search-pdo.php Alice`.

```php
<?php
if ($argc !== 2) {
    fwrite(STDERR, "Pass one name to search for.\n");
    exit(2);
}
$search = $argv[1];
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
    . ';Encrypt=yes;TrustServerCertificate=no;LoginTimeout=30';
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
        PDO::ATTR_EMULATE_PREPARES => false,
        PDO::SQLSRV_ATTR_ENCODING => PDO::SQLSRV_ENCODING_UTF8,
    ]
);

$sql = "SELECT name FROM (VALUES (N'Alice'), (N'Bob')) AS people(name) WHERE name = ?";
$stmt = null;
try {
    $stmt = $pdo->prepare($sql);
    $stmt->execute([$search]);
    $count = 0;
    while (($row = $stmt->fetch(PDO::FETCH_ASSOC)) !== false) {
        if (!is_string($row['name'])) {
            throw new RuntimeException('Expected a string name.');
        }
        $count++;
    }
    echo 'Matching rows: ', $count, PHP_EOL;
} finally {
    $stmt = null;
    $pdo = null;
}
```

### Check the results

With the argument `Alice`, both programs print:

```output
Matching rows: 1
```

Run both programs again with the input `' OR 1=1 --`. In PowerShell or a Bash shell, pass it as `"' OR 1=1 --"`. Both programs print:

```output
Matching rows: 0
```

The server compares the whole input to each name, and no name equals it. If the program concatenated the same input into the T-SQL text, the comparison would become `name = '' OR 1=1 --'` and return both rows.

The `name` column is returned as a PHP string in UTF-8, because the SQLSRV program sets `CharacterSet` to `UTF-8` and the PDO_SQLSRV program sets `PDO::SQLSRV_ATTR_ENCODING`. A connection or query failure makes SQLSRV return `false` and report details through `sqlsrv_errors()`. PDO_SQLSRV throws `PDOException`. The SQLSRV program frees its statement and closes its connection in its `finally` block. The PDO_SQLSRV program releases both by clearing the last references.

<a id="do-not-accept-server-or-connection-string-information-from-end-users"></a>

## Don't accept connection information from users

Read the server name, database name, driver options, and data source name (DSN) from configuration your deployment controls. Don't build them from request data, form fields, or query strings. A user who controls the server name can send your credentials to their own server. A user who controls part of a DSN or connection string can add keywords such as `TrustServerCertificate=yes` or `Encrypt=no`.

Escape the database name, user name, and password once for ODBC syntax, as the examples do: double each closing brace and enclose the value in braces. In a PDO_SQLSRV DSN, escape `HostNameInCertificate` the same way. Other options have their own parsing rules. Don't apply this escaping to Boolean or numeric options, `ColumnEncryption`, key store credentials, or the PDO_SQLSRV `AccessToken` attribute. For more information, see [Access token authentication](azure-active-directory.md#access-token-authentication).

## Keep secrets out of errors and output

Error text and stack traces can reach a browser, a log aggregator, or a crash report:

- Set `zend.exception_ignore_args=1` in production `php.ini`. Without it, a stack trace from `new PDO(...)` or `sqlsrv_connect(...)` can include the password argument.
- Set `display_errors=Off` in production. Log errors to a protected location with `log_errors=On`.
- Don't print or log a DSN, a connection option array, or an access token. Print the server and database names separately if you need them for diagnostics.
- Return a generic message to the user and log the SQLSTATE and native error code from `sqlsrv_errors()` or `PDOException::errorInfo`.

For the PHP settings, see [Runtime configuration](https://www.php.net/manual/errorfunc.configuration.php) in the PHP manual.

<a id="turn-warningsaserrors-on-during-application-development"></a>

## Keep warnings visible during development

The SQLSRV extension treats most ODBC warnings as errors by default. The `sqlsrv.WarningsReturnAsErrors` setting is `1` in version 5.14.0, so a nonexempt warning makes the affected call return `false`. The extension always treats SQLSTATEs `01S02`, `01001`, and `01003` as warnings. Leave the setting on during development and check return values so that you detect conditions such as string truncation. Retrieve warnings with `sqlsrv_errors(SQLSRV_ERR_WARNINGS)`.

PDO_SQLSRV has no equivalent setting. Use `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` so that every error throws.

| Setting | Extension | Default | Scope |
| --- | --- | --- | --- |
| `sqlsrv.WarningsReturnAsErrors` | SQLSRV | `1` | `php.ini` or `sqlsrv_configure('WarningsReturnAsErrors', 0)` |
| `PDO::ATTR_ERRMODE` | PDO_SQLSRV | `PDO::ERRMODE_EXCEPTION` in PHP 8.0 and later versions | Constructor options or `setAttribute()` |

For more information, see [Handling errors and warnings](handling-errors-and-warnings.md) and [sqlsrv_configure](sqlsrv-configure.md).

<a id="secure-logs-for-deployed-application"></a>

## Protect driver logs

Driver logging is off by default. When it's on, the extension writes function names, SQLSTATE values, native error codes, and error messages to the PHP error log. Server error messages can include login names, database names, and object names.

| Setting | Extension | Default | Values |
| --- | --- | --- | --- |
| `sqlsrv.LogSeverity` | SQLSRV | `0`, off | `1` errors, `2` warnings, `4` notices, `-1` all. Combine with bitwise OR. |
| `sqlsrv.LogSubsystems` | SQLSRV | `0`, off | Selects which parts of the extension log. For more information, see [Logging activity](logging-activity.md). |
| `pdo_sqlsrv.log_severity` | PDO_SQLSRV | `0`, off | `1` errors, `2` warnings, `4` notices, `-1` all. |

The log goes wherever PHP's `error_log` setting points. Turn logging on only to diagnose a problem. Write logs to a location that application users can't read. Turn logging off after you finish diagnosing the problem. The settings are defined in [source/sqlsrv/php_sqlsrv_int.h](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/sqlsrv/php_sqlsrv_int.h) and [source/pdo_sqlsrv/php_pdo_sqlsrv_int.h](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/php_pdo_sqlsrv_int.h).

## Check target support

| Target | Identity without a stored password | Parameterized queries |
| --- | --- | --- |
| SQL Server | Windows authentication, or Microsoft Entra authentication on an instance configured for it. | Supported. |
| Azure SQL Database | Microsoft Entra managed identity. | Supported. |
| Azure SQL Managed Instance | Microsoft Entra managed identity. Windows authentication is a separately configured service feature. | Supported. |
| Azure Synapse Analytics | Microsoft Entra managed identity. | Supported. |
| SQL database in Microsoft Fabric | Microsoft Entra identities only. | Supported. |
| Warehouse in Microsoft Fabric | Microsoft Entra identities only. | Supported. |

Parameter values reach every listed target through the same mechanism as [sp_executesql](../../relational-databases/system-stored-procedures/sp-executesql-transact-sql.md), which applies to all six. For each target's authentication methods, see [Microsoft Entra authentication](azure-active-directory.md#check-target-support-and-permissions) and [SQL Server and Windows authentication](sql-windows-authentication.md#check-target-support). For encryption support, see [Check target support](encryption-certificate-validation.md#check-target-support).

## Troubleshoot

| Symptom | Cause and fix |
| --- | --- |
| Input supplied as a value changes the query's structure | The program concatenates input into T-SQL text. Pass it as a parameter. |
| A syntax or conversion error when a placeholder stands for a table or column name | Parameters replace only values. Map the input to a fixed name in code. |
| A stack trace shows the password | `zend.exception_ignore_args` is off. Turn it on and rotate the password. |
| SQLSRV returns `false` and `sqlsrv_errors()` lists only a warning | `sqlsrv.WarningsReturnAsErrors` is on. Fix the condition, for example a parameter longer than the column. |
| The PHP error log contains driver messages in production | `sqlsrv.LogSeverity` or `pdo_sqlsrv.log_severity` is nonzero. Set it to `0`. |
| `IMSSP` error `-131`, `The ODBC operation failed. Diagnostic information is not available from the driver.`, when connecting to Warehouse in Microsoft Fabric | MARS is on. Set `MultipleActiveResultSets` to `false`. |
| Error 103010, `Incorrect syntax near '('`, on a Synapse dedicated SQL pool | The pool doesn't support the table value constructor. Use the `UNION ALL` form in [Prepare the PHP process](#prepare-the-php-process). |

## Who owns each behavior

| Behavior | Owner |
| --- | --- |
| Binding parameters and choosing client-side substitution | PHP extension. PDO_SQLSRV defaults `PDO::ATTR_EMULATE_PREPARES` to `false`. |
| Sending statement text and parameter values separately | Microsoft ODBC Driver for SQL Server. |
| Treating parameters as data | SQL target. |
| Warnings as errors and driver logging | PHP extension settings. The PHP runtime decides where the log goes. |
| Exception arguments in stack traces, `display_errors`, and `error_log` | PHP runtime. |
| Error mode and `PDOException` | PDO. |
| Kerberos tickets and managed identity tokens | Operating system and Microsoft Entra ID. |
| Encryption and certificate validation | ODBC driver and the operating system's Transport Layer Security (TLS) library. For more information, see [Who owns each behavior](encryption-certificate-validation.md#who-owns-each-behavior). |

## Related content

- [Encryption and certificate validation from PHP](encryption-certificate-validation.md)
- [Using Always Encrypted with the PHP drivers](using-always-encrypted-php-drivers.md)
- [SQL Server and Windows authentication from PHP](sql-windows-authentication.md)
- [Connect using Microsoft Entra authentication from PHP](azure-active-directory.md)
- [Programming guide for the Microsoft Drivers for PHP for SQL Server](programming-guide-for-php-sql-driver.md)
