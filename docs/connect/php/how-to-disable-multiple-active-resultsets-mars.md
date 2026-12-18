---
title: "Multiple Active Result Sets (MARS) with the PHP Drivers for SQL Server"
description: "Learn how Multiple Active Result Sets (MARS) works in the SQLSRV and PDO_SQLSRV extensions, when to turn it off, and what errors to expect when a statement has pending results."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "multiple active result sets, disabling"
  - "MARS, disabling"
  - "MARS, PHP"
---
# Multiple Active Result Sets (MARS) with the PHP drivers

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

Multiple Active Result Sets (MARS) lets one connection run a new query while an earlier statement still has rows to read. Without MARS, the connection must finish or discard every pending result before it runs anything else.

## Default behavior

Both the SQLSRV and PDO_SQLSRV extensions turn MARS on unless the connection sets `MultipleActiveResultSets` to `false`. The extensions add `MARS_Connection={Yes}` to the ODBC connection string themselves, in [source/shared/core_conn.cpp](https://github.com/microsoft/msphpsql/blob/v5.14.0/source/shared/core_conn.cpp).

With MARS on, these patterns work on one connection:

- Read rows from one statement and run a lookup query for each row.
- Keep a forward-only statement open while an update or insert runs.

Each active statement is a separate request on the server. MARS interleaves the requests on one connection. It doesn't run them in parallel. For parallel work, open more connections.

## When to turn MARS off

| Situation | What to do |
| --- | --- |
| The target is Microsoft Fabric Data Warehouse. | Set `MultipleActiveResultSets` to `false`. Fabric Data Warehouse doesn't support MARS. With MARS on, the connection fails. SQLSRV reports `IMSSP` code `-131`, and PDO_SQLSRV reports `IMSSP` code `-107`, both with the message `The ODBC operation failed. Diagnostic information is not available from the driver.` For more information, see [Warehouse connectivity](/fabric/data-warehouse/connectivity#considerations-and-limitations). |
| The code always reads every row, or frees each statement, before it runs the next query. | MARS isn't needed. Turning it off makes any statement that's left open fail fast instead of staying open. |
| The code reads from one statement while it runs another. | Keep MARS on, or use a client-side buffered cursor for the first statement. A buffered cursor reads every row when the statement runs, so the connection is free for the next query. |

Fabric SQL database and SQL Server accept connections with MARS on or off.

<a id="procedure"></a>
<a id="to-disable-mars-support"></a>

## Turn MARS off

To turn MARS off, set `MultipleActiveResultSets` to `false` when you connect. The snippets in this article use `$server`, `$database`, `$user`, and `$password`, which come from protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process).

- **SQLSRV:** add `'MultipleActiveResultSets' => false` to the options array of [sqlsrv_connect](sqlsrv-connect.md).

  ```php
  $conn = sqlsrv_connect($server, [
      'Database' => $database,
      'UID' => $user,
      'PWD' => $password,
      'MultipleActiveResultSets' => false,
  ]);
  ```

- **PDO_SQLSRV:** add `MultipleActiveResultSets=false` to the data source name (DSN) of [PDO::__construct](pdo-construct.md).

  ```php
  $dsn = "sqlsrv:Server=$server;Database=$database;MultipleActiveResultSets=false";
  $pdo = new PDO($dsn, $user, $password, [
      PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
  ]);
  ```

To turn MARS back on, set the option to `true` or remove it.

## Errors when a statement has pending results

With MARS off, a query that runs while another statement still has unread rows fails. The extension catches the condition before it sends the query.

| Extension | Result | SQLSTATE | Code |
| --- | --- | --- | --- |
| SQLSRV | `sqlsrv_query` or `sqlsrv_execute` returns `false`. The first entry in `sqlsrv_errors()` has the extension error. A second entry has the ODBC error `HY000`, `Connection is busy with results for another command`. | `IMSSP` | `-44` |
| PDO_SQLSRV | `PDO::query`, `PDO::exec`, or `PDOStatement::execute` throws `PDOException`. `getCode()` returns `IMSSP`. | `IMSSP` | `-61` |

Both report this message:

```output
The connection cannot process this operation because there is a statement with pending results.  To make the connection available for other queries, either fetch all results or cancel or free the statement.  For more information, see the product documentation about the MultipleActiveResultSets connection option.
```

To detect the error in SQLSRV, check the first entry in `sqlsrv_errors()` when the query returns `false`:

```php
$second = sqlsrv_query($conn, 'SELECT 1 AS ok');
if ($second === false) {
    $error = sqlsrv_errors()[0];
    echo "{$error['SQLSTATE']} {$error['code']}\n"; // IMSSP -44
}
```

In PDO_SQLSRV, catch `PDOException` and read `errorInfo`:

```php
try {
    $pdo->query('SELECT 1 AS ok')->fetchAll();
} catch (PDOException $e) {
    echo "{$e->errorInfo[0]} {$e->errorInfo[1]}\n"; // IMSSP -61
}
```

The failed query doesn't affect the open statement. It can still return its remaining rows. To free the connection without MARS, do one of these things before the next query:

- Read every row from the open statement. If the statement returns more than one result set, read every result set, too.

  ```php
  // SQLSRV
  do {
      while (sqlsrv_fetch($stmt) === true) {
      }
  } while (sqlsrv_next_result($stmt) === true);
  // PDO_SQLSRV
  $stmt->fetchAll();
  while ($stmt->nextRowset()) {
      $stmt->fetchAll();
  }
  ```

- Free it. In SQLSRV, call [sqlsrv_free_stmt](sqlsrv-free-stmt.md) or [sqlsrv_cancel](sqlsrv-cancel.md). In PDO_SQLSRV, call [PDOStatement::closeCursor](pdostatement-closecursor.md) or set the statement variable to `null`.

  ```php
  // SQLSRV
  sqlsrv_free_stmt($stmt);
  // PDO_SQLSRV
  $stmt->closeCursor();
  ```

- Run it with a client-side buffered cursor. In SQLSRV, pass `'Scrollable' => SQLSRV_CURSOR_CLIENT_BUFFERED`. In PDO_SQLSRV, prepare it with `PDO::ATTR_CURSOR => PDO::CURSOR_SCROLL` and `PDO::SQLSRV_ATTR_CURSOR_SCROLL_TYPE => PDO::SQLSRV_CURSOR_BUFFERED`. For more information, see [Cursor types (SQLSRV driver)](cursor-types-sqlsrv-driver.md) and [Cursor types (PDO_SQLSRV driver)](cursor-types-pdo-sqlsrv-driver.md).

  ```php
  // SQLSRV
  $stmt = sqlsrv_query($conn, $sql, [], ['Scrollable' => SQLSRV_CURSOR_CLIENT_BUFFERED]);
  // PDO_SQLSRV
  $stmt = $pdo->prepare($sql, [
      PDO::ATTR_CURSOR => PDO::CURSOR_SCROLL,
      PDO::SQLSRV_ATTR_CURSOR_SCROLL_TYPE => PDO::SQLSRV_CURSOR_BUFFERED,
  ]);
  $stmt->execute();
  ```

## Run the examples

Each program connects twice, once with MARS on and once with MARS off. Each time, it reads one row, runs a second query on the same connection, and then reads the remaining rows. Supply `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` through protected configuration, as described in [Encryption and certificate validation](encryption-certificate-validation.md#prepare-the-php-process). Run each program with `php -d zend.exception_ignore_args=1` so exception traces omit credentials.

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

Save this program as `mars-sqlsrv.php`. Run `php -d zend.exception_ignore_args=1 mars-sqlsrv.php`.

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
$peopleQuery = "SELECT FirstName, LastName
    FROM (VALUES (N'Terri', N'Duffy'), (N'Roberto', N'Tamburello'), (N'Rob', N'Walters')) AS p(FirstName, LastName)
    ORDER BY LastName";

foreach ([true, false] as $mars) {
    $label = $mars ? 'MARS on' : 'MARS off';
    $conn = sqlsrv_connect($config['SQL_SERVER'], [
        'Driver' => 'ODBC Driver 18 for SQL Server',
        'Database' => $escape($config['SQL_DATABASE']),
        'UID' => $escape($config['SQL_USER']),
        'PWD' => $escape($config['SQL_PASSWORD']),
        'Encrypt' => true,
        'LoginTimeout' => 30,
        'CharacterSet' => 'UTF-8',
        'MultipleActiveResultSets' => $mars,
    ]);
    if ($conn === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }

    $people = null;
    $second = null;
    try {
        $people = sqlsrv_query($conn, $peopleQuery);
        if ($people === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        $row = sqlsrv_fetch_array($people, SQLSRV_FETCH_ASSOC);
        if (!is_array($row)) {
            throw new RuntimeException('The query returned no rows.');
        }
        echo "$label: first row {$row['FirstName']} {$row['LastName']}\n";

        $second = sqlsrv_query($conn, 'SELECT 1 AS ok');
        if ($second === false) {
            $error = sqlsrv_errors()[0];
            echo "$label: second query failed with {$error['SQLSTATE']} {$error['code']}\n";
        } else {
            echo "$label: second query ran\n";
        }

        $remaining = [];
        while (is_array($row = sqlsrv_fetch_array($people, SQLSRV_FETCH_ASSOC))) {
            $remaining[] = "{$row['FirstName']} {$row['LastName']}";
        }
        if ($row === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        echo "$label: remaining rows " . implode(', ', $remaining) . "\n";
    } finally {
        if (is_resource($second)) {
            sqlsrv_free_stmt($second);
        }
        if (is_resource($people)) {
            sqlsrv_free_stmt($people);
        }
        sqlsrv_close($conn);
    }
}
```

### PDO_SQLSRV example

Save this program as `mars-pdo.php`. Run `php -d zend.exception_ignore_args=1 mars-pdo.php`.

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
$peopleQuery = "SELECT FirstName, LastName
    FROM (VALUES (N'Terri', N'Duffy'), (N'Roberto', N'Tamburello'), (N'Rob', N'Walters')) AS p(FirstName, LastName)
    ORDER BY LastName";

foreach ([true, false] as $mars) {
    $label = $mars ? 'MARS on' : 'MARS off';
    $dsn = 'sqlsrv:Server=' . $config['SQL_SERVER']
        . ';Database=' . $escape($config['SQL_DATABASE'])
        . ';Driver={ODBC Driver 18 for SQL Server};Encrypt=yes;LoginTimeout=30'
        . ';MultipleActiveResultSets=' . ($mars ? 'true' : 'false');
    $pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']), [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);

    $people = $pdo->query($peopleQuery);
    $row = $people->fetch(PDO::FETCH_ASSOC);
    if (!is_array($row)) {
        throw new RuntimeException('The query returned no rows.');
    }
    echo "$label: first row {$row['FirstName']} {$row['LastName']}\n";

    try {
        $pdo->query('SELECT 1 AS ok')->fetchAll();
        echo "$label: second query ran\n";
    } catch (PDOException $e) {
        echo "$label: second query failed with {$e->errorInfo[0]} {$e->errorInfo[1]}\n";
    }

    $remaining = [];
    while (is_array($row = $people->fetch(PDO::FETCH_ASSOC))) {
        $remaining[] = "{$row['FirstName']} {$row['LastName']}";
    }
    echo "$label: remaining rows " . implode(', ', $remaining) . "\n";
    $people = null;
    $pdo = null;
}
```

### Check the results

The SQLSRV program prints:

```output
MARS on: first row Terri Duffy
MARS on: second query ran
MARS on: remaining rows Roberto Tamburello, Rob Walters
MARS off: first row Terri Duffy
MARS off: second query failed with IMSSP -44
MARS off: remaining rows Roberto Tamburello, Rob Walters
```

The PDO_SQLSRV program prints `IMSSP -61` in place of `IMSSP -44`.

## Troubleshoot MARS

| Symptom | Cause | Fix |
| --- | --- | --- |
| SQLSRV `IMSSP` `-44` or PDO_SQLSRV `IMSSP` `-61` on a query | MARS is off, and another statement on the connection has unread rows. | Read or free the open statement, use a client-side buffered cursor, or turn MARS on. |
| SQLSRV `IMSSP` `-131` or PDO_SQLSRV `IMSSP` `-107` when connecting to Fabric Data Warehouse | Fabric Data Warehouse doesn't support MARS, and both extensions turn it on by default. | Set `MultipleActiveResultSets` to `false`. |
| SQLSRV `IMSSP` `-1`, `Invalid option MARS was passed to sqlsrv_connect.`, or PDO_SQLSRV `IMSSP` `-42`, `An invalid keyword 'MARS' was specified in the DSN string.` | The option name is wrong. The extensions accept `MultipleActiveResultSets`, not the ODBC keyword `MARS_Connection` or the abbreviation `MARS`. | Use `MultipleActiveResultSets`. |

## Related content

- [Connection options](connection-options.md)
- [Cursor types (SQLSRV driver)](cursor-types-sqlsrv-driver.md)
- [Cursor types (PDO_SQLSRV driver)](cursor-types-pdo-sqlsrv-driver.md)
- [Connect to Microsoft SQL from PHP](connecting-to-the-server.md)
