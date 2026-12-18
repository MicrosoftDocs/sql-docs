---
title: "Handle Errors and Warnings with the PHP Drivers for SQL Server"
description: "Read SQLSTATE, native error codes, and messages from the SQLSRV and PDO_SQLSRV extensions, control how warnings are reported, and look up driver-specific IMSSP errors."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---
# Handle errors and warnings

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

Each error that the [!INCLUDE[ssDriverPHP](../../includes/ssdriverphp_md.md)] report includes three values:

| Value | SQLSRV key | PDO_SQLSRV `errorInfo` index | Example |
| --- | --- | --- | --- |
| SQLSTATE | `SQLSTATE` | `0` | `22012` |
| Native error code | `code` | `1` | `8134` |
| Message | `message` | `2` | `[Microsoft][ODBC Driver 18 for SQL Server][SQL Server]Divide by zero error encountered.` |

Errors come from three layers:

- **SQL Server** returns the [database engine error](../../relational-databases/errors-events/database-engine-events-and-errors.md) number as the native code, and a standard SQLSTATE.
- **The ODBC driver** returns its own SQLSTATE values, for example `08001` when it can't connect or `HYT00` when a timeout expires. For more information, see [ODBC error codes](../../odbc/reference/appendixes/appendix-a-odbc-error-codes.md).
- **The PHP extension** uses SQLSTATE `IMSSP` and a negative native code for errors it detects before or after it calls ODBC. For more information, see [Driver error codes](#driver-error-codes).

<a id="in-this-section"></a>

## Handle errors with SQLSRV

SQLSRV functions return `false` when they fail. Call [sqlsrv_errors](sqlsrv-errors.md) immediately to read the errors from the most recent call. Each entry is an array with the keys `SQLSTATE`, `code`, and `message`, plus the same values at the numeric keys `0`, `1`, and `2`. One call can return more than one entry.

`sqlsrv_errors` takes an optional argument:

| Argument | Returns |
| --- | --- |
| `SQLSRV_ERR_ALL` (default) | Errors and warnings. |
| `SQLSRV_ERR_ERRORS` | Errors only. |
| `SQLSRV_ERR_WARNINGS` | Warnings only. |

The function returns `null` when the last call produced nothing in that category.

The snippets in this article use `$server`, `$database`, `$user`, and `$password` from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process).

To read an error, check for `false` and call `sqlsrv_errors` before any other SQLSRV call:

```php
$stmt = sqlsrv_query($conn, 'SELECT 1 / 0');
if ($stmt === false) {
    foreach (sqlsrv_errors(SQLSRV_ERR_ERRORS) as $error) {
        echo "SQLSTATE {$error['SQLSTATE']}, code {$error['code']}: {$error['message']}\n";
    }
}
```

This query prints SQLSTATE `22012` and code `8134`.

### Warnings

`PRINT` statements, `RAISERROR` with severity 10 or lower, and some ODBC conditions produce warnings with SQLSTATE `01000` or another `01` class. By default, SQLSRV treats warnings as errors: the `WarningsReturnAsErrors` setting is `1`, so a call that only produces a warning returns `false`.

To keep the statement and read warnings separately, turn the setting off in code or in `php.ini`:

```php
sqlsrv_configure('WarningsReturnAsErrors', false);
```

```ini
sqlsrv.WarningsReturnAsErrors = 0
```

With the setting off, the call succeeds and `sqlsrv_errors(SQLSRV_ERR_WARNINGS)` returns the warnings. Use [sqlsrv_get_config](sqlsrv-get-config.md) to read the current value.

```php
sqlsrv_configure('WarningsReturnAsErrors', false);
$stmt = sqlsrv_query($conn, "PRINT 'Inventory checked'");
foreach (sqlsrv_errors(SQLSRV_ERR_WARNINGS) ?? [] as $warning) {
    echo "SQLSTATE {$warning['SQLSTATE']}: {$warning['message']}\n";
}
```

The query returns a statement, and the loop prints SQLSTATE `01000` with the `PRINT` text.

When `WarningsReturnAsErrors` is on, these warnings don't make the call fail. SQLSRV puts them in the warnings collection instead:

| SQLSTATE | Native code | Meaning |
| --- | --- | --- |
| `01000` | `5701` | Changed database context. |
| `01000` | `5703` | Changed language setting. |
| `01000` | `9927` | Full-text search condition contained noise words. |
| `01000` | `40608` | Azure SQL assigned a tracing ID to the session. |
| `01S02` | Any | ODBC changed an option value. |
| `01001` | Any | Cursor operation conflict. |
| `01003` | Any | Null value eliminated in a set function. |

`WarningsReturnAsErrors` applies only to SQLSRV. A warning doesn't make the call fail, and [PDOStatement::errorInfo](pdostatement-errorinfo.md) returns the warning triple, for example `01000`, `0`, and the `PRINT` text.

## Handle errors with PDO_SQLSRV

PDO_SQLSRV follows the PDO error model. `PDO::ATTR_ERRMODE` decides what happens when a call fails:

| Mode | Behavior |
| --- | --- |
| `PDO::ERRMODE_EXCEPTION` | Throws `PDOException`. This mode is the default [since PHP 8.0](https://www.php.net/manual/migration80.incompatible.php). |
| `PDO::ERRMODE_WARNING` | Raises a PHP `E_WARNING` and returns `false`. |
| `PDO::ERRMODE_SILENT` | Returns `false`. Read the error yourself. |

Errors that occur while the `PDO` object is constructed, such as a bad data source name (DSN) or a failed login, always throw `PDOException`.

To read an error:

- `PDOException::getCode()` returns the SQLSTATE as a string, such as `22012` or `IMSSP`.
- The exception's `errorInfo` property, [PDO::errorInfo](pdo-errorinfo.md), and [PDOStatement::errorInfo](pdostatement-errorinfo.md) return the SQLSTATE, native code, and message triple.
- [PDO::errorCode](pdo-errorcode.md) returns the SQLSTATE only.

In the default exception mode, catch `PDOException` and read its `errorInfo`:

```php
try {
    $pdo->query('SELECT 1 / 0');
} catch (PDOException $e) {
    [$sqlState, $code, $message] = $e->errorInfo;
    echo "getCode() {$e->getCode()}, SQLSTATE $sqlState, code $code: $message\n";
}
```

This query prints `getCode() 22012`, SQLSTATE `22012`, and code `8134`.

To check return values instead of catching exceptions, set the silent mode and read `PDO::errorInfo` after a call returns `false`:

```php
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_SILENT);
if ($pdo->query('SELECT 1 / 0') === false) {
    [$sqlState, $code, $message] = $pdo->errorInfo();
    echo "SQLSTATE $sqlState, code $code: $message\n";
}
```

When ODBC returns more than one diagnostic record, PDO_SQLSRV appends each extra record to `errorInfo` as another SQLSTATE, code, and message triple. The `pdo_sqlsrv.report_additional_errors` setting controls this behavior, and its default is `1`. Set it to `0` to keep only the first triple:

```ini
pdo_sqlsrv.report_additional_errors = 0
```

## Example: Errors and warnings in each API

The programs trigger a server error, a driver error, and, for SQLSRV, a warning. They print the SQLSTATE and native code for each. Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Run each program with `php -d zend.exception_ignore_args=1` so exception traces omit credentials.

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

### SQLSRV example

Save this program as `errors-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 errors-sqlsrv.php`.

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
]);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$report = static function (string $label, ?array $errors): void {
    foreach ($errors ?? [] as $error) {
        echo "$label: SQLSTATE {$error['SQLSTATE']}, code {$error['code']}\n";
    }
};

try {
    // A server error: SQL Server raises error 8134.
    $stmt = sqlsrv_query($conn, 'SELECT 1 / 0');
    $report('server error', $stmt === false ? sqlsrv_errors(SQLSRV_ERR_ERRORS) : []);

    // A driver error: 99 isn't a valid SQLSRV_PARAM_* direction.
    $stmt = sqlsrv_query($conn, 'SELECT ?', [[1, 99]]);
    $report('driver error', $stmt === false ? sqlsrv_errors(SQLSRV_ERR_ERRORS) : []);

    // WarningsReturnAsErrors is on by default, so a PRINT message fails the call.
    $stmt = sqlsrv_query($conn, "PRINT 'Inventory checked'");
    echo 'warnings as errors: query returned ' . ($stmt === false ? 'false' : 'a statement') . "\n";
    $report('warnings as errors', $stmt === false ? sqlsrv_errors(SQLSRV_ERR_ERRORS) : []);

    sqlsrv_configure('WarningsReturnAsErrors', false);
    $stmt = sqlsrv_query($conn, "PRINT 'Inventory checked'");
    echo 'warnings separate: query returned ' . ($stmt === false ? 'false' : 'a statement') . "\n";
    $report('warnings separate', sqlsrv_errors(SQLSRV_ERR_WARNINGS));
    if ($stmt !== false) {
        sqlsrv_free_stmt($stmt);
    }
} finally {
    sqlsrv_configure('WarningsReturnAsErrors', true);
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV example

Save this program as `errors-pdo.php`. Run `php -d zend.exception_ignore_args=1 errors-pdo.php`.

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
    . ';Driver={ODBC Driver 18 for SQL Server};Encrypt=yes;LoginTimeout=30';

// No PDO::ATTR_ERRMODE here: since PHP 8.0, the default is PDO::ERRMODE_EXCEPTION.
$pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']));
try {
    try {
        $pdo->query('SELECT 1 / 0');
    } catch (PDOException $e) {
        [$sqlState, $code] = $e->errorInfo;
        echo 'exception: ' . get_class($e) . ", getCode() {$e->getCode()}, errorInfo $sqlState, $code\n";
    }

    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_WARNING);
    set_error_handler(static function (int $level, string $message): bool {
        echo 'warning: PHP E_WARNING raised' . ($level === E_WARNING ? '' : " (level $level)") . "\n";
        return true;
    });
    $result = $pdo->query('SELECT 1 / 0');
    restore_error_handler();
    [$sqlState, $code] = $pdo->errorInfo();
    echo 'warning: query returned ' . var_export($result, true) . ", errorInfo $sqlState, $code\n";

    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_SILENT);
    $result = $pdo->query('SELECT 1 / 0');
    [$sqlState, $code] = $pdo->errorInfo();
    echo 'silent: query returned ' . var_export($result, true) . ", errorInfo $sqlState, $code\n";
} finally {
    $pdo = null;
}

// A driver error: the DSN contains a keyword that pdo_sqlsrv doesn't recognize.
try {
    new PDO($dsn . ';ReadTimeout=30', $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']));
} catch (PDOException $e) {
    [$sqlState, $code] = $e->errorInfo;
    echo "driver error: getCode() {$e->getCode()}, errorInfo $sqlState, $code\n";
}
```

### Output

```output
server error: SQLSTATE 22012, code 8134
driver error: SQLSTATE IMSSP, code -15
warnings as errors: query returned false
warnings as errors: SQLSTATE 01000, code 0
warnings separate: query returned a statement
warnings separate: SQLSTATE 01000, code 0
```

```output
exception: PDOException, getCode() 22012, errorInfo 22012, 8134
warning: PHP E_WARNING raised
warning: query returned false, errorInfo 22012, 8134
silent: query returned false, errorInfo 22012, 8134
driver error: getCode() IMSSP, errorInfo IMSSP, -42
```

## Driver error codes

Errors with SQLSTATE `IMSSP` come from the PHP extension, not from SQL Server or ODBC. The two extensions number these codes separately, so the same condition has a different code in each. The full lists are the error tables in the driver source: [`source/sqlsrv/util.cpp`](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/sqlsrv/util.cpp) and [`source/pdo_sqlsrv/pdo_util.cpp`](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/pdo_sqlsrv/pdo_util.cpp).

| Condition | SQLSRV code | PDO_SQLSRV code |
| --- | --- | --- |
| Unknown connection option or DSN keyword. | `-1` | `-42` |
| Multiple Active Result Sets (MARS) is off and another statement on the connection has pending results. | `-44` | `-61` |
| No Microsoft ODBC Driver for SQL Server is installed. | `-49` | `-1` |
| The ODBC driver named in `Driver` isn't installed. | `-107` | `-80` |
| An access token is combined with `UID`, `PWD`, or `Authentication`. | `-115` | `-90` |
| ODBC reported a failure without diagnostic information. | `-131` | `-107` |

The last row is the error you get when you connect to Warehouse in Microsoft Fabric with MARS on, which is the default. Warehouse doesn't support MARS. Set `MultipleActiveResultSets` to `false`:

```php
// SQLSRV: add the option to the sqlsrv_connect options array.
$conn = sqlsrv_connect($server, [
    'Database' => $database,
    'UID' => $user,
    'PWD' => $password,
    'MultipleActiveResultSets' => false,
]);

// PDO_SQLSRV: add the keyword to the DSN.
$pdo = new PDO("sqlsrv:Server=$server;Database=$database;MultipleActiveResultSets=false", $user, $password);
```

For more information, see [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md).

## Troubleshoot

| Symptom | Cause | Fix |
| --- | --- | --- |
| `sqlsrv_query` returns `false` for a statement that only prints a message. | `WarningsReturnAsErrors` is on, which is the default. | Turn it off, then read warnings with `sqlsrv_errors(SQLSRV_ERR_WARNINGS)`. |
| `sqlsrv_errors()` returns `null` after a call that failed. | Another SQLSRV call ran between the failure and `sqlsrv_errors`, and replaced the errors. | Call `sqlsrv_errors` immediately after the call that failed. |
| PDO code that checks for `false` never sees a failure, and an uncaught `PDOException` stops the script. | Since PHP 8.0 the default mode is `PDO::ERRMODE_EXCEPTION`. | Catch `PDOException`, or set `PDO::ATTR_ERRMODE` explicitly. |
| An exception trace prints the password. | `zend.exception_ignore_args` is off, so PHP includes call arguments in traces. | Set `zend.exception_ignore_args=1`. |
| Errors don't appear in the PHP error log. | Extension logging is off by default. | For more information, see [Logging activity](logging-activity.md). |

## Related content

- [sqlsrv_errors](sqlsrv-errors.md)
- [sqlsrv_configure](sqlsrv-configure.md)
- [PDO::setAttribute](pdo-setattribute.md)
- [PDO::errorInfo](pdo-errorinfo.md)
- [Logging activity](logging-activity.md)
- [Connection options](connection-options.md)