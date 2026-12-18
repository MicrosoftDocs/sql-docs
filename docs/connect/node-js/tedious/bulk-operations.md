---
title: "Bulk Operations with Tedious"
titleSuffix: Microsoft SQL
description: "Load many rows into a Microsoft SQL table from Node.js with the Tedious bulk load API, including streaming sources, bulk options, staging tables, and error handling."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/16/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Bulk operations with Tedious

The Tedious bulk load API sends rows to a table through the Tabular Data Stream (TDS) bulk copy protocol, the same protocol that the [bcp utility](../../../tools/bcp/bcp-utility.md) uses. A bulk load sends all rows as one operation, so it avoids the per-statement overhead of running one `INSERT` per row.

Use bulk load when you insert more than about a thousand rows, or when the rows come from a file, a queue, or another streaming source. To send a smaller set of rows to a stored procedure for set-based logic, use [table-valued parameters](table-valued-parameters.md).

The snippets in this article assume an open `connection`, a Tedious `Connection` connected to a database where you can create tables, and `TYPES` and `Request` from `require('tedious')`. To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The `query` and `transaction` helpers in [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql) don't expose their connection. To bulk load in a service built on that sample, add a function to `app.js` that gets a connection with `pool.acquire()` and returns it with `pool.release(connection)` after the load callback runs. The snippets that use `await` run inside an async function.

## Create the sample tables

Run this script in a query editor connected to your database. It creates a target table with a primary key, a default constraint, and a check constraint. It also creates an audit table and an AFTER INSERT trigger that writes one audit row each time the trigger runs.

To run the script, you need permission to create tables and a trigger in the `dbo` schema. For the permissions the bulk load itself needs, see [Permissions](#permissions).

```sql
DROP TABLE IF EXISTS dbo.TediousBulkOrderLine, dbo.TediousBulkAudit;
GO

CREATE TABLE dbo.TediousBulkOrderLine
(
    LineID int NOT NULL CONSTRAINT PK_TediousBulkOrderLine PRIMARY KEY,
    ProductName nvarchar(50) NOT NULL,
    Quantity int NULL
        CONSTRAINT DF_TediousBulkOrderLine_Quantity DEFAULT (1)
        CONSTRAINT CK_TediousBulkOrderLine_Quantity CHECK (Quantity > 0),
    UnitPrice decimal(18, 2) NOT NULL
);
GO

CREATE TABLE dbo.TediousBulkAudit
(
    AuditID int IDENTITY(1, 1) PRIMARY KEY,
    RowsInserted int NOT NULL
);
GO

CREATE TRIGGER dbo.TediousBulkOrderLine_Insert
ON dbo.TediousBulkOrderLine
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.TediousBulkAudit (RowsInserted)
    SELECT COUNT(*) FROM inserted;
END;
GO
```

## Bulk load API

A bulk load has three steps:

1. Call `connection.newBulkLoad(table, [options], callback)` to create the `BulkLoad` object. The callback receives `(err, rowCount)` when the load finishes.
1. Call `bulkLoad.addColumn(name, type, options)` once for each column you send, in the order of the values in each row.
1. Call `connection.execBulkLoad(bulkLoad, rows)` to start the load.

Always pass the options object to `addColumn`, even when it's empty (`{}`). Without it, `addColumn` throws `TypeError: Cannot read properties of undefined (reading 'output')`. The column options are:

| Option | Default | Description |
| --- | --- | --- |
| `length` | None | Maximum length for string and binary types. Use `Infinity` for **nvarchar(max)**, **varchar(max)**, and **varbinary(max)**. Required for `TYPES.Vector` columns, where it sets the number of dimensions. |
| `precision` | None | Precision for **decimal** and **numeric**. |
| `scale` | None | Scale for **decimal**, **numeric**, and the time types. |
| `nullable` | `true` | Whether the column accepts NULL. Set `false` for every column that the table declares `NOT NULL`. If you declare a column nullable that the table defines as `NOT NULL`, the server rejects the load with error 4816: `Invalid column type from bcp client for colid 1.` If you set `false` and send NULL, the server rejects the load with error 515. |
| `objName` | The column name | Property name to read from object rows, when it differs from the column name. |

`execBulkLoad` accepts any of these row sources:

- An array of rows.
- A synchronous iterable, such as a generator function.
- An async iterable, such as an async generator.

Each row is either an array of values in `addColumn` order, or an object whose property names match the column names (or their `objName`). Tedious requests rows from an iterable only as it writes them, so an iterable source doesn't need to hold every row in memory.

You can send columns in a different order than the table, and you can leave out columns that are nullable or have a default.

### Bulk load options

Pass these options in the second argument of `newBulkLoad`. All options default to `false` or empty, which matches the defaults of the bcp utility.

| Option | Effect when `true` |
| --- | --- |
| `checkConstraints` | The server checks `CHECK` and `FOREIGN KEY` constraints for each row. When `false`, the server doesn't check them and marks them as not trusted. |
| `fireTriggers` | The server runs the table's `INSERT` triggers once for the load. When `false`, the triggers don't run. |
| `keepNulls` | NULL values stay NULL. When `false`, a NULL value in a column with a default constraint is replaced by the default. |
| `lockTable` | The load takes a table-level bulk update lock (`TABLOCK`) for the duration of the load. |
| `order` | An object such as `{ LineID: 'ASC' }` that tells the server the rows arrive sorted by those columns. Send rows in that order. |

An invalid option value makes `newBulkLoad` throw `TypeError`, for example `The "options.keepNulls" property must be of type boolean.`

Tedious sends these options as the `CHECK_CONSTRAINTS`, `FIRE_TRIGGERS`, `KEEP_NULLS`, `TABLOCK`, and `ORDER` hints of the bulk insert. For more information about the hints, see the `-h` option of the [bcp utility](../../../tools/bcp/bcp-utility.md) and [Keep nulls or default values during bulk import](../../../relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server.md).

## Load an array of rows

Create the `BulkLoad`, add the columns, and pass the rows as an array:

```javascript
const options = { checkConstraints: true, fireTriggers: true };

const bulkLoad = connection.newBulkLoad('dbo.TediousBulkOrderLine', options, (err, rowCount) => {
  if (err) {
    console.error('Bulk load failed:', err.message);
    return;
  }
  console.log(`Bulk load inserted ${rowCount} rows`);
});

bulkLoad.addColumn('LineID', TYPES.Int, { nullable: false });
bulkLoad.addColumn('ProductName', TYPES.NVarChar, { length: 50, nullable: false });
bulkLoad.addColumn('Quantity', TYPES.Int, {});
bulkLoad.addColumn('UnitPrice', TYPES.Decimal, { precision: 18, scale: 2, nullable: false });

connection.execBulkLoad(bulkLoad, [
  [1, 'HL Road Frame - Black, 58', 2, 1431.50],
  [2, 'Sport-100 Helmet, Red', 4, 34.99],
  [3, 'Mountain Bike Socks, M', 6, 9.50]
]);
```

```output
Bulk load inserted 3 rows
```

The callback's `rowCount` is the number of rows the server inserted. With `fireTriggers: true`, the trigger runs once for the whole load, not once per row: `dbo.TediousBulkAudit` gets one row with `RowsInserted` set to 3.

## Stream rows from a file

Pass an async generator to load a file without reading it into memory first. This example reads a file named `order-lines.csv`:

```csv
LineID,ProductName,Quantity,UnitPrice
10,Road Bottle Cage,3,8.99
11,Water Bottle - 30 oz.,12,4.99
12,Patch Kit/8 Patches,,2.29
13,Long-Sleeve Logo Jersey M,2,49.99
```

The generator reads the file one line at a time and yields one object row for each line. Create `bulkLoad` with the same options and columns as in the previous section, and then pass the generator to `execBulkLoad` in place of the array:

```javascript
const fs = require('node:fs');
const readline = require('node:readline');

async function* readCsv(path) {
  const lines = readline.createInterface({ input: fs.createReadStream(path) });
  let header;
  for await (const line of lines) {
    if (!line.trim()) continue;
    const fields = line.split(',');
    if (!header) {
      header = fields;
      continue;
    }
    const row = Object.fromEntries(header.map((name, i) => [name, fields[i]]));
    yield {
      LineID: Number(row.LineID),
      ProductName: row.ProductName,
      Quantity: row.Quantity === '' ? null : Number(row.Quantity),
      UnitPrice: row.UnitPrice
    };
  }
}

connection.execBulkLoad(bulkLoad, readCsv('order-lines.csv'));
```

The load inserts four rows. The empty `Quantity` for `LineID` 12 becomes `null`, and because the load doesn't set `keepNulls`, the server stores the column default of `1`. The generator passes `UnitPrice` as a string, and the load accepts it for the **decimal** column.

The CSV parsing in this example splits on commas and doesn't handle quoted fields. Use a CSV parser for real files.

## Compare bulk load options

The following snippet wraps a bulk load in a promise. It loads two rows with the default options, and then one row with `keepNulls`, `checkConstraints`, and `fireTriggers` set to `true`:

```javascript
function load(options, rows) {
  return new Promise((resolve, reject) => {
    const bulkLoad = connection.newBulkLoad('dbo.TediousBulkOrderLine', options,
      (err, rowCount) => (err ? reject(err) : resolve(rowCount)));
    bulkLoad.addColumn('LineID', TYPES.Int, { nullable: false });
    bulkLoad.addColumn('ProductName', TYPES.NVarChar, { length: 50, nullable: false });
    bulkLoad.addColumn('Quantity', TYPES.Int, {});
    bulkLoad.addColumn('UnitPrice', TYPES.Decimal, { precision: 18, scale: 2, nullable: false });
    connection.execBulkLoad(bulkLoad, rows);
  });
}

await load({}, [
  [20, 'Default options, NULL quantity', null, 1.00],
  [21, 'Default options, negative quantity', -5, 1.00]
]);

await load({ keepNulls: true, checkConstraints: true, fireTriggers: true }, [
  [22, 'keepNulls, NULL quantity', null, 1.00]
]);
```

With the default options:

- The trigger doesn't run, so the audit table misses the load. Only the second load added an audit row.
- The NULL `Quantity` for `LineID 20` is replaced by the default value `1`.
- The negative `Quantity` for `LineID 21` is inserted even though it violates the `CHECK` constraint, and the server marks the constraint as not trusted. The `is_not_trusted` column in `sys.check_constraints` is `1` for `CK_TediousBulkOrderLine_Quantity`.

With `keepNulls: true`, `LineID 22` keeps its NULL value. The `CHECK` constraint allows NULL, so `checkConstraints: true` accepts the row.

> [!CAUTION]
> When `checkConstraints` is `false`, a bulk load can insert rows that violate `CHECK` and `FOREIGN KEY` constraints, and the query optimizer stops using the affected constraints. Set `checkConstraints: true` unless you validate the data another way. To check the existing rows and mark the constraint as trusted again, run `ALTER TABLE dbo.TediousBulkOrderLine WITH CHECK CHECK CONSTRAINT CK_TediousBulkOrderLine_Quantity;`. That statement fails while `LineID 21` is in the table.

## Load a staging table in a transaction

A common pattern loads rows into a temporary staging table and then merges them into the target with Transact-SQL (T-SQL). The following snippet defines two promise helpers. It then uses `getTableCreationSql()` to build the staging table from the column definitions:

```javascript
const batch = (sql) => new Promise((resolve, reject) => {
  connection.execSqlBatch(new Request(sql, (err, rowCount) => (err ? reject(err) : resolve(rowCount))));
});
const run = (method) => new Promise((resolve, reject) => {
  connection[method]((err) => (err ? reject(err) : resolve()));
});

let finish;
const staged = new Promise((resolve, reject) => {
  finish = (err, rowCount) => (err ? reject(err) : resolve(rowCount));
});

const bulkLoad = connection.newBulkLoad('#TediousBulkStage', finish);
bulkLoad.addColumn('LineID', TYPES.Int, { nullable: false });
bulkLoad.addColumn('ProductName', TYPES.NVarChar, { length: 50, nullable: false });
bulkLoad.addColumn('Quantity', TYPES.Int, {});
bulkLoad.addColumn('UnitPrice', TYPES.Decimal, { precision: 18, scale: 2, nullable: false });

const createStage = bulkLoad.getTableCreationSql();
console.log(createStage);
await batch(createStage);
```

Bulk load three rows into the stage in a transaction, and then insert only the rows whose `LineID` isn't already in the target. `LineID` 3 is already in the target from [Load an array of rows](#load-an-array-of-rows), so the insert adds two rows:

```javascript
await run('beginTransaction');
try {
  connection.execBulkLoad(bulkLoad, [
    [30, 'HL Mountain Seat Assembly', 1, 196.92],
    [31, 'LL Touring Handlebars', 2, 46.09],
    [3, 'Duplicate of an existing LineID', 1, 1.00]
  ]);
  console.log(`Staged ${await staged} rows`);

  const inserted = await batch(`
    INSERT INTO dbo.TediousBulkOrderLine (LineID, ProductName, Quantity, UnitPrice)
    SELECT s.LineID, s.ProductName, s.Quantity, s.UnitPrice
    FROM #TediousBulkStage AS s
    WHERE NOT EXISTS (SELECT 1 FROM dbo.TediousBulkOrderLine AS t WHERE t.LineID = s.LineID);`);

  await run('commitTransaction');
  console.log(`Committed ${inserted} new rows from the stage`);
} catch (err) {
  if (connection.inTransaction) {
    await run('rollbackTransaction');
  }
  throw err;
}
```

```output
CREATE TABLE #TediousBulkStage(
[LineID] int NOT NULL,
[ProductName] nvarchar(50) NOT NULL,
[Quantity] int NULL,
[UnitPrice] decimal(18, 2) NOT NULL
)
Staged 3 rows
Committed 2 new rows from the stage
```

Create the temporary table with `execSqlBatch`, not `execSql`. `execSql` runs the statement through `sp_executesql`, and a temporary table created there is dropped when that call ends. The bulk load then fails with two 208 errors: `Invalid object name '#TediousBulkStage'.` A temporary table created with `execSqlBatch` lasts until the connection closes, so the bulk load on the same connection can see it.

A bulk load runs inside the connection's open transaction. If you roll back the transaction, the server removes the bulk loaded rows. For more information about transaction methods, see [Transactions](transactions.md).

## Handle errors

A bulk load fails as one unit. When the server rejects a row, the load inserts nothing, including the rows that come before the bad row. Tedious reports the failure through the `newBulkLoad` callback:

```javascript
const bulkLoad = connection.newBulkLoad('dbo.TediousBulkOrderLine', { checkConstraints: true }, (err, rowCount) => {
  if (err) {
    console.log(`${err.code} ${err.number}: ${err.message}`);
    return;
  }
  console.log(`Bulk load inserted ${rowCount} rows`);
});

bulkLoad.addColumn('LineID', TYPES.Int, { nullable: false });
bulkLoad.addColumn('ProductName', TYPES.NVarChar, { length: 50, nullable: false });
bulkLoad.addColumn('Quantity', TYPES.Int, {});
bulkLoad.addColumn('UnitPrice', TYPES.Decimal, { precision: 18, scale: 2, nullable: false });
bulkLoad.setTimeout(30000);

connection.execBulkLoad(bulkLoad, [
  [800, 'Good row', 1, 1.00],
  [801, 'Bad row', -1, 1.00]
]);
```

```output
EREQUEST 547: The INSERT statement conflicted with the CHECK constraint "CK_TediousBulkOrderLine_Quantity". The conflict occurred in database "test1", table "dbo.TediousBulkOrderLine", column 'Quantity'.
```

Neither row is in the table after the load. The message names your database in place of `test1`. The following failures each reach the callback, and the same connection can run the next load afterward:

| Failure | Error | Source |
| --- | --- | --- |
| `CHECK` constraint violation with `checkConstraints: true` | `EREQUEST` 547 | Server |
| Duplicate primary key | `EREQUEST` 2627 | Server |
| String longer than the target column | `EREQUEST` 4815: `Received an invalid column length from the bcp client for colid 2.` | Server. Tedious doesn't check the value against `length`. |
| Value that the column type can't represent, such as `'not a number'` for `TYPES.Int` | `InputError` with no `code`. `InputError` extends `TypeError`, so `err.name` is `TypeError`. The `message` is `Column 'Quantity' could not be validated at row index 0`, and `cause.message` is `Invalid number.` | Tedious, before the row is sent |
| Column that doesn't exist in the target table | `UNKNOWN` | Tedious appends a hint that the `BulkLoad` columns don't match the table. |
| `bulkLoad.setTimeout(milliseconds)` expires | `ETIMEOUT` | Tedious |
| `connection.cancel()` | `ECANCEL` | Tedious |

Without `checkConstraints`, the `CHECK` violation doesn't fail. The row is inserted, as the options example shows. If the declared type of a column differs from the table, the server converts the value when it can.

`bulkLoad.setTimeout(milliseconds)` sets a timeout for this load. Without it, the load uses the connection's `requestTimeout`. For more information, see [Choose request timeouts](connection-options.md#choose-request-timeouts). For more information about `RequestError` properties and retry decisions, see [Error handling](error-handling.md).

## Permissions

The bulk load needs `INSERT` permission on the target table. The [bcp utility permissions](../../../tools/bcp/bcp-utility.md#permissions) also list `SELECT`, but that applies to the **bcp** utility. A Tedious bulk load doesn't need it:

```sql
GRANT INSERT ON OBJECT::dbo.TediousBulkOrderLine TO <user_id>;
```

The caller also needs `ALTER` permission on the table if either of these conditions is true:

- The table has `CHECK` constraints and `checkConstraints` isn't `true`.
- The table has triggers and `fireTriggers` isn't `true`.

Otherwise, the load fails with `EREQUEST` error 5304: `Bulk copy failed. User does not have ALTER TABLE permission on table 'dbo.TediousBulkOrderLine'. ALTER TABLE permission is required on the target table of a bulk copy operation if the table has triggers or check constraints, but 'FIRE_TRIGGERS' or 'CHECK_CONSTRAINTS' bulk hints are not specified as options to the bulk copy command.` Setting `checkConstraints: true` and `fireTriggers: true` avoids the need for `ALTER`.

A database user with only `INSERT` on the target table can load into a table with an identity column, with `lockTable`, and with `keepNulls`. That user can also load the sample table when the load sets `checkConstraints` and `fireTriggers`. A Tedious bulk load doesn't need the `ADMINISTER BULK OPERATIONS` permission that [BULK INSERT](../../../t-sql/statements/bulk-insert-transact-sql.md#permissions) requires. `BULK INSERT` reads a file that the server can access, and a Tedious bulk load sends the rows from the client.

## Limitations

- After a cancel or timeout, Tedious keeps reading rows from an iterable source until its internal 8-KB write buffer fills, and only then closes the source. A source that waits a long time between rows can keep the Node.js process running long after the load fails. Stop the source yourself when the load callback reports an error.
- A bulk load holds the connection for its whole duration. You can't run another request on the same connection until the callback runs.
- The rows for one `execBulkLoad` call are one operation. To commit in smaller units, split the source and call `newBulkLoad` and `execBulkLoad` once per batch.
- Tedious doesn't validate string and binary lengths against `length`. The server rejects a value that's too long with error 4815, which reports the column by its position.
- Bulk load has a higher startup cost than a table-valued parameter (TVP). For fewer than about 1,000 rows, a TVP might be faster. For more information, see [Table-valued parameters vs. BULK INSERT operations](../../../relational-databases/tables/use-table-valued-parameters-database-engine.md#BulkInsert).

Measure throughput on your own network and server. Round-trip latency and server load change the result more than the client code does. For more information, see [Performance tuning](performance-tuning.md).

## Clean up resources

Dropping the target table also drops its trigger and constraints.

```sql
DROP TABLE IF EXISTS dbo.TediousBulkOrderLine;
DROP TABLE IF EXISTS dbo.TediousBulkAudit;
```

## Related content

- [Table-valued parameters](table-valued-parameters.md)
- [Transactions](transactions.md)
- [Error handling](error-handling.md)
- [Data type mappings](data-type-mappings.md)
- [Performance tuning](performance-tuning.md)
- [bcp utility](../../../tools/bcp/bcp-utility.md)
- [Keep nulls or default values during bulk import](../../../relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server.md)
