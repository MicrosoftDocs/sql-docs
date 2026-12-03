---
title: User-Defined Functions
description: User-defined functions are routines that accept parameters, perform an action, and return the result as a single scalar value or a result set.
author: WilliamDAssafMSFT
ms.author: wiassaf
ms.date: 12/01/2026
ai-usage: ai-assisted
ms.service: sql
ms.topic: concept-article
ms.custom:
  - ignite-2025
helpviewer_keywords:
  - "user-defined functions [SQL Server], components"
  - "user-defined functions [SQL Server], about user-defined functions"
  - "UDF"
  - "TVF"
monikerRange: "=azuresqldb-current || >=sql-server-2017 || >=sql-server-linux-2017 || =azuresqldb-mi-current || =fabric || =fabric-sqldb"
---
# User-defined functions

::: moniker range="=fabric"

[!INCLUDE [applies-to-version/fabricse-fabricdw](../../includes/applies-to-version/fabric-se-dw.md)]

Like functions in programming languages, user-defined functions are routines that accept parameters, perform an action, such as a complex calculation, and return the result of that action as a value. The return value can either be a single scalar value or a result set.

Microsoft Fabric Data Warehouse and SQL analytics endpoints support native T-SQL scalar functions and inline table-valued functions.

<a id="Benefits"></a>

## Benefits of user-defined functions

- **Reusable business logic.** Define a calculation once and reuse it across queries. Update its implementation without changing calling queries when its interface and expected behavior remain compatible.
- **Focused testing.** Test function logic with representative inputs and expected results separately from the queries that use it.
- **Inlined execution.** Inlineable scalar functions and inline table-valued functions are incorporated into the calling query during compilation.

<a id="FunctionTypes"></a>

## Types of functions

Native T-SQL functions return either a scalar value or a table.

### Scalar functions

Scalar functions return a single value of the type specified in the `RETURNS` clause. Their bodies can contain multiple statements, local variables, conditional logic, loops, and supported data-access statements. Use them for reusable calculations and business rules in query expressions.

Microsoft Fabric Data Warehouse uses Expression Block inlining and Scalar UDF inlining to execute eligible scalar functions as part of distributed queries. For examples, see [Create a scalar UDF](../../t-sql/statements/create-function-sql-data-warehouse.md?view=fabric&preserve-view=true#c-create-a-scalar-udf-function).

### Table-valued functions

Inline table-valued functions return the result of a single `SELECT` statement. Use them for reusable, parameterized queries whose results participate in other queries. For examples, see [Create an inline table-valued function](../../t-sql/statements/create-function-sql-data-warehouse.md?view=fabric&preserve-view=true#a-create-an-inline-table-valued-function).

<a id="ValidStatements"></a>

## Guidelines

Native T-SQL functions calculate and return results; they don't modify persisted table data. For supported statements, built-in functions, and execution requirements, see [CREATE FUNCTION](../../t-sql/statements/create-function-sql-data-warehouse.md?view=fabric&preserve-view=true).

<a id="SchemaBound"></a>

## Schema-bound functions

Specifying `WITH SCHEMABINDING` binds the function to the database objects it references and prevents changes to those objects that would affect the function definition. You can use `ALTER FUNCTION` to remove the schema binding. For schema-binding requirements, see [SCHEMABINDING](../../t-sql/statements/create-function-sql-data-warehouse.md?view=fabric&preserve-view=true#function_option).

<a id="Parameters"></a>

## Specify parameters

Native T-SQL functions accept input parameters, not output parameters. For parameter types, defaults, and limits, see [Function arguments](../../t-sql/statements/create-function-sql-data-warehouse.md?view=fabric&preserve-view=true#arguments).

## Related content

- [Scalar functions](/fabric/data-warehouse/develop-scalar-functions)
- [Inline table-valued functions](/fabric/data-warehouse/develop-table-valued-function)
- [Create scalar user-defined functions](/fabric/data-warehouse/how-to-inline-udf)

::: moniker-end

::: moniker range="=azuresqldb-current || >=sql-server-2017 || >=sql-server-linux-2017 || =azuresqldb-mi-current || =fabric-sqldb"

[!INCLUDE [sql-asdb-asdbmi-fabricse-fabricdw-fabricsqldb](../../includes/applies-to-version/sql-asdb-asdbmi-fabricse-fabricdw-fabricsqldb.md)]

Like functions in programming languages, [!INCLUDE [ssNoVersion](../../includes/ssnoversion-md.md)] user-defined functions are routines that accept parameters, perform an action, such as a complex calculation, and return the result of that action as a value. The return value can either be a single scalar value or a result set.

<a id="Benefits"></a>

## <a id="benefits-of-user-defined-functions"></a> Benefits of user-defined functions

Why use user-defined functions (UDFs)?

- **Modular programming.** You can create the function once, store it in the database, and call it any number of times in your program. User-defined functions can be modified independently of the program source code.

- **Faster execution.** Similar to stored procedures, [!INCLUDE [tsql](../../includes/tsql-md.md)] user-defined functions reduce the compilation cost of [!INCLUDE [tsql](../../includes/tsql-md.md)] code by caching the plans and reusing them for repeated executions. This means the user-defined function doesn't need to be reparsed and reoptimized with each use, resulting in faster execution times.

  Common language runtime (CLR) functions offer significant performance advantage over [!INCLUDE [tsql](../../includes/tsql-md.md)] functions for computational tasks, string manipulation, and business logic. [!INCLUDE [tsql](../../includes/tsql-md.md)] functions are better suited for data-access intensive logic.

- **Reduce network traffic.** An operation that filters data based on some complex constraint that can't be expressed in a single scalar expression can be expressed as a function. The function can then be invoked in the WHERE clause to reduce the number of rows sent to the client.

> [!IMPORTANT]  
> [!INCLUDE [tsql](../../includes/tsql-md.md)] UDFs in queries can only be executed on a single thread (serial execution plan). Therefore using UDFs inhibits parallel query processing. For more information about parallel query processing, see the [Query Processing Architecture Guide](../query-processing-architecture-guide.md#parallel-query-processing).
>
> In Microsoft Fabric Data Warehouse, inlined scalar UDFs don't impose this serial-execution restriction. The engine uses Expression Block inlining or Scalar UDF inlining for eligible functions. See [Scalar functions in Microsoft Fabric Data Warehouse](/fabric/data-warehouse/develop-scalar-functions).

<a id="FunctionTypes"></a>

## <a id="types-of-functions"></a> Types of functions

This section describes the differences between [scalar functions](#scalar-functions), [table-valued functions](#table-valued-functions), and [system functions](#system-functions).

### <a id="scalar-functions"></a> Scalar functions

User-defined scalar functions return a single data value of the type defined in the RETURNS clause. For an inline scalar function, the returned scalar value is the result of a single statement. For a multistatement scalar function, the function body can contain a series of [!INCLUDE [tsql](../../includes/tsql-md.md)] statements that return the single value. The return type can be any data type except **text**, **ntext**, **image**, **cursor**, and **timestamp**. For examples, see [Create user-defined functions (database engine)](create-user-defined-functions-database-engine.md#Scalar).

### <a id="table-valued-functions"></a> Table-valued functions

User-defined table-valued functions (TVFs) return a **table** data type. For an inline table-valued function, there's no function body; the table is the result set of a single SELECT statement. For examples, see [Create user-defined functions (database engine)](create-user-defined-functions-database-engine.md#TVF).

### System functions

[!INCLUDE [ssNoVersion](../../includes/ssnoversion-md.md)] provides many system functions that you can use to perform various operations. They can't be modified. For more information, see [What are the SQL database functions?](../../t-sql/functions/functions.md), [System Functions by category for Transact-SQL](../system-functions/system-functions-category-transact-sql.md), and [System dynamic management views](../system-dynamic-management-objects/system-dynamic-management-objects.md).

## <a id="guidelines"></a> Guidelines

[!INCLUDE [tsql](../../includes/tsql-md.md)] errors that cause a statement to be canceled and continue with the next statement in the module (such as triggers or stored procedures) are treated differently inside a function. In functions, such errors cause the execution of the function to stop. This in turn causes the statement that invoked the function to be canceled.

The statements in a `BEGIN...END` block can't have any side effects. Function side effects are any permanent changes to the state of a resource that has a scope outside the function such as a modification to a database table. The only changes that statements in the function can make, are changes to objects local to the function, such as local cursors or variables. Modifications to database tables, operations on cursors that aren't local to the function, such as sending e-mail, attempting a catalog modification, and generating a result set that is returned to the user, are examples of actions that can't be performed in a function.

If a `CREATE FUNCTION` statement produces side effects against resources that don't exist when the `CREATE FUNCTION` statement is issued, [!INCLUDE [ssNoVersion](../../includes/ssnoversion-md.md)] executes the statement. However, [!INCLUDE [ssNoVersion](../../includes/ssnoversion-md.md)] doesn't execute the function when it's invoked.

The number of times that a function specified in a query is executed can vary between execution plans built by the optimizer. An example is a function invoked by a subquery in a `WHERE` clause. The number of times the subquery and its function is executed can vary with different access paths chosen by the optimizer.

Deterministic functions must be [schema-bound](#SchemaBound). Use the `SCHEMABINDING` clause when creating a deterministic function.

For more information and performance considerations on user-defined functions, see [Create user-defined functions (Database Engine)](create-user-defined-functions-database-engine.md).

<a id="ValidStatements"></a>

## Valid statements in a function

The types of statements that are valid in a function include:

- `DECLARE` statements can be used to define data variables and cursors that are local to the function.

- Assignments of values to objects local to the function, such as using `SET` to assign values to scalar and table local variables.

- Cursor operations that reference local cursors that are declared, opened, closed, and deallocated in the function. `FETCH` statements that return data to the client aren't allowed. Only `FETCH` statements that assign values to local variables using the `INTO` clause are allowed.

- Control-of-flow statements except `TRY...CATCH` statements.

- `SELECT` statements containing select lists with expressions that assign values to variables that are local to the function.

- `UPDATE`, `INSERT`, and `DELETE` statements modifying table variables that are local to the function.

- `EXECUTE` statements calling an extended stored procedure.

### Built-in system functions

The following nondeterministic built-in functions can be used in Transact-SQL user-defined functions.

- `CURRENT_TIMESTAMP`
- `GET_TRANSMISSION_STATUS`
- `GETDATE`
- `GETUTCDATE`
- `@@CONNECTIONS`
- `@@CPU_BUSY`
- `@@DBTS`
- `@@IDLE`
- `@@IO_BUSY`
- `@@MAX_CONNECTIONS`
- `@@PACK_RECEIVED`
- `@@PACK_SENT`
- `@@PACKET_ERRORS`
- `@@TIMETICKS`
- `@@TOTAL_ERRORS`
- `@@TOTAL_READ`
- `@@TOTAL_WRITE`

[!INCLUDE [side-effecting-functions](../includes/side-effecting-functions.md)]

<a id="SchemaBound"></a>

## <a id="schema-bound-functions"></a> Schema-bound functions

`CREATE FUNCTION` supports a `SCHEMABINDING` clause that binds the function to the schema of any objects it references, such as tables, views, and other user-defined functions. An attempt to alter or drop any object referenced by a schema-bound function fails.

These conditions must be met before you can specify `SCHEMABINDING` in [CREATE FUNCTION](../../t-sql/statements/create-function-transact-sql.md):

- All views and user-defined functions referenced by the function must be schema-bound.

- All objects referenced by the function must be in the same database as the function. The objects must be referenced using either one-part or two-part names.

- You must have `REFERENCES` permission on all objects (tables, views, and user-defined functions) referenced in the function.

You can use `ALTER FUNCTION` to remove the schema binding. The `ALTER FUNCTION` statement should redefine the function without specifying `WITH SCHEMABINDING`.

<a id="Parameters"></a>

## <a id="specify-parameters"></a> Specify parameters

A user-defined function takes zero or more input parameters and returns either a scalar value or a table. A function can have a maximum of 1,024 input parameters. When a parameter of the function has a default value, the keyword `DEFAULT` must be specified when calling the function to get the default value. This behavior is different from parameters with default values in user-defined stored procedures in which omitting the parameter also implies the default value. User-defined functions don't support output parameters.

## <a id="related-content"></a> Related content

- [Create user-defined functions (Database Engine)](create-user-defined-functions-database-engine.md)
- [Create CLR functions](create-clr-functions.md)
- [Create user-defined aggregates](create-user-defined-aggregates.md)
- [Modify user-defined functions](modify-user-defined-functions.md)
- [Delete user-defined functions](delete-user-defined-functions.md)
- [Execute user-defined functions](execute-user-defined-functions.md)
- [Rename user-defined functions](rename-user-defined-functions.md)
- [View user-defined functions](view-user-defined-functions.md)

::: moniker-end
