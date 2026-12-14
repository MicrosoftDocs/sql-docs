---
title: "Automate Tests for PHP Apps That Use SQL Server"
description: "Write PHPUnit tests for the SQLSRV and PDO_SQLSRV drivers that read connection settings from environment variables, isolate data per test, assert on SQL Server errors, and run in GitHub Actions with a SQL Server service container."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/11/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "PHPUnit, PHP driver"
  - "testing, PHP driver"
  - "GitHub Actions, PHP driver"
---
# Automate tests for PHP apps that use SQL Server

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

This article builds a small PHPUnit project that tests database code written with the SQLSRV and PDO_SQLSRV drivers. The tests:

- Read the server, database, and credentials from environment variables.
- Keep each test's data isolated with a temporary table and a transaction that rolls back.
- Assert on the SQL Server error number and SQLSTATE, not on message text.
- Run in GitHub Actions against a SQL Server 2025 service container.

To run the same tests on your machine, start the containers in [Develop and test PHP apps with SQL Server containers](test-php-apps-sql-server-containers.md).

## Prerequisites

- PHP with the SQLSRV and PDO_SQLSRV drivers and ODBC Driver 18 for SQL Server. The Dockerfile in this article provides all three. [PHPUnit 13](https://docs.phpunit.de/en/13.5/installation.html) requires PHP 8.4.1 and later versions.
- [Composer](https://getcomposer.org/), to install PHPUnit. The Dockerfile in this article includes it.
- A SQL Server database and a login that the tests can connect to. The tests create only temporary tables, so the login needs no permissions beyond connecting to the database. `setup.sql` from [Develop and test PHP apps with SQL Server containers](test-php-apps-sql-server-containers.md#start-sql-server) creates the `AppTest` database and the `php_app` login, and a second command adds `php_app` as a user in `AppTest`. Copy `setup.sql` into the project folder.
- To run the tests on your machine, Docker Engine and a Bash shell. On an ARM64 host, use the Azure SQL Database container from that article. The commands in this article use Bash syntax. On Windows, run them in a Windows Subsystem for Linux (WSL) shell. The GitHub Actions workflow needs neither.

## Project layout

```text
.
├── .github/
│   └── workflows/
│       └── tests.yml
├── tests/
│   ├── PdoSqlsrvTest.php
│   └── SqlsrvTest.php
├── composer.json
├── composer.lock
├── Dockerfile
├── phpunit.xml
└── setup.sql
```

## Add PHPUnit

Save this file as `composer.json` in the project folder. It declares both drivers as platform requirements, so `composer install` fails early on a PHP build that's missing either one.

```json
{
    "require": {
        "php": ">=8.4.1",
        "ext-pdo_sqlsrv": "*",
        "ext-sqlsrv": "*"
    },
    "require-dev": {
        "phpunit/phpunit": "^13.5"
    }
}
```

Save this file as `phpunit.xml` in the project folder. It loads the Composer autoloader and runs every test in the `tests` folder. `failOnWarning` and `failOnRisky` fail the run when a test raises a PHP warning or asserts nothing.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true"
         failOnWarning="true"
         failOnRisky="true">
    <testsuites>
        <testsuite name="database">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

You install PHPUnit when you [run the tests locally](#run-the-tests-locally).

## Isolate data in each test

PHPUnit calls `setUp()` before each test method and `tearDown()` after it. The test classes in this article use those methods to give every test a clean, private table:

1. `setUp()` opens a new connection and creates the temporary table `#Person`. A local temporary table is visible only to the connection that created it, so tests can't see each other's rows.
1. `setUp()` then starts a transaction.
1. `tearDown()` rolls back the transaction, drops `#Person`, and closes the connection. The rollback doesn't remove `#Person`, because `setUp()` created the table before the transaction started. With [unixODBC connection pooling](connection-pooling-microsoft-drivers-for-php-for-sql-server.md#linux-and-macos), the session and its temporary tables survive the close, so the next test's `CREATE TABLE` would fail with error 2714 if the table weren't dropped.

The rollback matters when the code under test writes to permanent tables. Changes inside the transaction never commit, so the database stays as it was before the test. Code that commits its own transaction or uses a separate connection escapes this rollback. Test that code against a disposable database instead, such as the container in this article's workflow.

## Read connection settings from the environment

Both test classes read `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` and throw an exception when one is missing. PHPUnit reports that exception as a test error that names the variable. The values are wrapped in braces so that a password with `;` or `}` can't change the connection string. For more information about these keywords, see [Connection options](connection-options.md).

The connections set `TrustServerCertificate` because the database container uses a self-signed certificate. Don't copy that setting to production connections. For more information, see [Encryption and certificate validation from PHP](encryption-certificate-validation.md).

## Assert on errors

Assert on the SQL Server error number and SQLSTATE. Message text can change between versions and languages. Duplicate key error 2627 with SQLSTATE `23000` is a reliable example. For how each API reports errors, see [Handle errors and warnings](handling-errors-and-warnings.md).

- **SQLSRV:** the failing call returns `false`. `sqlsrv_errors(SQLSRV_ERR_ERRORS)` returns an array of errors. Each error has `SQLSTATE` as a string and `code` as an integer.
- **PDO_SQLSRV:** PDO throws `PDOException` by default since PHP 8.0. `errorInfo[0]` is the SQLSTATE, and `errorInfo[1]` is the SQL Server error number as an integer. Call `$this->fail()` after the statement that should throw, so the test fails if it doesn't.

## Write the SQLSRV tests

Save this file as `tests/SqlsrvTest.php`:

```php
<?php

use PHPUnit\Framework\TestCase;

final class SqlsrvTest extends TestCase
{
    /** @var resource */
    private $conn;

    protected function setUp(): void
    {
        $config = [];
        foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD'] as $name) {
            $value = getenv($name);
            if ($value === false || $value === '') {
                throw new RuntimeException("Set $name before running the tests.");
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
            'TrustServerCertificate' => true,
            'LoginTimeout' => 30,
            'CharacterSet' => 'UTF-8',
        ]);
        if ($conn === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        $this->conn = $conn;

        $this->exec('CREATE TABLE #Person (
            BusinessEntityID int NOT NULL PRIMARY KEY,
            FirstName nvarchar(50) NOT NULL,
            LastName nvarchar(50) NOT NULL)');
        if (!sqlsrv_begin_transaction($this->conn)) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
    }

    protected function tearDown(): void
    {
        sqlsrv_rollback($this->conn);
        sqlsrv_query($this->conn, 'DROP TABLE IF EXISTS #Person');
        sqlsrv_close($this->conn);
    }

    private function exec(string $sql, array $params = [])
    {
        $stmt = sqlsrv_query($this->conn, $sql, $params);
        if ($stmt === false) {
            throw new RuntimeException(print_r(sqlsrv_errors(), true));
        }
        return $stmt;
    }

    public function testConnectsToConfiguredDatabase(): void
    {
        $row = sqlsrv_fetch_array($this->exec('SELECT DB_NAME() AS DatabaseName'), SQLSRV_FETCH_ASSOC);

        $this->assertSame(getenv('SQL_DATABASE'), $row['DatabaseName']);
    }

    public function testInsertedRowRoundTrips(): void
    {
        $this->exec('INSERT INTO #Person VALUES (?, ?, ?)', [285, 'Syed', 'Abbas']);

        $row = sqlsrv_fetch_array(
            $this->exec('SELECT FirstName, LastName FROM #Person WHERE BusinessEntityID = ?', [285]),
            SQLSRV_FETCH_ASSOC
        );

        $this->assertSame(['FirstName' => 'Syed', 'LastName' => 'Abbas'], $row);
    }

    public function testDuplicateKeyReturnsError2627(): void
    {
        $this->exec('INSERT INTO #Person VALUES (?, ?, ?)', [285, 'Syed', 'Abbas']);

        $result = sqlsrv_query($this->conn, 'INSERT INTO #Person VALUES (?, ?, ?)', [285, 'Syed', 'Abbas']);
        $errors = sqlsrv_errors(SQLSRV_ERR_ERRORS);

        $this->assertFalse($result);
        $this->assertSame('23000', $errors[0]['SQLSTATE']);
        $this->assertSame(2627, $errors[0]['code']);
    }
}
```

## Write the PDO_SQLSRV tests

Save this file as `tests/PdoSqlsrvTest.php`:

```php
<?php

use PHPUnit\Framework\TestCase;

final class PdoSqlsrvTest extends TestCase
{
    private PDO $pdo;

    protected function setUp(): void
    {
        $config = [];
        foreach (['SQL_SERVER', 'SQL_DATABASE', 'SQL_USER', 'SQL_PASSWORD'] as $name) {
            $value = getenv($name);
            if ($value === false || $value === '') {
                throw new RuntimeException("Set $name before running the tests.");
            }
            $config[$name] = $value;
        }
        $escape = static fn(string $value): string => '{' . str_replace('}', '}}', $value) . '}';

        $dsn = 'sqlsrv:Driver={ODBC Driver 18 for SQL Server}'
            . ';Server=' . $escape($config['SQL_SERVER'])
            . ';Database=' . $escape($config['SQL_DATABASE'])
            . ';Encrypt=yes;TrustServerCertificate=yes;LoginTimeout=30';
        $this->pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']));

        $this->pdo->exec('CREATE TABLE #Person (
            BusinessEntityID int NOT NULL PRIMARY KEY,
            FirstName nvarchar(50) NOT NULL,
            LastName nvarchar(50) NOT NULL)');
        $this->pdo->beginTransaction();
    }

    protected function tearDown(): void
    {
        if ($this->pdo->inTransaction()) {
            $this->pdo->rollBack();
        }
        $this->pdo->exec('DROP TABLE IF EXISTS #Person');
        unset($this->pdo);
    }

    public function testConnectsToConfiguredDatabase(): void
    {
        $databaseName = $this->pdo->query('SELECT DB_NAME()')->fetchColumn();

        $this->assertSame(getenv('SQL_DATABASE'), $databaseName);
    }

    public function testInsertedRowRoundTrips(): void
    {
        $this->pdo->prepare('INSERT INTO #Person VALUES (?, ?, ?)')->execute([285, 'Syed', 'Abbas']);

        $stmt = $this->pdo->prepare('SELECT FirstName, LastName FROM #Person WHERE BusinessEntityID = ?');
        $stmt->execute([285]);

        $this->assertSame(['FirstName' => 'Syed', 'LastName' => 'Abbas'], $stmt->fetch(PDO::FETCH_ASSOC));
    }

    public function testDuplicateKeyThrowsError2627(): void
    {
        $insert = $this->pdo->prepare('INSERT INTO #Person VALUES (?, ?, ?)');
        $insert->execute([285, 'Syed', 'Abbas']);

        try {
            $insert->execute([285, 'Syed', 'Abbas']);
            $this->fail('The duplicate insert should throw a PDOException.');
        } catch (PDOException $e) {
            $this->assertSame('23000', $e->errorInfo[0]);
            $this->assertSame(2627, $e->errorInfo[1]);
        }
    }
}
```

## Build the test image

Save this file as `Dockerfile` in the project folder. It installs ODBC Driver 18, version 5.14.0 of both PHP drivers with the PHP Installer for Extensions (PIE), and Composer. It's the image from [Develop and test PHP apps with SQL Server containers](test-php-apps-sql-server-containers.md), plus `unzip` and Composer.

```dockerfile
FROM php:8.4-cli-bookworm

# Microsoft ODBC Driver 18 for SQL Server and unixODBC headers
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl gnupg ca-certificates unzip \
    && curl -fsSLO https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb \
    && dpkg -i packages-microsoft-prod.deb \
    && rm packages-microsoft-prod.deb \
    && apt-get update \
    && ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18 unixodbc-dev libgssapi-krb5-2 \
    && rm -rf /var/lib/apt/lists/*

# SQLSRV and PDO_SQLSRV from the PHP Installer for Extensions (PIE)
COPY --from=ghcr.io/php/pie:bin /pie /usr/bin/pie
RUN pie install microsoft/sqlsrv:5.14.0 \
    && pie install microsoft/pdo_sqlsrv:5.14.0

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app
```

The workflow builds this image instead of installing the drivers on the runner. The PHP Extension Community Library (PECL), which most PHP setup actions use to install extensions, offers SQLSRV and PDO_SQLSRV only up to version 5.13.3. For other install options, see [Install the Microsoft Drivers for PHP on Linux and macOS](installation-tutorial-linux-mac.md).

## Run the tests locally

PHPUnit runs inside the test image, on the same Docker host and `sqlnet` network as the database container. Run the commands in a Bash shell on that host. On Windows, use a [Windows Subsystem for Linux (WSL)](/windows/wsl/install) shell, not PowerShell or Command Prompt.

1. Complete [Create a network](test-php-apps-sql-server-containers.md#create-a-network) and [Start SQL Server](test-php-apps-sql-server-containers.md#start-sql-server) in Develop and test PHP apps with SQL Server containers. Those steps start the `sql1` container, apply `setup.sql`, and add the `php_app` user.

1. In the same Bash shell, change to the project folder. `SQL_PASSWORD` is already set from those steps. In a new shell, set it again to the `php_app` password:

   ```bash
   read -rsp 'php_app password: ' SQL_PASSWORD && echo
   export SQL_PASSWORD
   ```

1. Export the other connection settings, build the image, install PHPUnit, and run the tests:

   ```bash
   export SQL_SERVER=sql1 SQL_DATABASE=AppTest SQL_USER=php_app
   docker build -t php-sqlsrv-test .
   docker run --rm -v "$PWD":/app php-sqlsrv-test composer install --no-interaction --no-progress
   docker run --rm --network sqlnet -v "$PWD":/app \
       -e SQL_SERVER -e SQL_DATABASE -e SQL_USER -e SQL_PASSWORD \
       php-sqlsrv-test vendor/bin/phpunit --testdox
   ```

The output looks like this:

```output
PHPUnit 13.5.1 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.4.28
Configuration: /app/phpunit.xml

......                                                              6 / 6 (100%)

Time: 00:00.613, Memory: 22.00 MB

Pdo Sqlsrv
 ✔ Connects to configured database
 ✔ Inserted row round trips
 ✔ Duplicate key throws error 2627

Sqlsrv
 ✔ Connects to configured database
 ✔ Inserted row round trips
 ✔ Duplicate key returns error 2627

OK (6 tests, 9 assertions)
```

`composer install` creates `composer.lock` in the project folder. Commit it, so every run, including the GitHub Actions workflow, uses the same PHPUnit version.

## Run the tests in GitHub Actions

The workflow runs SQL Server 2025 as a [service container](https://docs.github.com/actions/tutorials/use-containerized-services/use-docker-service-containers). The job runs on the runner machine, not in a container, so the workflow maps the service's port 1433 to the runner. The test container uses `--network host` to reach SQL Server at `127.0.0.1`. Use that address rather than `localhost`. On some Docker hosts, a connection to `localhost` through the published port fails with `Login timeout expired`.

1. In the repository settings, create two Actions secrets: `MSSQL_SA_PASSWORD` for the `sa` login and `SQL_PASSWORD` for the `php_app` login. Both passwords must meet the SQL Server [password policy](../../relational-databases/security/password-policy.md), or the SQL Server container exits during startup. Don't use a single quote (`'`) in `SQL_PASSWORD`.
1. Save this file as `.github/workflows/tests.yml`:

   ```yaml
   name: Tests

   on:
     push:
     pull_request:

   jobs:
     phpunit:
       if: github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository)
       runs-on: ubuntu-24.04
       services:
         sqlserver:
           image: mcr.microsoft.com/mssql/server:2025-latest
           env:
             ACCEPT_EULA: "Y"
             MSSQL_SA_PASSWORD: ${{ secrets.MSSQL_SA_PASSWORD }}
           ports:
             - 1433:1433
       steps:
         - uses: actions/checkout@v7

         - name: Build the PHP image
           run: docker build -t php-sqlsrv-test .

         - name: Wait for SQL Server, run setup.sql, and add the app user
           env:
             SQL_PASSWORD: ${{ secrets.SQL_PASSWORD }}
           run: |
             ready=no
             for attempt in $(seq 1 60); do
               if docker exec ${{ job.services.sqlserver.id }} bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -l 5 -Q "SELECT 1"' > /dev/null 2>&1; then
                 ready=yes
                 break
               fi
               if [ "$(docker inspect -f '{{.State.Running}}' ${{ job.services.sqlserver.id }})" != "true" ]; then
                 break
               fi
               sleep 2
             done
             if [ "$ready" != "yes" ]; then
               echo "SQL Server isn't accepting logins. Container log:"
               docker logs ${{ job.services.sqlserver.id }}
               exit 1
             fi
             docker exec -i -e SQL_PASSWORD ${{ job.services.sqlserver.id }} bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b' < setup.sql
             docker exec ${{ job.services.sqlserver.id }} bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -d AppTest -Q "CREATE USER php_app FOR LOGIN php_app;"'

         - name: Install Composer packages
           run: docker run --rm -v "$PWD":/app php-sqlsrv-test composer install --no-interaction --no-progress

         - name: Run PHPUnit
           env:
             SQL_SERVER: 127.0.0.1
             SQL_DATABASE: AppTest
             SQL_USER: php_app
             SQL_PASSWORD: ${{ secrets.SQL_PASSWORD }}
           run: >-
             docker run --rm --network host -v "$PWD":/app
             -e SQL_SERVER -e SQL_DATABASE -e SQL_USER -e SQL_PASSWORD
             php-sqlsrv-test vendor/bin/phpunit
   ```

The setup step runs `sqlcmd` inside the service container through `job.services.sqlserver.id`. The loop tries to log in 60 times, 2 seconds apart. If the SQL Server container stops, or SQL Server still doesn't accept the login after the last try, the step prints the container log and fails. For example, an `sa` password that doesn't meet the password policy stops the container, and the job fails within seconds. The single quotes make the container's shell read the `sa` password from the container's own environment, and `sqlcmd` reads it from `SQLCMDPASSWORD`, so the password is never a command-line argument. `setup.sql` reads the `php_app` password from `SQL_PASSWORD`, which `-e SQL_PASSWORD` copies into the container. The last command connects to `AppTest` and adds `php_app` as a user. GitHub masks secrets in the job log. The tests connect as `php_app`, not `sa`.

GitHub doesn't pass Actions secrets to workflows that run for pull requests from forks or for Dependabot. Without the `sa` password, the SQL Server service container can't start, so the job's `if` condition skips those runs. Pushes and pull requests from branches in the same repository run the tests. To test Dependabot updates, create the same two secrets as [Dependabot secrets](https://docs.github.com/code-security/reference/supply-chain-security/troubleshoot-dependabot/dependabot-on-actions#accessing-secrets), and remove the `github.actor` check.

## Troubleshoot

| Symptom | Cause and fix |
| --- | --- |
| `export : The term 'export' is not recognized`, or `docker: invalid reference format`. | You ran the commands in PowerShell or Command Prompt. Run them in a Bash shell. On Windows, use WSL. |
| `docker build` fails with `failed to read dockerfile: open Dockerfile: no such file or directory`. | The project folder has no file named exactly `Dockerfile`. Some editors, such as Notepad, save it as `Dockerfile.txt`. Rename the file so it has no extension. |
| `Set SQL_SERVER before running the tests.` | The variable isn't set, or `docker run` doesn't pass it with `-e`. |
| `composer install` reports `requires PHP extension ext-sqlsrv * but it is missing from your system`. | The PHP build that runs Composer doesn't load the driver. Run Composer in the test image, or check `php -m`. |
| The setup step never ends. | The SQL Server service container exited. A missing `MSSQL_SA_PASSWORD` secret or a password that doesn't meet the policy causes this. Check the **Initialize containers** step log, and set the secret. |
| SQLSTATE `28000`, error `18456`, `Login failed for user 'php_app'`. | `setup.sql` didn't run, or `SQL_PASSWORD` differs between the setup and test steps. If the errors also include SQLSTATE `42000`, error `4060`, `Cannot open database "AppTest" requested by the login`, the login exists but the `CREATE USER` step didn't run. |
| SQLSTATE `HYT00`, `Login timeout expired`, in GitHub Actions. | `SQL_SERVER` is `localhost`. Set it to `127.0.0.1`. |
| SQLSTATE `08001`, `certificate verify failed`. | `TrustServerCertificate` is off, and the server uses a self-signed certificate. |
| A test that expects error 2627 gets a different number. | The table has a unique index instead of a primary key or unique constraint. Unique indexes raise error 2601. |

## Related content

- [Develop and test PHP apps with SQL Server containers](test-php-apps-sql-server-containers.md)
- [Handle errors and warnings](handling-errors-and-warnings.md)
- [Connection options](connection-options.md)
- [PHPUnit documentation](https://docs.phpunit.de/en/13.5/)
