---
title: "Log Activity with the PHP Drivers for SQL Server"
description: "Turn on SQLSRV and PDO_SQLSRV extension logging, choose where log lines go, and trace ODBC calls on Windows, Linux, and macOS."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "logging activity"
---
# Log activity with the PHP drivers for SQL Server

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

The [!INCLUDE[ssDriverPHP](../../includes/ssdriverphp_md.md)] can write diagnostic lines to the PHP error log. Logging is off by default in both extensions. Three layers give you different detail:

| Layer | What it records | How to turn it on |
| --- | --- | --- |
| Extension logging | Errors, warnings, and notices from SQLSRV or PDO_SQLSRV, and the PHP functions that raised them. | SQLSRV: `sqlsrv.LogSeverity` and `sqlsrv.LogSubsystems`. PDO_SQLSRV: `pdo_sqlsrv.log_severity`. |
| ODBC driver tracing | Every ODBC call the extension makes, with arguments and return codes. | The `TraceFile` and `TraceOn` connection options, or the Driver Manager's trace settings. |
| Server-side tracing | What SQL Server received and how long it took. | Extended Events or Query Store on the server. |

Start with extension logging. Use ODBC tracing when you need to see the calls between the extension and the ODBC driver.

## Where log lines go

Both extensions pass each line to PHP's error logger, the same one that handles [`error_log`](https://www.php.net/manual/en/errorfunc.configuration.php#ini.error-log) messages:

- If the `error_log` setting names a file, PHP appends the line to that file with a timestamp, for example `[07-Dec-2026 23:06:51 UTC] sqlsrv_query: SQLSTATE = 22012`.
- If `error_log` is `syslog`, PHP sends the line to the system logger on Linux and macOS, or to the Windows event log.
- If `error_log` isn't set, PHP hands the line to the server API. The PHP CLI writes it to standard error without a timestamp. PHP-FPM and web server modules write it to their own error log.

To send driver lines to a file, set `error_log` to a file path before you turn on logging. The setting lasts for the rest of the request:

```php
ini_set('error_log', '/var/log/php/driver.log');
```

The `log_errors` setting doesn't apply. Driver lines are written even when `log_errors` is off. The examples in this article ran in the PHP CLI.

Log lines can include server error messages, object names, and data values from those messages. Restrict access to the log file.

<a id="logging-activity-using-the-sqlsrv-driver"></a>
<a id="turning-logging-on"></a>

## Log activity with SQLSRV

SQLSRV writes a line only when its severity matches `LogSeverity` and the PHP function that produced it belongs to a subsystem in `LogSubsystems`. Both default to `0`, so you must set both. Setting only one logs nothing.

Set them in `php.ini`:

```ini
[sqlsrv]
sqlsrv.LogSubsystems = -1
sqlsrv.LogSeverity = 1
```

Or set them at runtime with [sqlsrv_configure](sqlsrv-configure.md). The runtime setting lasts for the rest of the request:

```php
sqlsrv_configure('LogSubsystems', SQLSRV_LOG_SYSTEM_ALL);
sqlsrv_configure('LogSeverity', SQLSRV_LOG_SEVERITY_ERROR);
```

To stop logging for the rest of the request, set `LogSubsystems` back to `SQLSRV_LOG_SYSTEM_OFF`:

```php
sqlsrv_configure('LogSubsystems', SQLSRV_LOG_SYSTEM_OFF);
```

### Subsystems

A subsystem is the group of PHP functions that a line comes from. For example, `sqlsrv_query` and `sqlsrv_prepare` belong to the connection subsystem, while `sqlsrv_execute` belongs to the statement subsystem. To capture everything for a request, use `SQLSRV_LOG_SYSTEM_ALL`.

| Constant | Value | Functions |
| --- | --- | --- |
| `SQLSRV_LOG_SYSTEM_OFF` | `0` | None. This value is the default. |
| `SQLSRV_LOG_SYSTEM_INIT` | `1` | Extension startup and shutdown. |
| `SQLSRV_LOG_SYSTEM_CONN` | `2` | `sqlsrv_connect`, `sqlsrv_close`, `sqlsrv_query`, `sqlsrv_prepare`, `sqlsrv_begin_transaction`, `sqlsrv_commit`, `sqlsrv_rollback`, `sqlsrv_client_info`, and `sqlsrv_server_info`. |
| `SQLSRV_LOG_SYSTEM_STMT` | `4` | `sqlsrv_execute`, the fetch functions, `sqlsrv_get_field`, `sqlsrv_next_result`, `sqlsrv_field_metadata`, `sqlsrv_has_rows`, `sqlsrv_num_rows`, `sqlsrv_num_fields`, `sqlsrv_rows_affected`, `sqlsrv_send_stream_data`, `sqlsrv_cancel`, and `sqlsrv_free_stmt`. |
| `SQLSRV_LOG_SYSTEM_UTIL` | `8` | `sqlsrv_errors`, `sqlsrv_configure`, and `sqlsrv_get_config`. |
| `SQLSRV_LOG_SYSTEM_ALL` | `-1` | All functions. |

Combine values with the `|` operator in code, or add them in `php.ini`. For example, `6` selects the connection and statement subsystems:

```php
sqlsrv_configure('LogSubsystems', SQLSRV_LOG_SYSTEM_CONN | SQLSRV_LOG_SYSTEM_STMT);
```

<a id="logging-errors-warnings-and-notices"></a>

### Severities

| Constant | Value | Lines logged |
| --- | --- | --- |
| `SQLSRV_LOG_SEVERITY_ERROR` | `1` | Errors. |
| `SQLSRV_LOG_SEVERITY_WARNING` | `2` | Warnings. |
| `SQLSRV_LOG_SEVERITY_NOTICE` | `4` | Notices, such as `entering` lines for each function and setting changes made with `sqlsrv_configure`. |
| `SQLSRV_LOG_SEVERITY_ALL` | `-1` | Errors, warnings, and notices. |

The default is `0`, which logs nothing. Combine values the same way as subsystems. To log errors and warnings:

```php
sqlsrv_configure('LogSeverity', SQLSRV_LOG_SEVERITY_ERROR | SQLSRV_LOG_SEVERITY_WARNING);
```

While `WarningsReturnAsErrors` is on, which is the default, SQLSRV logs warnings at error severity. A connection then logs the informational messages 5701 and 5703, about the database and language context, as errors. For more information, see [Handle errors and warnings](handling-errors-and-warnings.md#warnings).

<a id="logging-activity-using-the-pdo_sqlsrv-driver"></a>

## Log activity with PDO_SQLSRV

PDO_SQLSRV has a single setting, `pdo_sqlsrv.log_severity`. It has no subsystem filter. Set it in `php.ini`:

```ini
[pdo_sqlsrv]
pdo_sqlsrv.log_severity = 1
```

Or set it at runtime with `ini_set`. The runtime setting lasts for the rest of the request. To stop logging, set it back to `'0'`:

```php
ini_set('pdo_sqlsrv.log_severity', '1');
// Run the code you want to log.
ini_set('pdo_sqlsrv.log_severity', '0');
```

PDO_SQLSRV doesn't define the `SQLSRV_LOG_*` constants, so use the numbers:

| Value | Lines logged |
| --- | --- |
| `0` | None. This value is the default. |
| `1` | Errors. |
| `2` | Warnings. |
| `4` | Notices, such as `entering` lines for each driver function. |
| `-1` | Errors, warnings, and notices. |

Add values to combine them. For example, `3` logs errors and warnings:

```php
ini_set('pdo_sqlsrv.log_severity', '3');
```

## Example: Log a failed query

Each program sends the log to a temporary file, runs a query that fails with error 8134, and prints the lines that the extension logged.

Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Run each program with `php -d zend.exception_ignore_args=1` so stack traces don't include argument values.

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

Save this program as `logging-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 logging-sqlsrv.php`.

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

// Send driver log lines to a file that this program reads back.
$log = tempnam(sys_get_temp_dir(), 'sqlsrv-log-');
ini_set('error_log', $log);
sqlsrv_configure('LogSubsystems', SQLSRV_LOG_SYSTEM_ALL);
sqlsrv_configure('LogSeverity', SQLSRV_LOG_SEVERITY_ERROR);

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

try {
    $stmt = sqlsrv_query($conn, 'SELECT 1 / 0');
    echo 'query returned ' . ($stmt === false ? 'false' : 'a statement') . "\n";
} finally {
    sqlsrv_close($conn);
    sqlsrv_configure('LogSubsystems', SQLSRV_LOG_SYSTEM_OFF);
}

// Show the lines logged by sqlsrv_query, without the timestamp that PHP adds.
foreach (file($log, FILE_IGNORE_NEW_LINES) as $line) {
    $line = preg_replace('/^\[[^\]]+\] /', '', $line);
    if (str_starts_with($line, 'sqlsrv_query:')) {
        echo $line . "\n";
    }
}
unlink($log);
```

### PDO_SQLSRV example

Save this program as `logging-pdo.php`. Run `php -d zend.exception_ignore_args=1 logging-pdo.php`.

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

// Send driver log lines to a file that this program reads back.
$log = tempnam(sys_get_temp_dir(), 'sqlsrv-log-');
ini_set('error_log', $log);
// 1 logs errors. PDO_SQLSRV doesn't define the SQLSRV_LOG_* constants.
ini_set('pdo_sqlsrv.log_severity', '1');

$dsn = 'sqlsrv:Driver={ODBC Driver 18 for SQL Server};Server=' . $escape($config['SQL_SERVER'])
    . ';Database=' . $escape($config['SQL_DATABASE']) . ';Encrypt=yes;LoginTimeout=30';
$conn = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']));

try {
    $conn->query('SELECT 1 / 0');
} catch (PDOException $e) {
    echo 'caught PDOException ' . $e->getCode() . "\n";
} finally {
    $conn = null;
    ini_set('pdo_sqlsrv.log_severity', '0');
}

// Remove the timestamp that PHP adds to each line.
foreach (file($log, FILE_IGNORE_NEW_LINES) as $line) {
    echo preg_replace('/^\[[^\]]+\] /', '', $line) . "\n";
}
unlink($log);
```

### Check the results

The SQLSRV program prints:

```output
query returned false
sqlsrv_query: SQLSTATE = 22012
sqlsrv_query: error code = 8134
sqlsrv_query: message = [Microsoft][ODBC Driver 18 for SQL Server][SQL Server]Divide by zero error encountered.
```

The PDO_SQLSRV program prints:

```output
caught PDOException 22012
pdo_sqlsrv_stmt_execute: SQLSTATE = 22012
pdo_sqlsrv_stmt_execute: error code = 8134
pdo_sqlsrv_stmt_execute: message = [Microsoft][ODBC Driver 18 for SQL Server][SQL Server]Divide by zero error encountered.
```

The SQLSRV log file also contains the 5701 and 5703 lines from `sqlsrv_connect`. The program filters them out because they include your database name.

## ODBC driver tracing

ODBC tracing records each ODBC call between the extension and the ODBC driver. Turn it on for one connection with the `TraceFile` and `TraceOn` connection options. Put `TraceFile` first. In this snippet, `$server` comes from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process):

```php
// SQLSRV
$conn = sqlsrv_connect($server, [
    // Other connection options
    'TraceFile' => '/var/tmp/php-odbc-trace/odbc.log',
    'TraceOn' => true,
]);

// PDO_SQLSRV
$dsn = 'sqlsrv:Server=' . $server . ';TraceFile=/var/tmp/php-odbc-trace/odbc.log;TraceOn=1';
```

The extensions apply the options in the order you supply them. On Windows, if `TraceOn` comes first, the Driver Manager starts tracing to its default file before it reads `TraceFile`. On Windows, the Driver Manager keeps tracing for later connections in the same process.

You can also turn on tracing for every application:

- **Windows:** Use the **Tracing** tab of the ODBC Data Source Administrator. For more information, see [Setting tracing options](../../odbc/admin/setting-tracing-options.md).
- **Linux and macOS:** Set `Trace` and `TraceFile` in the `[ODBC]` section of `odbcinst.ini`. For more information, see [Data access tracing on Linux and macOS](../odbc/linux-mac/data-access-tracing-with-the-odbc-driver-on-linux.md).

A trace grows fast and slows every ODBC call. The Driver Manager masks the password in the connection string, but the trace contains your SQL text and data values. Write the trace to a private directory, and turn tracing off as soon as you capture the problem. For more about each diagnostic layer, see [ODBC diagnostics](../odbc/diagnostics.md).

## Server-side tracing

Extension logging and ODBC tracing show the client side. To see what SQL Server received and how long it took, use [Extended Events](../../relational-databases/extended-events/extended-events.md) or Query Store. For examples, see [Performance tuning](performance-tuning-php-sql-driver.md#observe-performance-from-the-server).

## Troubleshoot logging

| Symptom | Cause | Fix |
| --- | --- | --- |
| SQLSRV logs nothing. | `LogSeverity` or `LogSubsystems` is `0`. Both must be set. | Set both. Use `SQLSRV_LOG_SYSTEM_ALL` for subsystems. |
| SQLSRV logs nothing for a failed `sqlsrv_query` with `LogSubsystems` set to `SQLSRV_LOG_SYSTEM_STMT`. | `sqlsrv_query` belongs to the connection subsystem. | Add `SQLSRV_LOG_SYSTEM_CONN`, or use `SQLSRV_LOG_SYSTEM_ALL`. |
| PHP reports an undefined constant `SQLSRV_LOG_SEVERITY_ERROR` in a PDO program. | Only the SQLSRV extension defines that constant. | Use the number, for example `1`. |
| Lines appear on the console instead of in a file. | `error_log` isn't set, so the PHP CLI writes to standard error. | Set `error_log` to a file path. |
| The ODBC trace file is empty on Windows. | `TraceOn` came before `TraceFile`. | Place `TraceFile` first. |

## Related content

- [Handle errors and warnings](handling-errors-and-warnings.md)
- [Connection options](connection-options.md)
- [sqlsrv_configure](sqlsrv-configure.md)
- [sqlsrv_get_config](sqlsrv-get-config.md)
- [Constants (Microsoft Drivers for PHP for SQL Server)](constants-microsoft-drivers-for-php-for-sql-server.md)
- [Troubleshooting](troubleshooting-php-sql-driver.md)