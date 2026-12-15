---
title: "Stored Procedures with Tedious"
titleSuffix: Microsoft SQL
description: "Call stored procedures from Node.js with Tedious by using callProcedure, input and output parameters, return status, multiple result sets, and procedure errors."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/02/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Stored procedures with Tedious

Tedious calls a stored procedure with `connection.callProcedure(request)`, where the request's text is the procedure name. Tedious sends a remote procedure call (RPC) with the name and the typed parameters, so the server doesn't parse a Transact-SQL (T-SQL) `EXECUTE` statement. You can also run `EXECUTE` through `execSql` when you need to combine the call with other T-SQL.

This article shows both forms, how to read output parameters, the return status, and multiple result sets, and what a procedure error looks like in JavaScript.

The examples create sample procedures in the `SalesLT` schema of the AdventureWorksLT sample database. Each snippet assumes an open Tedious `Connection` named `connection`, connected as in [Quickstart: Connect to Microsoft SQL from Node.js with Tedious](quickstart.md). The snippets also use `Request` and `TYPES` from `require('tedious')`. For pooled connections, see [Production baseline for Azure SQL](node-js-driver-for-sql-server.md#production-baseline-for-azure-sql).

## Permissions

To create the sample procedures and call them, you need:

- `CREATE PROCEDURE` in the database and `ALTER` on the `SalesLT` schema to create and drop the procedures. For more information, see [CREATE PROCEDURE](../../../t-sql/statements/create-procedure-transact-sql.md#permissions).
- `EXECUTE` on the procedure, or on its schema, to call it. For more information, see [EXECUTE](../../../t-sql/language-elements/execute-transact-sql.md#permissions).
- `SELECT` on `SalesLT.Product` for the procedure body, unless the procedure and the table have the same owner. With the same owner, ownership chaining means callers need only `EXECUTE`.

In production, create procedures in a deployment step and grant applications only `EXECUTE`.

## Choose callProcedure or execSql

| Approach | What you write | Return status | Use it for |
| --- | --- | --- | --- |
| `callProcedure` | The procedure name | `doneProc` event, `returnStatus` argument | Calling one procedure |
| `execSql` | `EXECUTE @status = proc @p = @p OUTPUT;` | An output parameter that you declare | Calling a procedure as part of other T-SQL |

Both approaches use `addParameter` and `addOutputParameter` in the same way. With `callProcedure`, parameter names must match the procedure's parameter names. With `execSql`, the names belong to the `sp_executesql` call, and your `EXECUTE` text maps them to the procedure's parameters.

## Call a procedure with callProcedure

The following procedure returns two result sets, sets an output parameter, and returns `1` when no products match the color. Run it in the AdventureWorksLT database:

```sql
CREATE OR ALTER PROCEDURE SalesLT.usp_TediousSampleProductsByColor
    @color nvarchar(15),
    @productCount int OUTPUT
AS
BEGIN
    SET NOCOUNT ON;

    SELECT TOP (3) ProductID, Name
    FROM SalesLT.Product
    WHERE Color = @color
    ORDER BY ProductID;

    SELECT MIN(ListPrice) AS minPrice, MAX(ListPrice) AS maxPrice
    FROM SalesLT.Product
    WHERE Color = @color;

    SELECT @productCount = COUNT(*)
    FROM SalesLT.Product
    WHERE Color = @color;

    RETURN CASE WHEN @productCount = 0 THEN 1 ELSE 0 END;
END;
```

Request events report each part of the response:

- `columnMetadata` fires once for each result set, before its rows. Use it to start a new result set.
- `row` fires for each row in the current result set.
- `returnValue` fires once for each output parameter, with the parameter name without the `@` prefix.
- `doneProc` fires when the procedure finishes. Its third argument, `returnStatus`, is the value of the procedure's `RETURN` statement.

Pass the procedure name as the request text, and add parameters whose names match the procedure's parameters:

```javascript
const request = new Request('SalesLT.usp_TediousSampleProductsByColor', (err) => {
  if (err) console.error(err.message);
});
request.addParameter('color', TYPES.NVarChar, 'Black', { length: 15 });
request.addOutputParameter('productCount', TYPES.Int);

request.on('columnMetadata', () => console.log('result set'));
request.on('row', (columns) => console.log(columns.map((column) => column.value)));
request.on('returnValue', (name, value) => console.log(`${name}: ${value}`));
request.on('doneProc', (rowCount, more, returnStatus) => console.log(`return status: ${returnStatus}`));

connection.callProcedure(request);
```

```output
result set
[ 680, 'HL Road Frame - Black, 58' ]
[ 708, 'Sport-100 Helmet, Black' ]
[ 722, 'LL Road Frame - Black, 58' ]
result set
[ 24.49, 3374.99 ]
productCount: 89
return status: 0
```

The `RETURN` value doesn't arrive through `returnValue`. `returnValue` fires only for `productCount`, and `doneProc` carries the return status. When you pass `'Purple'`, which matches no products, the return status is `1` and `productCount` is `0`. The first result set is empty but still sends its column metadata, so `columnMetadata` fires for it.

`SET NOCOUNT ON` in the procedure stops the row-count messages that the server sends after each statement. With it on, `rowCount` in `doneProc` is `undefined`. Leave it on unless the caller needs counts. For more information, see [SET NOCOUNT](../../../t-sql/statements/set-nocount-transact-sql.md) and [RETURN](../../../t-sql/language-elements/return-transact-sql.md).

## Execute a procedure as T-SQL

When you call a procedure from `execSql`, write the `EXECUTE` statement yourself. Capture the return status into an output parameter with `EXECUTE @status = ...`. Under `execSql`, `doneProc` reports the status of the `sp_executesql` call that wraps your text, not your procedure. For a procedure that runs `RETURN 7`, `doneProc` reports status `0`.

The following snippet calls the procedure from the previous section:

```javascript
const request = new Request(
  'EXECUTE @status = SalesLT.usp_TediousSampleProductsByColor @color = @color, @productCount = @productCount OUTPUT;',
  (err) => { if (err) console.error(err.message); }
);
request.addParameter('color', TYPES.NVarChar, 'Red', { length: 15 });
request.addOutputParameter('productCount', TYPES.Int);
request.addOutputParameter('status', TYPES.Int);
request.on('returnValue', (name, value) => console.log(`${name}: ${value}`));

connection.execSql(request);
```

```output
productCount: 38
status: 0
```

The procedure's result sets still arrive as `row` events. This snippet doesn't listen for them.

## Handle errors raised in a procedure

When a procedure raises an error with severity 11 or higher, the request's completion callback receives an error of type `RequestError` with code `EREQUEST`. The error carries the server's details:

| Property | Content |
| --- | --- |
| `number` | Error number. For `THROW`, the number you pass. |
| `state` | Error state. |
| `class` | Severity. |
| `procName` | Name of the procedure that raised the error. |
| `lineNumber` | Line number in the batch that created the procedure. |
| `message` | Error message text. |

The following procedure throws an error when the discount is greater than 40 percent:

```sql
CREATE OR ALTER PROCEDURE SalesLT.usp_TediousSampleCheckDiscount
    @discount decimal(4, 2)
AS
BEGIN
    SET NOCOUNT ON;

    IF @discount > 0.40
        THROW 50001, N'Discount exceeds the 40 percent limit.', 1;

    SELECT @discount AS discount;
END;
```

Check for `RequestError` in the completion callback. Import it with `const { RequestError } = require('tedious');`.

```javascript
const request = new Request('SalesLT.usp_TediousSampleCheckDiscount', (err) => {
  if (err instanceof RequestError) {
    const { code, number, state, procName, lineNumber, message } = err;
    console.log({ code, number, state, class: err.class, procName, lineNumber, message });
  }
});
request.addParameter('discount', TYPES.Decimal, 0.5, { precision: 4, scale: 2 });

connection.callProcedure(request);
```

```output
{
  code: 'EREQUEST',
  number: 50001,
  state: 1,
  class: 16,
  procName: 'SalesLT.usp_TediousSampleCheckDiscount',
  lineNumber: 8,
  message: 'Discount exceeds the 40 percent limit.'
}
```

`lineNumber` counts from the start of the batch that created the procedure, so the `THROW` statement is on line 8. The connection stays usable after the error, and the next request on it succeeds.

When a request reports more than one error, Tedious passes `AggregateError` instead. It has no `code` or `number`, and the individual `RequestError` objects are in its `errors` array. Check `err instanceof RequestError` rather than `err.name`, because a single `RequestError` has the name `'Error'`. For classification and retry decisions, see [Error handling and retry patterns](error-handling.md). For more information about raising errors, see [THROW](../../../t-sql/language-elements/throw-transact-sql.md).

## Failure modes

| Code | Number | Cause |
| --- | --- | --- |
| `EREQUEST` | `2812` | The procedure doesn't exist, or the caller can't see it. Check the schema-qualified name. |
| `EREQUEST` | `229` | The caller lacks `EXECUTE` permission. |
| `EREQUEST` | Your number | The procedure ran `THROW` or `RAISERROR` with severity 11 or higher. |
| `EPARAM` | None | Tedious can't convert a parameter value to its `TYPES` constant, for example `'abc'` for `TYPES.Int`. Tedious doesn't send the request. |
| `EINVALIDSTATE` | None | You called a procedure while another request was running on the same connection. |

## Limitations

- One `Connection` runs one request at a time, including procedure calls.
- `callProcedure` doesn't accept T-SQL text. To combine a call with other statements, use `execSql`.
- Tedious doesn't support `TYPES.Xml`, `TYPES.UDT`, or `TYPES.Variant` as parameter types. For more information, see [Data type mappings](data-type-mappings.md).
- To pass a set of rows to a procedure, use a table-valued parameter. For more information, see [Table-valued parameters](table-valued-parameters.md).

## Clean up resources

Drop the sample procedures when you finish:

```sql
DROP PROCEDURE IF EXISTS SalesLT.usp_TediousSampleProductsByColor;
DROP PROCEDURE IF EXISTS SalesLT.usp_TediousSampleCheckDiscount;
```

## Related content

- [Queries and statements](queries-statements.md)
- [Table-valued parameters](table-valued-parameters.md)
- [Transactions](transactions.md)
- [Data type mappings](data-type-mappings.md)
- [Error handling and retry patterns](error-handling.md)
- [CREATE PROCEDURE](../../../t-sql/statements/create-procedure-transact-sql.md)
