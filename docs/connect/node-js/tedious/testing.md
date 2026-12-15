---
title: "Test Node.js Applications That Use Tedious"
titleSuffix: Microsoft SQL
description: Test Node.js code that uses Tedious with node:test, transactions for isolation, mocks, Testcontainers, and a GitHub Actions workflow with a SQL Server service container.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/07/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Test Node.js applications that use Tedious

This article shows how to test Node.js code that uses Tedious with the `node:test` runner built into Node.js. It covers integration tests against a real server, unit tests with mocks, Testcontainers, and a GitHub Actions workflow.

## Choose the right test type

| Test type | Server | Use it for |
| --- | --- | --- |
| Unit tests with mocks | None | Code that decides what to do with rows: validation, branching, and mapping. |
| Integration tests against a test database | A container, a free tier database, or a shared development server | Queries, parameter types, transactions, and error numbers. |
| Integration tests with Testcontainers | A container that the test starts and stops | Self-contained suites that need no setup outside `npm test`. |

A mock returns whatever you tell it. It can't catch a parameter with the wrong scale or a query that doesn't compile, so keep at least one integration test for each query.

## Choose a test server

| Option | Use it when |
| --- | --- |
| [Azure SQL Database free tier](/azure/azure-sql/database/free-tier) | You want a server in minutes with nothing to install. |
| [Azure SQL Database container (preview)](/azure/azure-sql/database/azure-sql-database-container-quickstart) | Your application targets Azure SQL Database, and you want a disposable server locally or in a pipeline job. |
| [SQL Server container](../../../linux/install-upgrade/quickstart-install-docker.md) | Your application targets SQL Server, and you want a disposable server locally or in a pipeline job. |
| A shared development SQL Server or Azure SQL database | Your team already runs a development instance. |
| [A local SQL Server instance](../../../database-engine/install-windows/install-sql-server-from-the-installation-wizard-setup.md) | You need control over server configuration that a container doesn't give you. |
| [SQL Server Express LocalDB](../../../database-engine/configure-windows/sql-server-express-localdb.md) (Windows only) | Don't use it with Tedious. LocalDB listens only on a named pipe, and Tedious connects only over TCP. Use a SQL Server container instead. |

## Test database setup

Set the connection in environment variables:

```bash
export SQL_TEST_SERVER=localhost
export SQL_TEST_USER=sa
export SQL_TEST_PASSWORD='<password>'
export SQL_TEST_DATABASE=TediousTest
export SQL_TEST_TRUST_CERT=true
```

Set `SQL_TEST_TRUST_CERT` only for a container, which generates a self-signed certificate. For a server with a trusted certificate, don't set it. For more information, see [Encryption and certificates](encryption-certificates.md).

Keep the schema in a script that the pipeline also runs:

```sql
-- test/schema.sql
CREATE TABLE dbo.Customer (
    CustomerId int IDENTITY(1, 1) PRIMARY KEY,
    Name nvarchar(100) NOT NULL,
    CreditLimit decimal(12, 2) NULL
);
```

Create the test database and run the script with [sqlcmd](../../../tools/sqlcmd/sqlcmd-utility.md):

```bash
export SQLCMDPASSWORD="$SQL_TEST_PASSWORD"
sqlcmd -C -S localhost -U sa -Q "CREATE DATABASE TediousTest;"
sqlcmd -C -S localhost -U sa -d TediousTest -i test/schema.sql
```

Put the connection helpers in one file that every test uses:

```javascript
// test/db.js
const { Connection, Request } = require('tedious');

const skip = process.env.SQL_TEST_SERVER ? false : 'SQL_TEST_SERVER is not set';

const configFromEnv = () => ({
  server: process.env.SQL_TEST_SERVER,
  authentication: {
    type: 'default',
    options: { userName: process.env.SQL_TEST_USER, password: process.env.SQL_TEST_PASSWORD }
  },
  options: {
    database: process.env.SQL_TEST_DATABASE,
    port: Number(process.env.SQL_TEST_PORT ?? 1433),
    encrypt: true,
    trustServerCertificate: process.env.SQL_TEST_TRUST_CERT === 'true'
  }
});

const connect = (config = configFromEnv()) =>
  new Promise((resolve, reject) => {
    const connection = new Connection(config);
    connection.on('error', (err) => console.error('Connection error:', err.code, err.message));
    connection.connect((err) => (err ? reject(err) : resolve(connection)));
  });

const query = (connection, sql, parameters = []) =>
  new Promise((resolve, reject) => {
    const rows = [];
    const request = new Request(sql, (err) => (err ? reject(err) : resolve(rows)));
    for (const { name, type, value, options } of parameters) {
      request.addParameter(name, type, value, options);
    }
    request.on('row', (columns) => {
      rows.push(Object.fromEntries(columns.map((c) => [c.metadata.colName, c.value])));
    });
    connection.execSql(request);
  });

const beginTransaction = (connection) =>
  new Promise((resolve, reject) => connection.beginTransaction((err) => (err ? reject(err) : resolve())));

const close = (connection) =>
  new Promise((resolve) => {
    if (connection.closed) {
      resolve();
      return;
    }
    connection.once('end', resolve);
    connection.close();
  });

module.exports = { skip, connect, query, beginTransaction, close };
```

`connect` registers an `error` listener. When the server ends a session after login, for example with `KILL`, the connection emits `error`, and without a listener Node.js ends the test process. For more information, see [Handle connection errors](error-handling.md#handle-connection-errors).

`close` waits for the `end` event, or returns at once if the connection is already closed. A connection that stays open keeps the test process running after the last test reports.

Add the test scripts to `package.json`:

```json
{
  "scripts": {
    "test": "node --test \"test/**/*.test.js\"",
    "test:unit": "node --test \"test/**/*.unit.test.js\""
  }
}
```

Node.js expands the quoted glob itself, so the scripts work the same in every shell. The pattern skips `db.js`, which isn't a test file.

## Use transactions for test isolation

Start a transaction at the beginning of each test and close the connection at the end. SQL Server rolls back the open transaction when the connection closes, so the test leaves no rows behind, even when an assertion fails:

```javascript
// test/customer.test.js
const test = require('node:test');
const assert = require('node:assert/strict');
const { TYPES } = require('tedious');
const { skip, connect, query, beginTransaction, close } = require('./db');

test('stores a credit limit with two decimal places', { skip }, async (t) => {
  const connection = await connect();
  t.after(() => close(connection));
  await beginTransaction(connection);

  await query(connection, 'INSERT INTO dbo.Customer (Name, CreditLimit) VALUES (@name, @creditLimit);', [
    { name: 'name', type: TYPES.NVarChar, value: 'Contoso Ltd.' },
    { name: 'creditLimit', type: TYPES.Decimal, value: 5000.5, options: { precision: 12, scale: 2 } }
  ]);

  const rows = await query(connection, "SELECT CreditLimit FROM dbo.Customer WHERE Name = N'Contoso Ltd.';");
  assert.equal(rows[0].CreditLimit, 5000.5);
});
```

Assert on what the server returns. Remove the `options` from the `creditLimit` parameter, and the insert still succeeds, but **decimal** parameters default to a scale of `0`, so the server stores `5001` and the test fails with `5001 !== 5000.5`. For more information, see [Data type mappings](data-type-mappings.md).

Transaction isolation doesn't fit code that commits its own transactions or spreads work across connections from a pool. Test that code against a database that the run creates and drops. For more information, see [Transactions](transactions.md).

## Skip tests when no database is available

The `skip` value from `db.js` is `false` when `SQL_TEST_SERVER` is set, and a reason string when it isn't. Pass it in the test options, as the tests in this article do, so `npm test` on a machine without a server reports the integration tests as skipped instead of failed:

```output
﹣ stores a credit limit with two decimal places (1.7029ms) # SQL_TEST_SERVER is not set
```

## Unit tests with mocks

Pass the data layer in as a parameter, so a unit test can replace it:

```javascript
// src/credit.js
const { TYPES } = require('tedious');

const canApprove = async (db, customerId, amount) => {
  const { rows } = await db.query(
    'get-credit-limit',
    'SELECT CreditLimit FROM dbo.Customer WHERE CustomerId = @id;',
    [{ name: 'id', type: TYPES.Int, value: customerId }],
    { safeToRepeat: true }
  );
  if (rows.length === 0) {
    throw new Error(`Customer ${customerId} not found`);
  }
  return rows[0].CreditLimit >= amount;
};

module.exports = { canApprove };
```

The `db.query` signature matches the `query` helper in the [production baseline](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). Mock it with `t.mock.fn`:

```javascript
// test/credit.unit.test.js
const test = require('node:test');
const assert = require('node:assert/strict');
const { canApprove } = require('../src/credit');

test('approves an amount within the credit limit', async (t) => {
  const db = { query: t.mock.fn(async () => ({ rows: [{ CreditLimit: 500 }] })) };

  assert.equal(await canApprove(db, 7, 200), true);
  assert.equal(db.query.mock.calls[0].arguments[2][0].value, 7);
});

test('rejects an unknown customer', async (t) => {
  const db = { query: t.mock.fn(async () => ({ rows: [] })) };

  await assert.rejects(canApprove(db, 8, 200), /Customer 8 not found/);
});
```

## Integration tests with Testcontainers

[Testcontainers](https://node.testcontainers.org/modules/mssqlserver/) starts a SQL Server container for the test file and removes it afterward. It needs Docker.

```bash
npm install --save-dev @testcontainers/mssqlserver
```

```javascript
// test/container.test.js
const { test, before, after } = require('node:test');
const assert = require('node:assert/strict');
const { MSSQLServerContainer } = require('@testcontainers/mssqlserver');
const { connect, query, close } = require('./db');

let container;

before(async () => {
  container = await new MSSQLServerContainer('mcr.microsoft.com/mssql/server:2025-latest')
    .acceptLicense()
    .start();
}, { timeout: 180_000 });

after(() => container?.stop());

test('runs against SQL Server 2025', async (t) => {
  const connection = await connect({
    server: container.getHost(),
    authentication: {
      type: 'default',
      options: { userName: container.getUsername(), password: container.getPassword() }
    },
    options: { port: container.getPort(), encrypt: true, trustServerCertificate: true }
  });
  t.after(() => close(connection));

  const rows = await query(connection, "SELECT CAST(SERVERPROPERTY('ProductMajorVersion') AS int) AS major;");
  assert.equal(rows[0].major, 17);
});
```

Start and stop the container in the file-level `before` and `after` hooks. `node:test` runs a test's `t.after` hooks in the order you register them, so a container stopped from inside the test can close the socket before `close` runs, and the test fails with `Connection lost - socket hang up`.

The SQL Server image is published for `amd64` only. Run this test on an `x64` Docker host, such as a GitHub-hosted Ubuntu runner. The `npm test` script includes this file, so use `npm run test:unit` or name the files to run on a machine without Docker.

## Test error paths

Make the server raise the error your handler expects, so the test checks the error object that Tedious creates:

```javascript
// test/errors.test.js
const test = require('node:test');
const assert = require('node:assert/strict');
const { RequestError } = require('tedious');
const { skip, connect, query, close } = require('./db');

test('divide by zero reports error 8134', { skip }, async (t) => {
  const connection = await connect();
  t.after(() => close(connection));

  await assert.rejects(query(connection, 'SELECT 1 / 0;'), (err) => {
    assert.ok(err instanceof RequestError);
    assert.equal(err.number, 8134);
    return true;
  });
});
```

Check the class with `instanceof`, because `err.name` is `'Error'` for Tedious errors. To produce other errors:

- Use `THROW` with an error number of 50000 or higher to test application errors.
- Update the same two rows in opposite order from two connections to produce deadlock error 1205. For a retry test, see [Retry a deadlock](error-handling.md#retry-a-deadlock).

## Complete GitHub Actions workflow

This workflow starts SQL Server 2025 as a service container, waits for its health check, creates the test database and schema, and runs the unit tests and then the full suite:

```yaml
name: test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      sqlserver:
        image: mcr.microsoft.com/mssql/server:2025-latest
        env:
          ACCEPT_EULA: "Y"
          MSSQL_SA_PASSWORD: "Tedious-CI-2025!"
          SQLCMDPASSWORD: "Tedious-CI-2025!"
        ports:
          - 1433:1433
        options: >-
          --health-cmd "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -Q 'SELECT 1'"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 10
    env:
      SQL_TEST_SERVER: localhost
      SQL_TEST_USER: sa
      SQL_TEST_PASSWORD: "Tedious-CI-2025!"
      SQL_TEST_DATABASE: TediousTest
      SQL_TEST_TRUST_CERT: "true"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm ci
      - name: Create the test database
        run: |
          docker exec ${{ job.services.sqlserver.id }} /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b -Q "CREATE DATABASE TediousTest;"
          docker exec -i ${{ job.services.sqlserver.id }} /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -b -d TediousTest < test/schema.sql
      - run: npm run test:unit
      - run: npm test
```

The password is a fixed value because the service container exists only for the job and holds no data. Don't use a repository secret here: pull requests from forks don't receive secrets, so the password would be empty and SQL Server wouldn't start. `sqlcmd` reads the password from `SQLCMDPASSWORD` in the container environment, so the health check and the database steps don't repeat it.

To test against the Azure SQL Database engine, change the service image to `mcr.microsoft.com/mssql/azure-sql-db-server:latest`. The rest of the workflow doesn't change.

## Test strategy comparison

| Consideration | Unit tests with mocks | Test database | Testcontainers |
| --- | --- | --- | --- |
| Needs a server | No | Yes | Docker |
| Catches type and query errors | No | Yes | Yes |
| Setup outside the test | None | Create the database and schema | None |
| Runs in CI | Yes | With a service container | On an `x64` Docker host |

## Related content

- [Error handling and retry patterns](error-handling.md)
- [Transactions](transactions.md)
- [Data type mappings](data-type-mappings.md)
- [Connection pooling](connection-pooling.md)
- [Troubleshooting](troubleshooting.md)