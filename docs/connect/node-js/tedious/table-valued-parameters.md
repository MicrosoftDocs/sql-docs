---
title: "Table-Valued Parameters with Tedious"
titleSuffix: Microsoft SQL
description: "Pass a set of rows to a stored procedure or a parameterized query from Node.js by using table-valued parameters with the Tedious driver."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Table-valued parameters with Tedious

A table-valued parameter (TVP) sends a set of rows to the server as one parameter. You declare the row shape once as a user-defined table type, and then pass an array of rows from Node.js. The server receives the rows as a read-only table variable that a stored procedure or a parameterized Transact-SQL (T-SQL) statement can join, filter, or insert from.

Use a TVP when you send up to about 1,000 rows in one round trip and want set-based logic on the server. For larger loads, use [bulk operations](bulk-operations.md).

The examples use the AdventureWorksLT sample database. To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The snippets assume an open Tedious `Connection` named `connection`, connected as in the quickstart, and `Request` and `TYPES` from `require('tedious')`. For pooled access in a service, pass the same TVP parameter to the `query` helper in [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql). That helper returns rows as objects keyed by column name, not as the `columns` arrays these snippets read.

## Create the sample objects

Run this script in a query editor connected to AdventureWorksLT. It creates a table type, a staging table, and a stored procedure that inserts the rows it receives into the staging table. The snippets write to the staging table, not to the existing `SalesLT` tables.

```sql
CREATE TYPE SalesLT.TediousTvpOrderLine AS TABLE
(
    ProductID int NOT NULL,
    Quantity smallint NOT NULL,
    UnitPrice decimal(18, 2) NOT NULL,
    Note nvarchar(50) NULL
);
GO

CREATE TABLE SalesLT.TediousTvpOrderLineStage
(
    LineID int IDENTITY(1, 1) PRIMARY KEY,
    ProductID int NOT NULL,
    Quantity smallint NOT NULL,
    UnitPrice decimal(18, 2) NOT NULL,
    Note nvarchar(50) NULL
);
GO

CREATE PROCEDURE SalesLT.usp_TediousTvpInsertOrderLines
    @lines SalesLT.TediousTvpOrderLine READONLY
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO SalesLT.TediousTvpOrderLineStage (ProductID, Quantity, UnitPrice, Note)
    OUTPUT INSERTED.LineID, INSERTED.ProductID, INSERTED.Quantity, INSERTED.UnitPrice, INSERTED.Note
    SELECT ProductID, Quantity, UnitPrice, Note
    FROM @lines;
END;
GO
```

The server requires the `READONLY` keyword on every TVP parameter. Without it, `CREATE PROCEDURE` fails with error 352: `The table-valued parameter "@lines" must be declared with the READONLY option.` The procedure body can read from `@lines` but can't run `INSERT`, `UPDATE`, or `DELETE` against it.

## Describe the table value

Pass a TVP with `request.addParameter(name, TYPES.TVP, value)`. The value is an object with these properties:

| Property | Required | Description |
| --- | --- | --- |
| `name` | Yes | Name of the user-defined table type, without the schema. |
| `schema` | No | Schema of the table type. Set it whenever the type isn't in the caller's default schema. |
| `columns` | Yes | Array of column descriptors, in the same order as the columns of the table type. |
| `rows` | Yes | Array of rows, or an async iterable that yields rows. Each row is an array of values in column order. |

Each column descriptor has `name` and `type` properties. Set `type` to a value from `TYPES`. Add `length` for string and binary types, and `precision` and `scale` for **decimal** and **numeric**. For `TYPES.Vector` columns, set `length` to the number of dimensions. For more information, see [Bulk load and table-valued parameter columns](data-type-mappings.md#bulk-load-and-table-valued-parameter-columns). Match each descriptor to the table type column. The column name in the descriptor doesn't have to match the type, because Tedious doesn't send it and the server maps values by position.

The following value describes `SalesLT.TediousTvpOrderLine` and carries three rows. The rest of the snippets in this article reuse `orderLines`:

```javascript
const orderLines = {
  name: 'TediousTvpOrderLine',
  schema: 'SalesLT',
  columns: [
    { name: 'ProductID', type: TYPES.Int },
    { name: 'Quantity', type: TYPES.SmallInt },
    { name: 'UnitPrice', type: TYPES.Decimal, precision: 18, scale: 2 },
    { name: 'Note', type: TYPES.NVarChar, length: 50 }
  ],
  rows: [
    [680, 2, 1431.50, 'Rush order'],
    [706, 1, 1431.50, null],
    [707, 4, 34.99, 'Gift wrap']
  ]
};
```

A cell set to `null` sends a NULL value for that column.

`connection.callProcedure` sends the TVP to a stored procedure. `connection.execSql` also accepts a TVP: Tedious declares the parameter as `schema.name readonly` in the generated `sp_executesql` call, so `execSql` needs `name` (and `schema` when it applies) to declare the type.

## Call a stored procedure with a table-valued parameter

Add the TVP to the request, and call the procedure with `callProcedure`:

```javascript
const request = new Request('SalesLT.usp_TediousTvpInsertOrderLines', (err) => {
  if (err) {
    console.error('Procedure failed:', err.message);
    return;
  }
  console.log('Procedure completed');
});

request.addParameter('lines', TYPES.TVP, orderLines);

request.on('row', (columns) => {
  console.log(columns.map((column) => column.value ?? 'NULL').join(' | '));
});

connection.callProcedure(request);
```

The procedure's `OUTPUT` clause returns one row per inserted line. The `LineID` values depend on how many rows the staging table already received:

```output
1 | 680 | 2 | 1431.5 | Rush order
2 | 706 | 1 | 1431.5 | NULL
3 | 707 | 4 | 34.99 | Gift wrap
Procedure completed
```

The procedure uses `SET NOCOUNT ON`, so the completion callback's `rowCount` is `0`. Read the rows from the `OUTPUT` clause instead. For more information about output parameters and return values, see [Stored procedures](stored-procedures.md).

## Query a table-valued parameter with execSql

Use `execSql` when you want to join a set of client values to server data without a stored procedure. Refer to the parameter as `@lines` in the statement:

```javascript
const sql = `
  SELECT l.ProductID, p.Name, l.Quantity * l.UnitPrice AS LineTotal
  FROM @lines AS l
  LEFT OUTER JOIN SalesLT.Product AS p
    ON p.ProductID = l.ProductID
  ORDER BY l.ProductID`;

const request = new Request(sql, (err, rowCount) => {
  if (err) {
    console.error('Query failed:', err.message);
    return;
  }
  console.log(`${rowCount} rows returned`);
});

request.addParameter('lines', TYPES.TVP, {
  ...orderLines,
  rows: [[680, 2, 1431.50, null], [707, 4, 34.99, null], [999999, 1, 10.00, null]]
});

request.on('row', (columns) => {
  console.log(columns.map((column) => column.value ?? 'NULL').join(' | '));
});

connection.execSql(request);
```

On an unmodified AdventureWorksLT database, the output is:

```output
680 | HL Road Frame - Black, 58 | 2863
707 | Sport-100 Helmet, Red | 139.96
999999 | NULL | 10
3 rows returned
```

Product `999999` doesn't exist, so the `LEFT OUTER JOIN` returns NULL for its name. If the type named in `name` and `schema` doesn't exist, `execSql` fails with `EREQUEST` error 351: `Column, parameter, or variable @lines. : Cannot find data type SalesLT.NoSuchType.`

## Stream rows from an async source

The `rows` property also accepts an async iterable, such as an async generator. Tedious reads rows from it while it writes the request, so you don't have to collect the whole set in an array first:

```javascript
async function* readOrderLines() {
  // Stand-in for a file reader, queue consumer, or API client.
  const source = [
    { productId: 712, quantity: 3, price: 8.99 },
    { productId: 715, quantity: 1, price: 49.99 }
  ];

  for (const line of source) {
    yield [line.productId, line.quantity, line.price, 'Streamed'];
  }
}

const request = new Request('SalesLT.usp_TediousTvpInsertOrderLines', (err) => {
  console.log(err ? `Procedure failed: ${err.message}` : 'Procedure completed');
});

request.addParameter('lines', TYPES.TVP, { ...orderLines, rows: readOrderLines() });

request.on('row', (columns) => {
  console.log(columns.map((column) => column.value ?? 'NULL').join(' | '));
});

connection.callProcedure(request);
```

After the procedure call in [Call a stored procedure with a table-valued parameter](#call-a-stored-procedure-with-a-table-valued-parameter), the output is:

```output
4 | 712 | 3 | 8.99 | Streamed
5 | 715 | 1 | 49.99 | Streamed
Procedure completed
```

The server still receives the whole TVP as one parameter of one request, and the statement sees every row the source yields. An async source reduces memory in your process. It doesn't split the work into batches on the server.

## Handle errors

TVP failures come from two places:

- **Client validation**: Tedious checks each row before it sends it. A row that isn't an array, a row with the wrong number of values, or a value that the column type can't represent fails with `InputError`. The `message` names the parameter, and `cause.message` names the row, and the column when it applies. `InputError` is exported from `tedious` and has no `code` property.
- **Server validation**: The server checks each value against the table type. A value that violates the type, such as NULL in a column declared `NOT NULL` or a string longer than the column, produces two server errors. Tedious passes them to the callback as one `AggregateError`. Its `errors` array holds one `RequestError` object for each server message.

The following snippet reports both kinds of failure. It sends NULL to the `NOT NULL` column `ProductID`. Get `InputError` with `const { InputError } = require('tedious');`.

```javascript
function describe(err) {
  if (err instanceof AggregateError) {
    return err.errors.map((e) => `${e.code} ${e.number}: ${e.message}`).join('\n');
  }
  if (err instanceof InputError) {
    return `InputError: ${err.message} (${err.cause?.message})`;
  }
  return `${err.code} ${err.number}: ${err.message}`;
}

const request = new Request('SalesLT.usp_TediousTvpInsertOrderLines', (err) => {
  console.log(err ? describe(err) : 'Succeeded');
});

request.addParameter('lines', TYPES.TVP, { ...orderLines, rows: [[null, 1, 10.00, null]] });

connection.callProcedure(request);
```

```output
EREQUEST 515: Cannot insert the value NULL into column 'ProductID', table '@lines'; column does not allow nulls. INSERT fails.
EREQUEST 8061: The data for table-valued parameter "@lines" doesn't conform to the table type of the parameter. SQL Server error is: 515, state: 2
```

The same request with other values shows these behaviors:

- An empty `rows` array is valid. The procedure runs and inserts nothing.
- A TVP value of `null` fails on the server with error 8060: `A null table-valued parameter is required to be sent as a default parameter.` To send no rows, pass an empty `rows` array.
- A row with fewer values than `columns` fails with `InputError`, and `cause.message` is `TVP row at index 0 has 3 value(s), but 4 column(s) are declared`.
- A value that the column type can't represent, such as `70000` for `TYPES.SmallInt`, fails with `InputError`, and `cause.message` is `TVP column 'Quantity' has invalid data at row index 0`.
- Tedious raises `InputError` while it writes the rows to the request. For a large TVP, it might already have sent the packets for earlier rows. The request fails, and the connection stays usable for the next request. A 50,000-row TVP with an invalid value in the last row fails this way.
- Tedious doesn't check string length against the column `length`. A 60-character `Note` fails on the server with error 8037 (`Data type 0xE7 has an invalid data length or metadata length.`) and then error 8061.
- When `columns` and every row have fewer entries than the table type declares, the server fails the request with error 500: `Trying to pass a table-valued parameter with 3 column(s) where the corresponding user-defined table type requires 4 column(s).`
- When `columns` isn't an array, or `rows` is neither an array nor an async iterable, the request fails with `EPARAM`: `Validation failed for parameter 'lines'. Invalid table.`

The server converts a value when the descriptor type differs from the table type column and the conversion is valid. For example, a column described as `TYPES.NVarChar` is accepted for a **smallint** column when its values convert to numbers. Match the descriptor types to the table type so a conversion failure doesn't surface as a server error at run time.

For more information about `RequestError` properties and retry decisions, see [Error handling](error-handling.md).

## Permissions

To create the sample objects, you need:

- `CREATE TYPE` permission in the database and `ALTER` permission on the `SalesLT` schema. For more information, see [CREATE TYPE](../../../t-sql/statements/create-type-transact-sql.md#permissions).
- `CREATE TABLE` and `CREATE PROCEDURE` permissions in the database, and `ALTER` permission on the schema.

To call a stored procedure with a TVP, or to declare a TVP parameter in `execSql`, the caller needs `EXECUTE` and `REFERENCES` permissions on the table type, or on the schema or database that contains it. For more information, see [Use table-valued parameters](../../../relational-databases/tables/use-table-valued-parameters-database-engine.md#permissions). Calling the stored procedure also requires `EXECUTE` on the procedure.

```sql
GRANT EXECUTE ON OBJECT::SalesLT.usp_TediousTvpInsertOrderLines TO <user_id>;
GRANT EXECUTE, REFERENCES ON TYPE::SalesLT.TediousTvpOrderLine TO <user_id>;
```

A caller that has `EXECUTE` on the procedure but not on the type fails with `EREQUEST` error 229: `The EXECUTE permission was denied on the object 'TediousTvpOrderLine', database 'AdventureWorksLT', schema 'SalesLT'.` The caller doesn't need permissions on the staging table, because ownership chaining covers the procedure's `INSERT`.

The `execSql` example reads `SalesLT.Product` directly, outside a procedure, so its caller also needs `SELECT` permission on that table:

```sql
GRANT SELECT ON OBJECT::SalesLT.Product TO <user_id>;
```

## Limitations

- The server doesn't maintain statistics on TVP columns. A query that joins a large TVP to other tables might get a poor plan, because the optimizer has no statistics for the TVP. If the plan matters, insert the rows into a temporary table inside the procedure, or use [bulk operations](bulk-operations.md) to load a staging table.
- A TVP is read-only in the procedure or statement that receives it.
- A TVP is input only. The server doesn't return rows through it.
- The server rejects a NULL TVP sent by Tedious with error 8060. Pass an empty `rows` array instead.
- The whole TVP travels in one request. A large TVP holds the connection until the server receives every row, and the [request timeout](connection-options.md#choose-request-timeouts) covers the whole transfer.
- TVPs perform well for loads of fewer than about 1,000 rows. Bulk load has a higher startup cost and scales better for larger loads. For more information, see [Table-valued parameters vs. BULK INSERT operations](../../../relational-databases/tables/use-table-valued-parameters-database-engine.md#BulkInsert).

## Clean up resources

Drop the procedure first, then the table, then the type. While the procedure exists, `DROP TYPE` fails with error 3732: `Cannot drop type 'SalesLT.TediousTvpOrderLine' because it is being referenced by object 'usp_TediousTvpInsertOrderLines'. There may be other objects that reference this type.`

```sql
DROP PROCEDURE IF EXISTS SalesLT.usp_TediousTvpInsertOrderLines;
DROP TABLE IF EXISTS SalesLT.TediousTvpOrderLineStage;
DROP TYPE IF EXISTS SalesLT.TediousTvpOrderLine;
```

## Related content

- [Stored procedures](stored-procedures.md)
- [Bulk operations](bulk-operations.md)
- [Data type mappings](data-type-mappings.md)
- [Error handling](error-handling.md)
- [Use table-valued parameters (Database Engine)](../../../relational-databases/tables/use-table-valued-parameters-database-engine.md)
- [CREATE TYPE (Transact-SQL)](../../../t-sql/statements/create-type-transact-sql.md)
