---
title: "High Availability and Disaster Recovery with the PHP Drivers for SQL Server"
description: "Connect PHP applications to availability groups, failover cluster instances, and Azure SQL with MultiSubnetFailover, ApplicationIntent, and connection resiliency."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/17/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ms.custom: sfi-ropc-nochange
ai-usage: ai-assisted
---
# High availability and disaster recovery with the PHP drivers

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

The [!INCLUDE[ssDriverPHP](../../includes/ssdriverphp_md.md)] connect to an availability group listener or a failover cluster instance the same way they connect to a single server: place the listener or cluster network name in the `Server` value. Three connection options control how the connection behaves when the target fails over or has readable replicas:

| Option | What it does | Default |
| --- | --- | --- |
| `MultiSubnetFailover` | Tries every IP address that DNS returns in parallel, and uses the first one that answers. | `false` |
| `ApplicationIntent` | Declares a read-only workload, so an availability group listener can route the connection to a readable secondary replica. | `ReadWrite` |
| `ConnectRetryCount` and `ConnectRetryInterval` | Let ODBC restore a broken idle connection. | `1` and `10` |

The PHP extensions pass these options to the Microsoft ODBC Driver for SQL Server. ODBC implements the behavior. For the full list of options, see [Connection options](connection-options.md).

## Use MultiSubnetFailover

Set `MultiSubnetFailover` to `true` when the target is an availability group listener, a failover cluster instance, Azure SQL Database, Azure SQL Managed Instance, or SQL database in Microsoft Fabric. The driver tries Transmission Control Protocol (TCP) connections to all resolved IP addresses in parallel and uses the first connection that succeeds. When DNS resolves to one address, the option doesn't add connection attempts, so it's safe on single-IP targets.

| API | How to set it |
| --- | --- |
| SQLSRV | `'MultiSubnetFailover' => true` in the [sqlsrv_connect](sqlsrv-connect.md) options array. |
| PDO_SQLSRV | `MultiSubnetFailover=yes` in the [PDO::__construct](pdo-construct.md) data source name (DSN). |

In the snippets in this article, `$server`, `$database`, `$user`, and `$password` hold values that the application reads from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Set `$server` to the availability group listener or the cluster network name:

```php
// SQLSRV
$options = [
    'Database' => $database,
    'UID' => $user,
    'PWD' => $password,
    'Encrypt' => true,
    'MultiSubnetFailover' => true,
];
$conn = sqlsrv_connect($server, $options);

// PDO_SQLSRV
$dsn = "sqlsrv:Server=$server;Database=$database;Encrypt=yes;MultiSubnetFailover=yes";
$pdo = new PDO($dsn, $user, $password);
```

The later snippets add keys to `$options` or append keywords to `$dsn` before the connect call.

The drivers accept `true`, `1`, or `yes`, in any case. They treat any other value as `false` and don't report an error, so a misspelled value such as `ture` silently turns the option off.

A failover breaks every open connection to the old primary. The application must open a new connection to continue working. For when to retry, see [Retry after a failover](#retry-after-a-failover).

`MultiSubnetFailover` has these limits:

- It works only over TCP.
- Connecting to a SQL Server instance configured with more than 64 IP addresses fails.
- It doesn't work with database mirroring. For more information, see [Upgrade from database mirroring to multi-subnet clusters](#upgrade-from-database-mirroring-to-multi-subnet-clusters).

For [Azure SQL Database serverless](/azure/azure-sql/database/serverless-tier-overview) with auto-pause enabled, set `LoginTimeout` to at least 60 seconds. An auto-paused database resumes on the first connection attempt, and that attempt can fail with error 40613 while the database resumes, so the application must retry. For more information, see [Auto-pause and auto-resume](/azure/azure-sql/database/serverless-tier-auto-pause-resume).

```php
// SQLSRV
$options['LoginTimeout'] = 60;

// PDO_SQLSRV
$dsn .= ';LoginTimeout=60';
```

For more information about availability groups, see [What is an Always On availability group?](../../database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server.md)

## Transparent Network IP Resolution (TNIR)

Transparent Network IP Resolution (TNIR) is the ODBC driver's older multi-IP fallback. The `TransparentNetworkIPResolution` connection option controls it, and it's on by default.

When `MultiSubnetFailover` is `true`, the driver tries all resolved IP addresses in parallel, and `TransparentNetworkIPResolution` doesn't affect the connection sequence. Set `MultiSubnetFailover` for the targets listed in the previous section, and you don't need to set TNIR.

For the complete interaction between TNIR and `MultiSubnetFailover`, see [Using Transparent Network IP Resolution with the ODBC Driver](../odbc/using-transparent-network-ip-resolution.md).

<a id="upgrading-to-use-multi-subnet-clusters-from-database-mirroring"></a>

## Upgrade from database mirroring to multi-subnet clusters

Database mirroring uses the `Failover_Partner` connection option, or its alias `FailoverPartner`, to name the mirror server. ODBC supports this option only on Windows.

To move a PHP application from database mirroring to an availability group:

1. Remove `Failover_Partner` from the connection options.
1. Replace the server name with the availability group listener.
1. Set `MultiSubnetFailover` to `true`.

In this snippet, `$principal` and `$mirror` name the mirroring partners, and `$listener` names the availability group listener:

```php
// Before: database mirroring
$conn = sqlsrv_connect($principal, [
    'Database' => $database, 'UID' => $user, 'PWD' => $password, 'Encrypt' => true,
    'Failover_Partner' => $mirror,
]);
$dsn = "sqlsrv:Server=$principal;Database=$database;Encrypt=yes;Failover_Partner=$mirror";

// After: availability group listener
$conn = sqlsrv_connect($listener, [
    'Database' => $database, 'UID' => $user, 'PWD' => $password, 'Encrypt' => true,
    'MultiSubnetFailover' => true,
]);
$dsn = "sqlsrv:Server=$listener;Database=$database;Encrypt=yes;MultiSubnetFailover=yes";
```

Don't combine `MultiSubnetFailover=true` with `Failover_Partner`. The result depends on the client operating system:

| Client | Result |
| --- | --- |
| Windows | The connection fails in both APIs with SQLSTATE `IMH01`: `Connecting to a mirrored SQL Server instance using the MultiSubnetFailover connection option is not supported.` |
| Linux and macOS | ODBC doesn't recognize `Failover_Partner` and reports SQLSTATE `01S00`, `Invalid connection string attribute`. SQLSRV treats the warning as an error and `sqlsrv_connect` returns `false`. PDO_SQLSRV connects without mirroring. |

The driver also returns an error when `MultiSubnetFailover` is `true` and the server reports that it's part of a database mirroring pair. That condition happens when the connection targets a primary replica that uses database mirroring directly, instead of the availability group listener.

On Windows, if the connection uses `Failover_Partner` without `MultiSubnetFailover`, or with `MultiSubnetFailover=false`, the application uses database mirroring. On Linux and macOS, ODBC reports the same `01S00` warning whether or not `MultiSubnetFailover` is set, so `sqlsrv_connect` returns `false` and PDO_SQLSRV connects without mirroring.

[!INCLUDE[specify-application-intent_read-only-routing](~/includes/paragraph-content/specify-application-intent-read-only-routing.md)]

`ApplicationIntent` accepts `ReadWrite` or `ReadOnly`, in any case. Any other value fails the connection in both APIs with SQLSTATE `08001`: `Invalid value specified for connection string attribute 'ApplicationIntent'`.

To request a readable secondary replica, add `ApplicationIntent` before you connect:

```php
// SQLSRV
$options['ApplicationIntent'] = 'ReadOnly';

// PDO_SQLSRV
$dsn .= ';ApplicationIntent=ReadOnly';
```

## Check where a connection lands

`ApplicationIntent=ReadOnly` is a request, not a guarantee. A standalone server accepts the connection and gives it a read-write database. Through a listener without read-only routing, the connection goes to the primary replica. The primary accepts it only if its connection access allows all connections. If the primary allows only read-write connections, the connection fails. For more information, see [Types of client connections to replicas within an availability group](../../database-engine/availability-groups/windows/about-client-connection-access-to-availability-replicas-sql-server.md). To confirm where the connection landed, read `DATABASEPROPERTYEX(DB_NAME(), 'Updateability')`. A readable secondary replica reports `READ_ONLY`. A primary replica or standalone server reports `READ_WRITE`.

```php
$sql = "SELECT CAST(DATABASEPROPERTYEX(DB_NAME(), 'Updateability') AS nvarchar(20)) AS Updateability";

// SQLSRV
$stmt = sqlsrv_query($conn, $sql);
$row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
echo $row['Updateability'], "\n";

// PDO_SQLSRV
echo $pdo->query($sql)->fetchColumn(), "\n";
```

Each program connects with `MultiSubnetFailover` and `ApplicationIntent=ReadOnly` and prints the result. Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Set `SQL_SERVER` to the availability group listener. Run each program with `php -d zend.exception_ignore_args=1` so exception traces omit credentials.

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

Save this program as `intent-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 intent-sqlsrv.php`.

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
    'MultiSubnetFailover' => true,
    'ApplicationIntent' => 'ReadOnly',
]);
if ($conn === false) {
    throw new RuntimeException(print_r(sqlsrv_errors(), true));
}

$stmt = null;
try {
    $stmt = sqlsrv_query($conn, "SELECT CAST(DATABASEPROPERTYEX(DB_NAME(), 'Updateability') AS nvarchar(20)) AS Updateability");
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    $row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
    if (!is_array($row)) {
        throw new RuntimeException('The query returned no rows.');
    }
    echo "sqlsrv: Updateability {$row['Updateability']}\n";
} finally {
    if (is_resource($stmt)) {
        sqlsrv_free_stmt($stmt);
    }
    sqlsrv_close($conn);
}
```

### PDO_SQLSRV example

Save this program as `intent-pdo.php`. Run `php -d zend.exception_ignore_args=1 intent-pdo.php`.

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
    . ';MultiSubnetFailover=yes;ApplicationIntent=ReadOnly';
$pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']), [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
]);
try {
    $updateability = $pdo->query("SELECT CAST(DATABASEPROPERTYEX(DB_NAME(), 'Updateability') AS nvarchar(20))")->fetchColumn();
    echo "pdo_sqlsrv: Updateability $updateability\n";
} finally {
    $pdo = null;
}
```

### Check the results

Against a standalone SQL Server instance, the programs print:

```output
sqlsrv: Updateability READ_WRITE
pdo_sqlsrv: Updateability READ_WRITE
```

Through a listener with read-only routing configured for the database, they print `READ_ONLY`. If they print `READ_WRITE` through the listener, check that read-only routing is configured and that the database allows connections on the secondary replica.

## Connection resiliency

ODBC can restore a broken connection that was idle when it broke. `ConnectRetryCount` sets the number of reconnect attempts, from 0 to 255, with a default of 1. `ConnectRetryInterval` sets the seconds between attempts, from 1 to 60, with a default of 10. ODBC supports idle connection resiliency on SQL Server 2014 and later versions, Azure SQL Database, and SQL database in Fabric.

To try two reconnects, five seconds apart, add both keywords before you connect:

```php
// SQLSRV
$options['ConnectRetryCount'] = 2;
$options['ConnectRetryInterval'] = 5;

// PDO_SQLSRV
$dsn .= ';ConnectRetryCount=2;ConnectRetryInterval=5';
```

For the settings, the session states that prevent recovery, and runnable SQLSRV and PDO_SQLSRV examples, see [Idle connection resiliency](connection-resiliency.md). For the ODBC behavior and the `IMC01` to `IMC05` errors, see [Connection resiliency in the ODBC driver](../odbc/connection-resiliency.md).

### Retry after a failover

Idle connection resiliency doesn't cover every failure. The application needs its own retry when:

- The first connection attempt fails, for example while an availability group fails over or a serverless database resumes.
- A statement fails while it runs.
- The connection breaks inside a transaction. Determine whether the transaction committed before you run it again.
- Recovery fails with SQLSTATE `IMC`.

Retry only transient errors, wait longer between attempts, and stop after a fixed number of attempts. For a PDO_SQLSRV example, see [Production baseline for Azure SQL](microsoft-php-driver-for-sql-server.md#production-baseline-for-azure-sql).

## Troubleshoot

| Symptom | Cause | Fix |
| --- | --- | --- |
| SQLSTATE `IMH01` on Windows: `Connecting to a mirrored SQL Server instance using the MultiSubnetFailover connection option is not supported.` | The connection combines `MultiSubnetFailover=true` with `Failover_Partner`, or the server is part of a database mirroring pair. | Remove `Failover_Partner` and connect to the availability group listener. |
| SQLSTATE `08001`: `Invalid value specified for connection string attribute 'ApplicationIntent'` | `ApplicationIntent` has a value other than `ReadWrite` or `ReadOnly`. | Correct the value. |
| A failover takes longer than expected to reconnect. | `MultiSubnetFailover` is off or misspelled. With TNIR enabled, the driver waits on the first address before it tries the rest in parallel. With `TransparentNetworkIPResolution=Disabled`, it tries addresses one at a time. | Set `MultiSubnetFailover` to `true` or `yes`. |
| `ApplicationIntent=ReadOnly` connections land on the primary. | Read-only routing isn't configured, or `SQL_SERVER` names a replica instead of the listener. | Configure read-only routing and connect to the listener. |
| `ApplicationIntent=ReadOnly` connections through the listener fail. | Read-only routing isn't configured or has no readable secondary available, and the primary replica allows only read-write connections. | Configure read-only routing with a readable secondary, or remove `ApplicationIntent=ReadOnly`. |

## Related content

- [Connection options](connection-options.md)
- [Idle connection resiliency](connection-resiliency.md)
- [Connecting to the server](connecting-to-the-server.md)
- [Using Transparent Network IP Resolution with the ODBC Driver](../odbc/using-transparent-network-ip-resolution.md)
- [Configure read-only routing for an availability group](../../database-engine/availability-groups/windows/configure-read-only-routing-for-an-availability-group-sql-server.md)