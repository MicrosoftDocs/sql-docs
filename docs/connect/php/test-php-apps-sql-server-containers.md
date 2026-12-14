---
title: "Develop and Test PHP Apps with SQL Server Containers"
description: "Run SQL Server 2025 or the Azure SQL Database container and a PHP image with the SQLSRV and PDO_SQLSRV drivers in Docker containers for local development and testing."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, sumitsar, jathakkar
ms.date: 12/11/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
helpviewer_keywords:
  - "containers, PHP driver"
  - "Docker, PHP driver"
---
# Develop and test PHP apps with SQL Server containers

[!INCLUDE[Driver_PHP_Download](../../includes/driver_php_download.md)]

This article shows how to run two containers on one Docker network: a database container and a PHP image with the [!INCLUDE[ssDriverPHP](../../includes/ssdriverphp_md.md)] and ODBC Driver 18 for SQL Server. The database container is SQL Server 2025 or, on ARM64 hosts, the Azure SQL Database container. Use this setup to develop and test PHP code against a disposable database. To run the tests in GitHub Actions, see [Automate tests for PHP apps that use SQL Server](automate-tests-php-sql-driver.md).

> [!IMPORTANT]
> This setup is for local development and testing. It uses a self-signed server certificate, a developer edition of the database engine, and an administrator login to create the database and an app login. For production containers, see [Run production container images](../../linux/containers/deploy.md#production).

## Prerequisites

- Docker Engine with a Bash shell. The commands in this article use Bash syntax. On Windows, run them in a [Windows Subsystem for Linux (WSL)](/windows/wsl/install) shell, not PowerShell or Command Prompt.
- A database image that runs on your CPU:

  | Host CPU | Database image | Notes |
  | --- | --- | --- |
  | x86-64 (Intel or AMD) | SQL Server 2025, `mcr.microsoft.com/mssql/server:2025-latest` | Supported only on x86-64 hosts. |
  | ARM64, such as an Apple silicon Mac or a Windows on Arm PC | Azure SQL Database container, `mcr.microsoft.com/mssql/azure-sql-db-server:latest` | Runs natively on ARM64 and x86-64. The image is in preview and behaves like Azure SQL Database, not SQL Server. The container runtime needs at least two CPU cores, 4 GB of memory, and 10 GB of free disk space. For details, see [Build with Azure SQL Database container](/azure/azure-sql/database/azure-sql-database-container-quickstart). |

  [!INCLUDE [container-emulation](../../linux/includes/container-emulation.md)]

- To create the container with sqlcmd instead of `docker run`, install [sqlcmd (Go)](../../tools/sqlcmd/sqlcmd-download-install.md#download-and-install-sqlcmd-go). This option uses the SQL Server image.
- Network access to `mcr.microsoft.com`, `packages.microsoft.com`, `ghcr.io`, and GitHub, to pull images and build the drivers.

The PHP image uses PHP 8.4 on Debian 12 and installs version 5.14.0 of both drivers with the PHP Installer for Extensions (PIE). For the PHP versions each driver release supports, see [System requirements for the Microsoft Drivers for PHP for SQL Server](system-requirements-for-the-php-sql-driver.md).

## Create a network

Containers on the same user-defined network reach each other by container name. Create one for SQL Server and PHP:

```bash
docker network create sqlnet
```

## Start SQL Server

Create the database container, a database named `AppTest`, and a login named `php_app` that your PHP code uses instead of an administrator login. Choose how to create the container:

| Method | Use it when |
| --- | --- |
| `docker run` | You want control over every container option, or you use the Azure SQL Database container on an ARM64 host. |
| `sqlcmd create mssql` | You use the SQL Server image and want sqlcmd to pull it, generate the `sa` password, wait until SQL Server is ready, and save a connection context. You never handle the `sa` password. |

1. Create a project folder for your app and the files in this article. Save the following script in it as `setup.sql`. The script creates the `AppTest` database and the `php_app` login. It runs in the `master` database, so it works with both database images.

   ```sql
   CREATE DATABASE AppTest;
   GO
   CREATE LOGIN php_app WITH PASSWORD = '$(SQL_PASSWORD)';
   GO
   ```

1. Set the `php_app` password in your shell. It must meet the SQL Server [password policy](../../relational-databases/security/password-policy.md). Don't use a single quote (`'`) in it, because the script places it inside a Transact-SQL (T-SQL) string.

   ```bash
   read -rsp 'php_app password: ' SQL_PASSWORD && echo
   export SQL_PASSWORD
   ```

1. Follow the steps for your method.

   ### [docker run](#tab/docker-run)

   1. Set the `sa` password in your shell. It must also meet the password policy.

      ```bash
      read -rsp 'sa password: ' MSSQL_SA_PASSWORD && echo
      export MSSQL_SA_PASSWORD
      ```

   1. Start the container. Use `-e MSSQL_SA_PASSWORD` without a value to copy the variable from your shell, so the password doesn't appear in the command line or shell history.

      On an x86-64 host, start SQL Server 2025:

      ```bash
      docker run -d --name sql1 --hostname sql1 --network sqlnet \
          -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD \
          -p 127.0.0.1:1433:1433 \
          mcr.microsoft.com/mssql/server:2025-latest
      ```

      On an ARM64 host, start the Azure SQL Database container:

      ```bash
      docker run -d --name sql1 --hostname sql1 --network sqlnet \
          -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD \
          -p 127.0.0.1:1433:1433 \
          mcr.microsoft.com/mssql/azure-sql-db-server:latest
      ```

      Use the `-p 127.0.0.1:1433:1433` option to publish the port to your machine only, for tools such as [sqlcmd](../../tools/sqlcmd/sqlcmd-utility.md). The PHP container doesn't need this option. If port 1433 is in use, publish a different host port, such as `127.0.0.1:14330:1433`, or remove the option.

   1. Wait until the server accepts logins. The single quotes make the container's shell read `MSSQL_SA_PASSWORD`, and `sqlcmd` reads the password from the `SQLCMDPASSWORD` environment variable, so the password isn't a command-line argument on your machine or in the container.

      ```bash
      until docker exec sql1 bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -Q "SELECT 1"' > /dev/null 2>&1; do
          sleep 2
      done
      ```

   1. Run `setup.sql` from the project folder. `sqlcmd` connects as `sa` and creates the `php_app` login with the password in `SQL_PASSWORD`, which `-e SQL_PASSWORD` copies into the container. The command prints nothing when it succeeds.

      ```bash
      docker exec -i -e SQL_PASSWORD sql1 bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b' < setup.sql
      ```

   1. Add `php_app` as a user in `AppTest`. The `-d AppTest` option connects straight to the database. This step uses its own connection because the Azure SQL Database container doesn't let a `USE` statement switch databases.

      ```bash
      docker exec sql1 bash -c 'SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -d AppTest -Q "CREATE USER php_app FOR LOGIN php_app;"'
      ```

      The login can connect to `AppTest` and has no other permissions. Grant it the permissions your app needs.

   ### [sqlcmd](#tab/sqlcmd)

   1. Create and start the SQL Server 2025 container. The `--name` and `--hostname` options name the container `sql1`, the name the rest of this article uses.

      ```bash
      sqlcmd create mssql --accept-eula --tag 2025-latest --name sql1 --hostname sql1
      ```

      sqlcmd publishes SQL Server on port 1433 of your machine, or on the next free port, and saves the connection as the current context. It disables the `sa` login and creates an administrator login named after your user account. To see the connection details, run `sqlcmd config connection-strings`.

   1. Connect the container to the `sqlnet` network, so the PHP container can reach it by name:

      ```bash
      docker network connect sqlnet sql1
      ```

   1. Run `setup.sql` from the project folder. sqlcmd connects with the current context and creates the `php_app` login with the password in `SQL_PASSWORD`.

      ```bash
      sqlcmd -i setup.sql
      ```

   1. Add `php_app` as a user in `AppTest`:

      ```bash
      sqlcmd -d AppTest -Q "CREATE USER php_app FOR LOGIN php_app;"
      ```

      The login can connect to `AppTest` and has no other permissions. Grant it the permissions your app needs.

   For more `sqlcmd create` options, see [Quickstart: Create a new local copy of a database in a container with sqlcmd](../../tools/sqlcmd/quickstart-sqlcmd-create-container.md).

   ---

For more container settings, see [Configure and customize SQL Server Linux containers](../../linux/containers/configure.md).

## Build a PHP image with the drivers

1. Save the following file in the project folder as `Dockerfile`:

   ```dockerfile
   FROM php:8.4-cli-bookworm

   # Microsoft ODBC Driver 18 for SQL Server and unixODBC headers
   RUN apt-get update \
       && apt-get install -y --no-install-recommends curl gnupg ca-certificates \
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

   WORKDIR /app
   ```

   The ODBC driver install follows [Install the Microsoft ODBC driver for SQL Server (Linux)](../odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server.md). PIE compiles each driver for the image's PHP version and adds the `extension` line to the PHP configuration. For more information about PIE, see [Install the Microsoft Drivers for PHP on Linux and macOS](installation-tutorial-linux-mac.md#install-the-drivers-with-pie).

1. Build the image from the project folder:

   ```bash
   docker build -t php-sqlsrv-dev .
   ```

1. Confirm that both drivers load:

   ```bash
   docker run --rm php-sqlsrv-dev php -m
   ```

   The list includes `pdo_sqlsrv` and `sqlsrv`.

## Connect from the PHP container

Save the following script as `check-drivers.php` in the project folder. It reads the connection settings from environment variables and queries the server once with each driver.

`TrustServerCertificate` is on because the database container uses a self-signed certificate. Encryption still applies, but the client doesn't validate the certificate. Use this setting only with a local container. For servers you deploy, see [Encryption and certificate validation from PHP](encryption-certificate-validation.md).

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
$query = "SELECT CAST(SERVERPROPERTY('ProductVersion') AS nvarchar(128)) AS ProductVersion,
    CAST(SERVERPROPERTY('Edition') AS nvarchar(128)) AS Edition,
    DB_NAME() AS DatabaseName";

// SQLSRV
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
try {
    $stmt = sqlsrv_query($conn, $query);
    if ($stmt === false) {
        throw new RuntimeException(print_r(sqlsrv_errors(), true));
    }
    $row = sqlsrv_fetch_array($stmt, SQLSRV_FETCH_ASSOC);
    printf("sqlsrv %s: server %s, %s, database %s\n",
        phpversion('sqlsrv'), $row['ProductVersion'], $row['Edition'], $row['DatabaseName']);
    sqlsrv_free_stmt($stmt);
} finally {
    sqlsrv_close($conn);
}

// PDO_SQLSRV
$dsn = 'sqlsrv:Driver={ODBC Driver 18 for SQL Server}'
    . ';Server=' . $escape($config['SQL_SERVER'])
    . ';Database=' . $escape($config['SQL_DATABASE'])
    . ';Encrypt=yes;TrustServerCertificate=yes;LoginTimeout=30';
$pdo = new PDO($dsn, $escape($config['SQL_USER']), $escape($config['SQL_PASSWORD']));
try {
    $row = $pdo->query($query)->fetch(PDO::FETCH_ASSOC);
    printf("pdo_sqlsrv %s: server %s, %s, database %s\n",
        phpversion('pdo_sqlsrv'), $row['ProductVersion'], $row['Edition'], $row['DatabaseName']);
} finally {
    $pdo = null;
}
```

Run the script in the PHP container on the `sqlnet` network. The server name is the database container name, `sql1`. The `-e NAME` options without values copy each variable from your shell. `SQL_PASSWORD` is already set from the previous section. The `-d zend.exception_ignore_args=1` option keeps credentials out of exception traces.

```bash
export SQL_SERVER=sql1 SQL_DATABASE=AppTest SQL_USER=php_app
docker run --rm --network sqlnet -v "$PWD":/app \
    -e SQL_SERVER -e SQL_DATABASE -e SQL_USER -e SQL_PASSWORD \
    php-sqlsrv-dev php -d zend.exception_ignore_args=1 check-drivers.php
```

With the SQL Server 2025 container, the output looks like the following lines. The product version depends on the image you pulled.

```output
sqlsrv 5.14.0: server 17.0.5075.4, Enterprise Developer Edition (64-bit), database AppTest
pdo_sqlsrv 5.14.0: server 17.0.5075.4, Enterprise Developer Edition (64-bit), database AppTest
```

With the Azure SQL Database container, the edition is `SQL Azure`:

```output
sqlsrv 5.14.0: server 12.0.2000.8, SQL Azure, database AppTest
pdo_sqlsrv 5.14.0: server 12.0.2000.8, SQL Azure, database AppTest
```

To run your own code, place it in the project folder and replace `check-drivers.php` with your script.

## Clean up

Remove the containers, the network, and the image when you're done. Removing the database container deletes its databases.

If you created the container with `docker run`, remove it with Docker:

```bash
docker rm -f sql1
docker network rm sqlnet
docker rmi php-sqlsrv-dev
unset MSSQL_SA_PASSWORD SQL_PASSWORD
```

If you created the container with sqlcmd, remove it with sqlcmd instead of `docker rm`, so sqlcmd also deletes the saved context. The `--force` option allows the deletion when the container has user databases.

```bash
sqlcmd delete --force --yes
docker network rm sqlnet
docker rmi php-sqlsrv-dev
unset SQL_PASSWORD
```

To keep data between container runs, mount a volume. For more information, see [Configure and customize SQL Server Linux containers](../../linux/containers/configure.md).

## Troubleshoot

| Symptom | Cause and fix |
| --- | --- |
| `docker run` fails with `address already in use` or `port is already allocated`. | Another process uses host port 1433. Publish a different host port, or drop the `-p` option. The PHP container connects over `sqlnet` and doesn't use the published port. |
| The wait loop never ends. | The database server didn't start. Run `docker logs sql1`. If the log shows `Unable to set system administrator password: Password validation failed`, the password doesn't meet the SQL Server password policy, and the container exits. Remove the container, and start it again with a stronger password. For more information, see [Troubleshoot SQL Server Docker containers](../../linux/containers/troubleshoot.md). |
| On an ARM64 host, the SQL Server container exits, and `docker logs sql1` shows `Segmentation fault`. | SQL Server images run only on x86-64 hosts. Use the Azure SQL Database container with `docker run` instead. |
| `sqlcmd create mssql` fails with `Error: EOF`, and the container exits. | Run `docker logs sql1` to find the cause. On an ARM64 host, use the Azure SQL Database container with `docker run` instead. |
| Msg 40508, `USE statement is not supported to switch between databases`, from your own scripts on the Azure SQL Database container. | Connect to the database directly. Use `sqlcmd -d AppTest`, or set `Database` in the PHP connection options. |
| `Set SQL_SERVER before running this example.` | The variable isn't set in your shell, or the `docker run` command doesn't pass it with `-e`. |
| SQLSTATE `28000`, error `18456`, `Login failed for user 'php_app'`. | `SQL_PASSWORD` doesn't match the password that `setup.sql` set, or `setup.sql` didn't run. If the errors also include SQLSTATE `42000`, error `4060`, `Cannot open database "AppTest" requested by the login`, the login exists but the `CREATE USER` step didn't run. |
| SQLSTATE `HYT00`, `Login timeout expired`. | The PHP container can't reach the server name. Run both containers on the `sqlnet` network, and set `SQL_SERVER` to the database container name. |
| SQLSTATE `08001`, `certificate verify failed:self-signed certificate`. | `TrustServerCertificate` is off. The container's certificate is self-signed. |
| `could not find driver` from PDO, or `Call to undefined function sqlsrv_connect()`. | The script ran in an image without the drivers. Run it in `php-sqlsrv-dev`, and check `php -m`. |

## Related content

- [Automate tests for PHP apps that use SQL Server](automate-tests-php-sql-driver.md)
- [Quickstart: Run SQL Server Linux container images with Docker](../../linux/install-upgrade/quickstart-install-docker.md)
- [Quickstart: Create a new local copy of a database in a container with sqlcmd](../../tools/sqlcmd/quickstart-sqlcmd-create-container.md)
- [Build with Azure SQL Database container](/azure/azure-sql/database/azure-sql-database-container-quickstart)
- [Secure SQL Server Linux containers](../../linux/containers/security.md)
- [Connection options](connection-options.md)
- [Install the Microsoft Drivers for PHP on Linux and macOS](installation-tutorial-linux-mac.md)
