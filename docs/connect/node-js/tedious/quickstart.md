---
title: "Quickstart: Connect to Microsoft SQL from Node.js with Tedious"
description: "Connect a Node.js application to Microsoft SQL with the Tedious driver, run a query, and insert a row with parameters."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: quickstart
ai-usage: ai-assisted
---

# Quickstart: Connect to Microsoft SQL from Node.js with Tedious

In this quickstart, you connect a Node.js application to a SQL database by using the Tedious driver. You run a Transact-SQL (T-SQL) `SELECT` query and insert a row by using parameters.

## Prerequisites

- Node.js 22 and later versions. For more information, see [Install the Tedious driver](install.md#prerequisites).
- A login with permission to read from and write to the sample database.

> [!TIP]
> If you connect to a SQL Server instance rather than Azure SQL, confirm that Transmission Control Protocol/Internet Protocol (TCP/IP) is enabled in SQL Server Configuration Manager and that the instance accepts remote connections. Tedious uses the Tabular Data Stream (TDS) protocol over TCP and can't use shared memory or named pipes.

Create or connect to a database on SQL Server, Azure SQL Database, or SQL database in Fabric. The queries in this article read from the `SalesLT` tables in the AdventureWorksLT sample database. Keep the connection details for the next section.

[!INCLUDE [prereq-create-sql-database](../../../includes/paragraph-content/prereq-create-sql-database.md)]

## Create the project

If you don't already have the sample project from [Install the Tedious driver](install.md#create-a-project-and-install-tedious), create a CommonJS project and install the `tedious` package:

```bash
mkdir sqltest
cd sqltest
npm init -y
npm pkg set type=commonjs
npm install tedious@20.6.0
```

Create the files in this quickstart in the `sqltest` directory, and run `node` from that directory.

## Create the connection configuration

Tedious takes a configuration object rather than a connection string. Place credentials in `config.authentication.options`. Place everything else, including `database` and `port`, in `config.options`.

Create a file named `config.js`. Replace `<server>` with the server's fully qualified host name and `<database>` with the database name. For Azure SQL Database, the server name has the format `<server>.database.windows.net`. Set the `SQL_USER` and `SQL_PASSWORD` environment variables to your SQL login credentials:

```javascript
module.exports = {
  server: '<server>',
  authentication: {
    type: 'default',
    options: {
      userName: process.env.SQL_USER,
      password: process.env.SQL_PASSWORD
    }
  },
  options: {
    database: '<database>',
    port: 1433,
    encrypt: true,
    trustServerCertificate: false
  }
};
```

> [!IMPORTANT]
> Don't commit credentials to source control. This example uses SQL authentication, which SQL Database in Microsoft Fabric doesn't support. For local development with Fabric or Microsoft Entra ID on Azure SQL, replace the `authentication` object with `{ type: 'azure-active-directory-default' }` and sign in with an identity that has database access. Review the [credential-chain caveats](authentication.md#use-defaultazurecredential), and [select a specific credential for production](authentication.md#pass-a-credential-object).

For more information about options and their defaults, see [Connection options](connection-options.md).

Run the scripts from the CommonJS sample project directory so their `require('./config')` imports load `config.js`.

## Check the sample database

Connect to the target database in a query editor by using the same identity that the application uses. Run this T-SQL query:

```sql
SELECT DB_NAME() AS database_name,
       OBJECT_ID(N'SalesLT.Customer', N'U') AS customer_table,
       OBJECT_ID(N'SalesLT.SalesOrderHeader', N'U') AS order_table,
       OBJECT_ID(N'SalesLT.Product', N'U') AS product_table;
```

Confirm the database name and three non-NULL object IDs. A NULL value can mean that the table is missing or that the identity can't see its metadata. Ask the administrator to check the AdventureWorksLT deployment and your permissions. An empty database isn't sufficient for this quickstart.

The read example needs `SELECT` on `SalesLT.Customer` and `SalesLT.SalesOrderHeader`. The insert example needs `INSERT` on `SalesLT.Product` and `SELECT` on `ProductID` for the `OUTPUT` clause. The verification and cleanup statements also need `SELECT` and `DELETE` on `SalesLT.Product`. Use a development database, not a production copy of these tables.

<a id="step-1-connect"></a>

## Connect to the database

Create a file named `connect.js`:

```javascript
const { Connection } = require('tedious');
const config = require('./config');

const connection = new Connection(config);

connection.on('error', (err) => {
  console.error('Connection error:', err.message);
  process.exitCode = 1;
});

connection.connect((err) => {
  if (err) {
    console.error('Connection failed:', err.message);
    process.exitCode = 1;
    return;
  }

  console.log('Connected');
  connection.close();
});
```

Run it:

```bash
node connect.js
```

Expect `Connected` followed by process exit. If connection setup fails, fix the endpoint, authentication, or certificate configuration before running the remaining scripts.

<a id="step-2-execute-a-query"></a>

## Run a query

`Request` takes the T-SQL text and a completion callback. Tedious emits the `row` event once per row, and the completion callback runs after the last row. Close the connection in the completion callback, not after `execSql` returns, because `execSql` is asynchronous.

Register a connection `error` listener before you call `connect()`. If the socket fails during a request, Tedious can call the request callback and then emit a connection `error` event.

Create a file named `query.js`:

```javascript
const { Connection, Request } = require('tedious');
const config = require('./config');

const connection = new Connection(config);

connection.on('error', (err) => {
  console.error('Connection error:', err.message);
  process.exitCode = 1;
});

connection.connect((err) => {
  if (err) {
    console.error('Connection failed:', err.message);
    process.exitCode = 1;
    return;
  }

  const sql = `
    SELECT TOP 20 c.CustomerID, c.CompanyName,
           COUNT(soh.SalesOrderID) AS OrderCount
    FROM SalesLT.Customer AS c
    LEFT OUTER JOIN SalesLT.SalesOrderHeader AS soh
      ON c.CustomerID = soh.CustomerID
    GROUP BY c.CustomerID, c.CompanyName
    ORDER BY OrderCount DESC, c.CustomerID`;

  const request = new Request(sql, (err, rowCount) => {
    connection.close();

    if (err) {
      console.error('Query failed:', err.message);
      process.exitCode = 1;
      return;
    }

    console.log(`${rowCount} rows returned`);
  });

  request.on('row', (columns) => {
    const values = columns.map((column) => column.value);
    console.log(values.join(' | '));
  });

  connection.execSql(request);
});
```

Run it:

```bash
node query.js
```

An unmodified AdventureWorksLT database returns 20 customer rows, followed by `20 rows returned`. Each row contains a customer ID, company name, and order count. The `LEFT OUTER JOIN` retains customers without orders. If you get `Invalid object name`, check `config.options.database` and the sample tables rather than changing the query's schema names.

<a id="step-3-insert-a-row"></a>

## Insert a row with parameters

Always pass user input as a parameter. Concatenating values into T-SQL text exposes your application to [SQL injection](../../../relational-databases/security/sql-injection.md).

Use `request.addParameter(name, type, value)` to bind a value, and reference it in the statement with an `@` prefix. The [OUTPUT clause](../../../t-sql/statements/insert-transact-sql.md) returns the generated identity value as a row.

The sample reserves product number `TS-1000` and name `Tedious Sample Bike`. Check that neither value already exists before running the insert. If either value belongs to another row, choose different sample values and use those values in verification and cleanup. Don't delete an existing row to make the example pass.

Create a file named `insert.js`:

```javascript
const { Connection, Request, TYPES } = require('tedious');
const config = require('./config');

const connection = new Connection(config);

connection.on('error', (err) => {
  console.error('Connection error:', err.message);
  process.exitCode = 1;
});

connection.connect((err) => {
  if (err) {
    console.error('Connection failed:', err.message);
    process.exitCode = 1;
    return;
  }

  const sql = `
    INSERT INTO SalesLT.Product (Name, ProductNumber, StandardCost, ListPrice, SellStartDate)
    OUTPUT INSERTED.ProductID
    VALUES (@name, @number, @cost, @price, CURRENT_TIMESTAMP)`;

  const request = new Request(sql, (err) => {
    connection.close();

    if (err) {
      console.error('Insert failed:', err.message);
      process.exitCode = 1;
    }
  });

  request.addParameter('name', TYPES.NVarChar, 'Tedious Sample Bike');
  request.addParameter('number', TYPES.NVarChar, 'TS-1000');
  request.addParameter('cost', TYPES.Decimal, 100.00, { precision: 18, scale: 2 });
  request.addParameter('price', TYPES.Decimal, 150.00, { precision: 18, scale: 2 });

  request.on('row', (columns) => {
    console.log(`Inserted ProductID ${columns[0].value}`);
  });

  connection.execSql(request);
});
```

Run it:

```bash
node insert.js
```

Expect `Inserted ProductID` followed by the generated ID. Verify the stored values in your query editor:

```sql
SELECT ProductID, Name, StandardCost, ListPrice
FROM SalesLT.Product
WHERE ProductNumber = 'TS-1000';
```

Expect one row with name `Tedious Sample Bike`, cost `100.00`, and price `150.00`. The product ID must match the script's output. The explicit decimal precision and scale preserve two fractional digits.

If a run fails after the server receives the insert, check for the row before retrying. A lost response doesn't prove that the insert rolled back. Repeating this script without cleanup can fail because the sample values must be unique.

## Clean up resources

Remove the row you inserted if you don't need it:

```sql
DELETE FROM SalesLT.Product WHERE ProductNumber = 'TS-1000';
```

Run the verification query again and expect no rows. Only delete the sample row you created. Keep the database if other applications or people use it.

<a id="step-4-connect-with-windows-authentication"></a>

## Related content

- [Windows NTLM authentication](authentication.md#windows-ntlm-authentication)
- [Connection configuration](connection-configuration.md)
- [Queries and statements](queries-statements.md)
- [Data type mappings](data-type-mappings.md)
- [Error handling and retry patterns](error-handling.md)
- [Authentication](authentication.md)
