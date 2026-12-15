---
title: "Data Type Mappings for Tedious"
titleSuffix: Microsoft SQL
description: "Reference for how Tedious maps SQL Server data types to TYPES constants and JavaScript values, including bigint, decimal, date and time, json, and vector."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: reference
ai-usage: ai-assisted
---

# Data type mappings for Tedious

Tedious uses two mappings. When you add a parameter, you pick one of the `TYPES` constants, and Tedious converts your JavaScript value to that SQL type. When you read a row, Tedious converts each column to a JavaScript value based on the column's type metadata.

This article lists both mappings and shows where values change on the way through: large integers, decimal precision, time zones, and types that Tedious can't send as parameters.

The snippets assume that you import `Request` and `TYPES` as shown in [Import TYPES](#import-types), and that `connection` is an open Tedious `Connection`. To set up a project and connection, see [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The snippets that use only `SELECT` work in any database.

## Import TYPES

```javascript
const { Request, TYPES } = require('tedious');
```

Pass one of the `TYPES` constants to `addParameter` or `addOutputParameter`. The options object sets `length`, `precision`, and `scale`:

```javascript
request.addParameter('name', TYPES.NVarChar, 'Road Frame', { length: 50 });
request.addParameter('price', TYPES.Decimal, 24.49, { precision: 10, scale: 2 });
```

Tedious declares a string parameter with the length of the value when you don't pass `length`, which can add a cached plan for each distinct length. For more information, see [Queries and statements](queries-statements.md).

## Type mapping reference

The **Metadata type** column is `column.metadata.type.name` for a nullable column that a query returns. A `NOT NULL` **bit**, integer, **money**, **smallmoney**, **real**, or **float** column reports the fixed-length name instead, such as `Bit`, `Int`, or `Money`. Expressions vary: a literal `1` reports `Int`, and `SUM` over an **int** column reports `IntN`. **decimal** and **numeric** report `DecimalN` and `NumericN` either way. The **JavaScript value** column is what Tedious returns in `column.value`. A NULL value is always `null`.

| SQL type | TYPES constant | Metadata type | JavaScript value |
| --- | --- | --- | --- |
| **bit** | `Bit` | `BitN` | `boolean` |
| **tinyint** | `TinyInt` | `IntN` | `number` |
| **smallint** | `SmallInt` | `IntN` | `number` |
| **int** | `Int` | `IntN` | `number` |
| **bigint** | `BigInt` | `IntN` | `string` |
| **decimal** | `Decimal` | `DecimalN` | `number` |
| **numeric** | `Numeric` | `NumericN` | `number` |
| **money** | `Money` | `MoneyN` | `number` |
| **smallmoney** | `SmallMoney` | `MoneyN` | `number` |
| **real** | `Real` | `FloatN` | `number` |
| **float** | `Float` | `FloatN` | `number` |
| **char** | `Char` | `Char` | `string`, padded with spaces |
| **varchar** | `VarChar` | `VarChar` | `string` |
| **nchar** | `NChar` | `NChar` | `string`, padded with spaces |
| **nvarchar** | `NVarChar` | `NVarChar` | `string` |
| **binary** | `Binary` | `Binary` | `Buffer` |
| **varbinary** | `VarBinary` | `VarBinary` | `Buffer` |
| **text** | `Text` | `Text` | `string` |
| **ntext** | `NText` | `NText` | `string` |
| **image** | `Image` | `Image` | `Buffer` |
| **date** | `Date` | `Date` | `Date` at midnight |
| **time** | `Time` | `Time` | `Date` on January 1, 1970 |
| **datetime** | `DateTime` | `DateTimeN` | `Date` |
| **smalldatetime** | `SmallDateTime` | `DateTimeN` | `Date` |
| **datetime2** | `DateTime2` | `DateTime2` | `Date` |
| **datetimeoffset** | `DateTimeOffset` | `DateTimeOffset` | `Date`, offset removed |
| **uniqueidentifier** | `UniqueIdentifier` | `UniqueIdentifier` | `string`, uppercase |
| **xml** | `Xml`, not supported for parameters | `Xml` | `string` |
| **sql_variant** | `Variant`, not supported for parameters | `Variant` | Value of the base type |
| **hierarchyid**, other CLR types | `UDT`, not supported for parameters | `UDT` | `Buffer` |
| **json** | None. Send `NVarChar`. | `VarChar` | `string` |
| **vector** | None. Send `NVarChar`. | `VarChar` | `string` |
| Table-valued parameter | `TVP` | Not applicable | Not applicable |

For table-valued parameters, see [Table-valued parameters](table-valued-parameters.md).

### Read values and their types

In the `row` event, read each value from `column.value` and its type from `column.metadata.type.name`:

```javascript
const sql = `SELECT
  CAST(9007199254740993 AS bigint) AS [bigint],
  CAST(12345678901234567.89 AS decimal(38, 2)) AS [decimal],
  CAST('2026-12-02 13:45:30.1234567 +05:30' AS datetimeoffset(7)) AS [datetimeoffset],
  CAST('6f9619ff-8b86-d011-b42d-00c04fc964ff' AS uniqueidentifier) AS [uniqueidentifier];`;

const request = new Request(sql, (err) => {
  if (err) console.error('Query failed:', err.message);
});

request.on('row', (columns) => {
  for (const { metadata, value } of columns) {
    console.log(metadata.colName, metadata.type.name, value?.constructor.name, value);
  }
});

connection.execSql(request);
```

```output
bigint IntN String 9007199254740993
decimal DecimalN Number 12345678901234568
datetimeoffset DateTimeOffset Date 2026-12-02T08:15:30.123Z
uniqueidentifier UniqueIdentifier String 6F9619FF-8B86-D011-B42D-00C04FC964FF
```

Values of the types in the reference table convert as follows:

- **bigint** returns a string, so `9007199254740993` keeps every digit.
- **decimal(38, 2)** and **money** return a JavaScript `number`, so `12345678901234567.89` becomes `12345678901234568`, and `922337203685477.5807` becomes `922337203685477.6`.
- **real** returns the single-precision value, so `1.1` becomes `1.100000023841858`.
- **char** and **nchar** keep their trailing spaces.
- **time** returns a JavaScript `Date` on January 1, 1970.
- **datetimeoffset** `13:45:30.1234567 +05:30` returns the same instant in UTC, `08:15:30.123Z`, without the offset.
- **uniqueidentifier** returns uppercase hexadecimal.
- **sql_variant** returns the value of its base type, so `CAST(42 AS sql_variant)` returns the `number` `42`.
- **hierarchyid** returns the raw bytes as a Node.js `Buffer`.

## Numeric values

### bigint

Tedious returns **bigint** columns as strings because a JavaScript `number` can't represent every 64-bit integer. Values above `Number.MAX_SAFE_INTEGER` (9,007,199,254,740,991) lose digits when converted to `number`. Convert with `BigInt(value)` when you need arithmetic.

To send a large **bigint** parameter, pass a JavaScript `bigint` or a string to `TYPES.BigInt`. A JavaScript `number` is rounded before Tedious sees it. The table in [Send parameters of each type](#send-parameters-of-each-type) shows all three forms.

### decimal, numeric, and money

Tedious returns **decimal**, **numeric**, **money**, and **smallmoney** as JavaScript `number` values. A JavaScript `number` holds about 15 to 17 significant digits, so wider values lose precision on read. When you need exact values, convert to a string in the query, for example `CONVERT(varchar(40), Amount)`, and parse the string with a decimal library.

For `TYPES.Decimal` and `TYPES.Numeric` parameters:

- Without options, Tedious declares `decimal(18, 0)` and the server rounds the fractional part. For example, `123.45` becomes `123`.
- Pass `precision` and `scale` to keep the fraction.
- The maximum precision is 38. A precision of 39 fails on the server with error 8017.
- A value with more digits than the declared `precision` and `scale` allow, such as `12345.67` with `{ precision: 5, scale: 2 }`, isn't checked by Tedious. The server rejects it with error 8023, `The supplied value is not a valid instance of data type decimal`. The connection stays usable for the next request.
- A value too large for precision 38, such as `1e40`, fails in Tedious with `InputError`, and the request isn't sent.

For more information, see [decimal and numeric](../../../t-sql/data-types/decimal-and-numeric-transact-sql.md).

### Send parameters of each type

Pass the `TYPES` constant and options that match the target column.

For `TYPES.BigInt`, send a value that doesn't fit a JavaScript `number` as a JavaScript `bigint` or a string. `TYPES.Decimal` and `TYPES.Numeric` convert every value, including a string, to a JavaScript `number`, so `'12345678901234567.89'` arrives as `12345678901234567.68`. To send an exact decimal with more than 15 significant digits, send it as `TYPES.NVarChar` and convert it on the server, for example `CONVERT(decimal(38, 2), @amount)`.

The following snippet sends a **bigint**, a **decimal**, and an **nvarchar** value:

```javascript
const request = new Request('SELECT @big AS big, @price AS price, @name AS name;', (err) => {
  if (err) console.error(err.code, err.message);
});

request.addParameter('big', TYPES.BigInt, 9007199254740993n);
request.addParameter('price', TYPES.Decimal, 123.45, { precision: 10, scale: 2 });
request.addParameter('name', TYPES.NVarChar, 'Ωμέγα');

request.on('row', (columns) => {
  console.log(columns.map((column) => column.value));
});

connection.execSql(request);
```

```output
[ '9007199254740993', 123.45, 'Ωμέγα' ]
```

The following table shows the result of sending each parameter in the query `SELECT @p AS value;` on one connection, in a database with the `SQL_Latin1_General_CP1_CI_AS` collation. The connection stays usable after each error.

| Parameter | Value | Result |
| --- | --- | --- |
| `TYPES.BigInt` | `9007199254740993n` | `'9007199254740993'` |
| `TYPES.BigInt` | `'9007199254740993'` | `'9007199254740993'` |
| `TYPES.BigInt` | `9007199254740993` | `'9007199254740992'` |
| `TYPES.Decimal` without options | `123.45` | `123` |
| `TYPES.Decimal` with `{ precision: 10, scale: 2 }` | `123.45` | `123.45` |
| `TYPES.Decimal` with `{ precision: 38, scale: 0 }` | `1e40` | `InputError` from Tedious. The request isn't sent. |
| `TYPES.Decimal` with `{ precision: 39, scale: 0 }` | `1` | Server error 8017 |
| `TYPES.VarChar` | `'Ωμέγα'` | `'?????'` |
| `TYPES.NVarChar` | `'Ωμέγα'` | `'Ωμέγα'` |
| `TYPES.UniqueIdentifier` | `'6f9619ff-8b86-d011-b42d-00c04fc964ff'` | `'6F9619FF-8B86-D011-B42D-00C04FC964FF'` |
| `TYPES.Xml`, `TYPES.Variant`, or `TYPES.UDT` | Any | `EPARAM` from Tedious. The request isn't sent. |

## Strings and code pages

Tedious encodes `TYPES.VarChar`, `TYPES.Char`, and `TYPES.Text` parameters with the code page of the database's default collation. Characters outside that code page become `?`. In the table in [Send parameters of each type](#send-parameters-of-each-type), Greek text sent as `VarChar` to a database with the `SQL_Latin1_General_CP1_CI_AS` collation returned `?????`. Use `TYPES.NVarChar`, `TYPES.NChar`, or `TYPES.NText` for Unicode text.

The maximum declared length is 8,000 for `VarChar` and `VarBinary`, and 4,000 for `NVarChar`. A larger `length` declares **nvarchar(max)**, **varchar(max)**, or **varbinary(max)**.

## Date and time values

Tedious returns every date and time type as a JavaScript `Date`, which stores a UTC instant with millisecond precision.

### useUTC

The `useUTC` connection option controls how Tedious converts between a JavaScript `Date` and the date and time parts that SQL Server stores. It defaults to `true`. Set it in `config.options`.

| `useUTC` | Parameters | Columns |
| --- | --- | --- |
| `true` | Tedious sends the UTC parts of the `Date`. | Tedious reads the stored value as UTC. |
| `false` | Tedious sends the local parts of the `Date`, in the Node.js process's time zone. | Tedious reads the stored value as local time. |

The following snippet sends 11:30 PM local time on December 2 as **date** and **datetime2** parameters, and reads a **datetime2** column with the value `13:45:30`:

```javascript
const localEvening = new Date(2026, 11, 2, 23, 30);

const sql = `SELECT
  CONVERT(varchar(10), @date, 23) AS dateStored,
  CONVERT(varchar(19), @datetime2, 126) AS datetime2Stored,
  CAST('2026-12-02 13:45:30' AS datetime2(0)) AS datetime2Column;`;

const request = new Request(sql, (err) => {
  if (err) console.error('Query failed:', err.message);
});

request.addParameter('date', TYPES.Date, localEvening);
request.addParameter('datetime2', TYPES.DateTime2, localEvening, { scale: 0 });

request.on('row', (columns) => {
  console.log(columns.map((column) => column.value));
});

connection.execSql(request);
```

The output depends on the time zone of the Node.js process. In a process in Central Standard Time (UTC-6), a connection with `useUTC: true` returns:

```output
[ '2026-12-03', '2026-12-03T05:30:00', 2026-12-02T13:45:30.000Z ]
```

A connection with `useUTC: false` returns:

```output
[ '2026-12-02', '2026-12-02T23:30:00', 2026-12-02T19:45:30.000Z ]
```

With `useUTC: true`, the server stored December 3 at 05:30, the UTC parts of the local time. A **date** parameter drops the time, so the stored date moved to the next day. With `useUTC: false`, the server stored the local date and time. The **datetime2** column read back as `13:45:30Z` with `useUTC: true` and as `19:45:30Z`, which is 13:45:30 Central time, with `useUTC: false`. A **datetimeoffset** parameter stores the same instant with both settings.

Choose one setting for the application and store values consistently. Mixing settings across processes in different time zones shifts stored values. Parameters of type `TYPES.Time` follow the same rule. With `useUTC: false`, it stores the local time of day.

### datetimeoffset

A JavaScript `Date` has no offset. When you send `TYPES.DateTimeOffset`, Tedious sends the UTC instant with the offset of the Node.js process's time zone. For example, `2026-12-02T13:45:30+05:30` is stored as `2026-12-02T02:15:30-06:00` from a process in Central Standard Time, and as `2026-12-02T08:15:30+00:00` with `TZ=UTC`. All three describe the same instant.

When you read a **datetimeoffset** column, Tedious returns the UTC instant and discards the offset. If you need the offset, return it as a separate column with `DATEPART(TZOFFSET, column)` or convert the value to a string in the query. For more information, see [datetimeoffset](../../../t-sql/data-types/datetimeoffset-transact-sql.md).

### Precision below one millisecond

**time**, **datetime2**, and **datetimeoffset** store up to 100-nanosecond precision, and `Date` stores milliseconds. Tedious adds a non-enumerable `nanosecondsDelta` property to each returned `Date`, in seconds. For example:

```javascript
const sql = "SELECT CAST('2026-12-02 13:45:30.1234567' AS datetime2(7)) AS value;";

const request = new Request(sql, (err) => {
  if (err) console.error('Query failed:', err.message);
});

request.on('row', ([column]) => {
  console.log(column.value.toISOString(), column.value.nanosecondsDelta.toFixed(7));
});

connection.execSql(request);
```

```output
2026-12-02T13:45:30.123Z 0.0004567
```

The `nanosecondsDelta` value of `0.0004567` seconds is the remaining 456.7 microseconds. `JSON.stringify` and `toISOString` don't include it.

Parameters default to scale 7 for `TYPES.Time`, `TYPES.DateTime2`, and `TYPES.DateTimeOffset`. Pass `scale` to match the column. For more information, see [datetime2](../../../t-sql/data-types/datetime2-transact-sql.md) and [time](../../../t-sql/data-types/time-transact-sql.md).

## json and vector

Tedious has no `TYPES.Json` or `TYPES.Vector`. Send both types as `TYPES.NVarChar` strings, and the server converts them on insert. Tedious returns both as strings with the metadata type `VarChar`. For **json**, the server sends UTF-8 text, so non-ASCII characters such as Greek text and emoji read back unchanged.

A **vector** returns its values as a JSON array of floating-point numbers in exponent notation, so parse it with `JSON.parse`. With the default **float32** base type, the values are 32-bit floats, so `0.3` returns `0.30000001`. A **float16** vector stores half-precision values. For more information, see [Vector data type](../../../t-sql/data-types/vector-data-type.md).

The **json** and **vector** types need SQL Server 2025 (17.x) and later versions, Azure SQL Database, Azure SQL Managed Instance with the **SQL Server 2025** or **Always-up-to-date** [update policy](/azure/azure-sql/managed-instance/update-policy), or SQL database in Microsoft Fabric. The following Transact-SQL (T-SQL) statement creates a table with a **json** column and a **vector(3)** column. Creating the table needs `CREATE TABLE` permission in the database and `ALTER` permission on the `dbo` schema. For more information, see [CREATE TABLE](../../../t-sql/statements/create-table-transact-sql.md#permissions).

```sql
CREATE TABLE dbo.DataTypeMappingsSample (id int PRIMARY KEY, doc json, embedding vector(3));
```

Insert a row through `NVarChar` parameters:

```javascript
const sql = 'INSERT INTO dbo.DataTypeMappingsSample (id, doc, embedding) VALUES (1, @doc, @embedding);';

const request = new Request(sql, (err) => {
  if (err) console.error('Insert failed:', err.message);
});

request.addParameter('doc', TYPES.NVarChar, JSON.stringify({ name: 'Road Frame', colors: ['Black', 'Red'] }));
request.addParameter('embedding', TYPES.NVarChar, JSON.stringify([0.1, 0.2, 0.3]));

connection.execSql(request);
```

Read the row back and parse both values:

```javascript
const request = new Request('SELECT doc, embedding FROM dbo.DataTypeMappingsSample WHERE id = 1;', (err) => {
  if (err) console.error('Query failed:', err.message);
});

request.on('row', ([doc, embedding]) => {
  console.log(doc.metadata.type.name, JSON.parse(doc.value));
  console.log(embedding.metadata.type.name, embedding.value, JSON.parse(embedding.value));
});

connection.execSql(request);
```

```output
VarChar { name: 'Road Frame', colors: [ 'Black', 'Red' ] }
VarChar [1.0000000e-001,2.0000000e-001,3.0000001e-001] [ 0.1, 0.2, 0.30000001 ]
```

Drop the table when you're done:

```sql
DROP TABLE IF EXISTS dbo.DataTypeMappingsSample;
```

For more information, see [json data type](../../../t-sql/data-types/json-data-type.md) and [vector data type](../../../t-sql/data-types/vector-data-type.md).

## Types you can't send as parameters

Tedious rejects `TYPES.Xml`, `TYPES.Variant`, and `TYPES.UDT` parameters. The request fails with `EPARAM` and the message `Validation failed for parameter 'p'. not implemented`, and Tedious doesn't send it.

Send the value as a supported type and let the server convert it:

| SQL type | Send as | Example Transact-SQL |
| --- | --- | --- |
| **xml** | `TYPES.NVarChar` | `DECLARE @x xml = @p;` |
| **hierarchyid** | `TYPES.NVarChar` with the string form, such as `/1/2/` | `DECLARE @h hierarchyid = @p;` |
| **sql_variant** | The `TYPES` constant for the base type, such as `TYPES.Int` | `DECLARE @v sql_variant = @p;` |

**sql_variant** keeps `int` as its base type. For more information, see [sql_variant](../../../t-sql/data-types/sql-variant-transact-sql.md) and [hierarchyid](../../../t-sql/data-types/hierarchyid-data-type-method-reference.md).

## Related content

- [Queries and statements](queries-statements.md)
- [Stored procedures](stored-procedures.md)
- [Table-valued parameters](table-valued-parameters.md)
- [Bulk operations](bulk-operations.md)
- [Connection options](connection-options.md)
