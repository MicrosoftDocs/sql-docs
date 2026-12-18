---
title: "Connection Pooling with the PHP Drivers for SQL Server"
description: "Learn how the Microsoft Drivers for PHP for SQL Server use ODBC connection pooling on Windows, Linux, and macOS, and how to check whether a connection was reused."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
helpviewer_keywords:
  - "connection pooling support"
---
# Connection pooling with the PHP drivers

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

The [!INCLUDE[ssDriverPHP](../../includes/ssdriverphp_md.md)] don't keep their own pool. They use the connection pool in the ODBC driver manager. When pooling is on, closing a connection returns the physical connection to the pool, and the next connection with an identical connection string within the same PHP process reuses it.

Pooling works differently on each operating system:

| Behavior | Windows | Linux and macOS |
| --- | --- | --- |
| Driver manager | Windows ODBC Driver Manager | unixODBC |
| Default | On | Off, unless PHP loads the PDO_ODBC extension |
| Control | The `ConnectionPooling` connection option | `Pooling` in the `[ODBC]` section of `odbcinst.ini`, and `pdo_odbc.connection_pooling` in `php.ini` |
| Effect of `ConnectionPooling` | Turns pooling on or off for that connection | None |
| Session state on reuse | Reset | Not reset |

For more information about the driver manager pool, see [Driver Manager connection pooling](../../odbc/reference/develop-app/driver-manager-connection-pooling.md).

<a id="enablingdisabling-connection-pooling"></a>

## Turn connection pooling on or off

### Windows

Pooling is on by default. To force a new physical connection, set `ConnectionPooling` to `false`:

| API | How to set it |
| --- | --- |
| SQLSRV | `'ConnectionPooling' => false` in the [sqlsrv_connect](sqlsrv-connect.md) options array. |
| PDO_SQLSRV | `ConnectionPooling=0` in the [PDO::__construct](pdo-construct.md) data source name (DSN). |

The snippets in this article use `$server`, `$database`, `$user`, and `$password`. Load them from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process).

With SQLSRV, add `ConnectionPooling` to the options array:

```php
$conn = sqlsrv_connect($server, [
    'Database' => $database,
    'UID' => $user,
    'PWD' => $password,
    'ConnectionPooling' => false,
]);
```

With PDO_SQLSRV, add `ConnectionPooling=0` to the DSN:

```php
$pdo = new PDO(
    "sqlsrv:Server=$server;Database=$database;ConnectionPooling=0",
    $user,
    $password
);
```

Each call opens a new physical connection, and closing the connection disconnects it instead of returning it to the pool.

When you omit `ConnectionPooling` or set it to `true`, the driver reuses a pooled connection with the same connection string if one exists, and creates a new connection if none does.

When the driver manager reuses a connection, it resets the session. Temporary tables, `SET` options, and the session language from the previous use don't carry over.

MARS is on by default. With MARS and pooling both on, resetting the connection takes longer on the first query, and the driver might not apply the query timeout to that first query. Later queries use the timeout. To turn MARS off, see [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md).

### Linux and macOS

The `ConnectionPooling` connection option has no effect. The drivers read the `Pooling` value from the `[ODBC]` section of `odbcinst.ini` instead. When it's `Yes`, every connection in the process is pooled, including connections that set `ConnectionPooling` to `false`.

To turn pooling on, set `Pooling=Yes` in the `[ODBC]` section and a positive `CPTimeout`, in seconds, in the driver section:

```ini
[ODBC]
Pooling=Yes

[ODBC Driver 18 for SQL Server]
Description=Microsoft ODBC Driver 18 for SQL Server
Driver=/opt/microsoft/msodbcsql18/lib64/libmsodbcsql-18.7.so.1.1
UsageCount=1
CPTimeout=120
```

Use the `Driver` path that the ODBC installer wrote to your `odbcinst.ini`. To find the file, run `odbcinst -j`. To turn pooling off, set `Pooling=No` or remove the line. Restart the PHP process, for example PHP-FPM, for the change to take effect.

> [!IMPORTANT]
> unixODBC doesn't reset the session when it reuses a pooled connection. Temporary tables and `SET` options such as `SET LANGUAGE` from the previous use carry over to the next connection. If SQLSRV closes a connection with a transaction open, the driver rolls the transaction back, but the connection stays in manual-commit mode. The next `sqlsrv_connect()` call in the same PHP process that gets the pooled connection runs its statements in a transaction, and the driver rolls them back when that connection closes. `sqlsrv_rollback()` and `sqlsrv_commit()` turn autocommit back on. PDO_SQLSRV rolls back an open transaction and turns autocommit back on when the `PDO` object is destroyed. Drop temporary tables, restore `SET` options, and commit or roll back before you close a connection that might return to the pool.

Run the cleanup right before you close the connection. Replace `#work` with your temporary table names, and `us_english` with the language your application expects. SQLSRV has no function that reports an open transaction, so `$inTransaction` is a flag that your code sets after `sqlsrv_begin_transaction()` and clears after `sqlsrv_commit()` or `sqlsrv_rollback()`. With SQLSRV:

```php
if ($inTransaction) {
    sqlsrv_rollback($conn);
}
sqlsrv_query($conn, 'DROP TABLE IF EXISTS #work; SET LANGUAGE us_english;');
sqlsrv_close($conn);
```

With PDO_SQLSRV:

```php
if ($pdo->inTransaction()) {
    $pdo->rollBack();
}
$pdo->exec('DROP TABLE IF EXISTS #work; SET LANGUAGE us_english;');
$pdo = null;
```

The next connection that reuses the pooled connection starts without the temporary table, the transaction, or the changed language.

Use unixODBC 2.3.7 and later versions with pooling.

#### PDO_ODBC turns on pooling for the whole process

Some PHP builds include the PDO_ODBC extension, for example the Homebrew PHP package on macOS. When PHP loads PDO_ODBC, its `pdo_odbc.connection_pooling` setting defaults to `strict`, which turns on unixODBC pooling for every ODBC connection in the process, including SQLSRV and PDO_SQLSRV connections. Connections are then pooled even when `odbcinst.ini` has no `Pooling` line or sets `Pooling=No`.

To check, run:

```bash
php -i | grep "ODBC Connection Pooling"
```

If the output is `ODBC Connection Pooling => Enabled, strict matching` or `Enabled, relaxed matching`, PDO_ODBC pools your connections. To make the `odbcinst.ini` `Pooling` setting control pooling again, add this line to `php.ini` and restart the PHP process:

```ini
pdo_odbc.connection_pooling=off
```

PHP reads this setting only at startup, so `ini_set()` doesn't change it.

## Pooling with access tokens

When a connection uses the `AccessToken` option, the driver adds a hash of the token to the `APP` keyword in the connection string. The driver manager matches pooled connections by connection string, so connections with different tokens don't share a pooled connection. If you also set `APP`, the server still reports your `APP` value as the program name. This behavior was introduced in version 5.13.1.

## Check whether a connection was reused

Each program opens a connection, reads the connection's start time from `sys.dm_exec_connections`, creates a temporary table, and closes the connection. It then opens a second connection with the same options and reads the start time again. The same start time means the driver manager reused the physical connection. The temporary table shows whether the session was reset.

Reading `sys.dm_exec_connections` requires `VIEW SERVER PERFORMANCE STATE` on SQL Server 2022 and later versions, and `VIEW SERVER STATE` on earlier versions and Azure SQL Managed Instance. On Azure SQL Database, it requires `VIEW DATABASE STATE` or membership in the `##MS_ServerStateReader##` server role. Run the examples as a login that has that permission. For details, see [sys.dm_exec_connections](../../relational-databases/system-dynamic-management-objects/sys-dm-exec-connections-transact-sql.md#permissions).

Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Run each program with `php -d zend.exception_ignore_args=1` so exception traces omit credentials.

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

Save this program as `pool-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 pool-sqlsrv.php`.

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
    'LoginTimeout' => 30,
    'CharacterSet' => 'UTF-8',
    'ConnectionPooling' => true,
];
$probe = "SELECT CONVERT(varchar(30), connect_time, 126) AS ConnectTime,
    CASE WHEN OBJECT_ID('tempdb..#marker') IS NULL THEN 'no' ELSE 'yes' END AS MarkerExists
    FROM sys.dm_exec_connections WHERE session_id = @@SPID AND parent_connection_id IS NULL";

$results = [];
foreach ([1, 2] as $attempt) {
    $conn = sqlsrv_connect($config['SQL_SERVER'], $options);
    if ($conn === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    try {
        $stmt = sqlsrv_query($conn, $probe);
        if ($stmt === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        $row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
        sqlsrv_free_stmt($stmt);
        if (!is_array($row)) {
            throw new RuntimeException('The query returned no rows.');
        }
        $results[$attempt] = $row;
        if ($attempt === 1 && sqlsrv_query($conn, 'CREATE TABLE #marker (id int)') === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
    } finally {
        sqlsrv_close($conn);
    }
}

$reused = $results[1]['ConnectTime'] === $results[2]['ConnectTime'] ? 'yes' : 'no';
echo "sqlsrv: physical connection reused: $reused\n";
echo "sqlsrv: #marker after reconnect: {$results[2]['MarkerExists']}\n";
```

### PDO_SQLSRV example

Save this program as `pool-pdo.php`. Run `php -d zend.exception_ignore_args=1 pool-pdo.php`.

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
    . ';Driver={ODBC Driver 18 for SQL Server};Encrypt=yes;LoginTimeout=30;ConnectionPooling=1';
$probe = "SELECT CONVERT(varchar(30), connect_time, 126) AS ConnectTime,
    CASE WHEN OBJECT_ID('tempdb..#marker') IS NULL THEN 'no' ELSE 'yes' END AS MarkerExists
    FROM sys.dm_exec_connections WHERE session_id = @@SPID AND parent_connection_id IS NULL";

$results = [];
foreach ([1, 2] as $attempt) {
    $pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']), [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);
    try {
        $results[$attempt] = $pdo->query($probe)->fetch(PDO::FETCH_ASSOC);
        if ($attempt === 1) {
            $pdo->exec('CREATE TABLE #marker (id int)');
        }
    } finally {
        $pdo = null;
    }
}

$reused = $results[1]['ConnectTime'] === $results[2]['ConnectTime'] ? 'yes' : 'no';
echo "pdo_sqlsrv: physical connection reused: $reused\n";
echo "pdo_sqlsrv: #marker after reconnect: {$results[2]['MarkerExists']}\n";
```

### Check the results

The output depends on the operating system and the pooling configuration:

| Configuration | `physical connection reused` | `#marker after reconnect` |
| --- | --- | --- |
| Windows, default | `yes` | `no` |
| Windows, `ConnectionPooling` set to `false` | `no` | `no` |
| Linux, default `odbcinst.ini` | `no` | `no` |
| Linux, `Pooling=Yes` in `odbcinst.ini` | `yes` | `yes` |
| macOS with Homebrew PHP, `pdo_odbc.connection_pooling` at its default | `yes` | `yes` |
| macOS with Homebrew PHP, `pdo_odbc.connection_pooling=off`, default `odbcinst.ini` | `no` | `no` |

On Windows with the default configuration, the SQLSRV program prints:

```output
sqlsrv: physical connection reused: yes
sqlsrv: #marker after reconnect: no
```

The PDO_SQLSRV program prints the same lines with the `pdo_sqlsrv` prefix.

<a id="remarks"></a>

## Troubleshoot connection pooling

| Symptom | Cause | Fix |
| --- | --- | --- |
| On Linux or macOS, `ConnectionPooling` doesn't change anything. | unixODBC ignores the connection option. The drivers read `Pooling` from `odbcinst.ini`. | Set `Pooling` in the `[ODBC]` section of `odbcinst.ini` and restart the PHP process. |
| On Linux or macOS, connections are pooled even though `odbcinst.ini` doesn't turn on `Pooling`. | PHP loads the PDO_ODBC extension, which turns on pooling for the whole process. | Set `pdo_odbc.connection_pooling=off` in `php.ini` and restart the PHP process. |
| On Linux or macOS, a temporary table, `SET` option, or SQLSRV transaction appears in a new connection. | unixODBC reused a pooled connection without resetting it. | Clean up session state before you close the connection, or turn pooling off. |
| Connections aren't reused. | The connection strings differ, for example in the user name, database, or option order, or the connections run in different PHP processes. | Build the connection options the same way for every connection. Pooled connections are shared only within one process. |
| The first query on a pooled connection exceeds its query timeout. | MARS is on, and resetting the connection takes longer on the first query. | Allow for it, or turn MARS off. |

## Related content

- [Connection options](connection-options.md)
- [Multiple Active Result Sets (MARS)](how-to-disable-multiple-active-resultsets-mars.md)
- [Performance tuning](performance-tuning-php-sql-driver.md#enable-connection-pooling)
- [Driver Manager connection pooling](../../odbc/reference/develop-app/driver-manager-connection-pooling.md)