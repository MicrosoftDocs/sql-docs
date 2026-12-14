---
title: "sys.sp_add_object_to_event_stream_group (Transact-SQL)"
description: sys.sp_add_object_to_event_stream_group adds an object to a stream group for the change event streaming feature.
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: vanto
ms.date: 06/19/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: "reference"
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys_sp_add_object_to_event_stream_group_TSQL"
  - "sys_sp_add_object_to_event_stream_group"
helpviewer_keywords:
  - "sys_sp_add_object_to_event_stream_group"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---
# sys.sp_add_object_to_event_stream_group (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Adds an object (that is, a table) to a stream group for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

> [!IMPORTANT]
> For **change event streaming (CES)**, use [sys.sp_add_object_to_change_event_stream_group](sys-sp-add-object-to-change-event-stream-group-transact-sql.md). `sys.sp_add_object_to_event_stream_group` is deprecated and will be removed in a future release. Calls to the deprecated procedure temporarily continue to work and return a deprecation warning.

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_add_object_to_event_stream_group
    [ @stream_group_name = ] N'stream_group_name'
    , [ @object_name = ] N'schema_name.object_name'
    [ , [ @include_all_columns = ] include_all_columns ]
    [ , [ @include_old_values = ] include_old_values ]
    [ , [ @include_old_lob_values = ] include_old_lob_values ]
[ ; ]
```

## Arguments

Specify the stream group, source table, and event payload options.

#### [ @stream_group_name = ] N'*stream_group_name*'

Specifies the name of the stream group you want to add the table to. *@stream_group_name* is **sysname**, with no default, and can't be `NULL`.

#### [ @object_name = ] N'*schema_name.object_name*'

Specifies the name of the table you want to stream as part of the specified stream group. *@object_name* is **nvarchar(512)**, with no default, and can't be `NULL`.

> [!NOTE]
> Only tables are currently supported. Configuring CES on a view returns an error.

Use a two-part table name that includes both the schema name and table name. For example, `dbo.Addresses`.

#### [ @include_all_columns = ] *include_all_columns*

Defines whether the event payload includes all columns from the source table or only the columns changed by the DML operation, together with any primary key columns.

*@include_all_columns* is **bit**, and must be one of the following values:

| Value | Description |
| --- | --- |
| `1` (default) | Includes all columns in the event payload, regardless of which columns the DML operation changed. |
| `0` | Includes only the columns changed by the DML operation, plus any primary key columns, in the event payload. |

#### [ @include_old_values = ] *include_old_values*

Determines whether the outbound message contains a snapshot of the row before the DML operation changed it. Use `0` to reduce the outbound message size when consumers only need the row state after the change.

*@include_old_values* is **bit**, and must be one of the following values:

| Value | Description |
| --- | --- |
| `1` (default) | Includes the values that the row contained before the DML operation changed it. |
| `0` | Skips the values that the row contained before the DML operation changed it. The `old` section of the event is empty. Use this value to reduce the message size when consumers don't need the values from before the change. |

#### [ @include_old_lob_values = ] *include_old_lob_values*

Determines whether the outbound message contains the large object (LOB) values from the row snapshot before the DML operation changed it.

*@include_old_lob_values* is **bit**, and must be one of the following values:

| Value | Description |
| --- | --- |
| `1` (default) | Includes the LOB values that the row contained before the DML operation changed it. |
| `0` | Skips the LOB values that the row contained before the DML operation changed it. |

Setting *@include_old_lob_values* to `1` requires *@include_old_values* to be `1`. When you set *@include_old_values* to `0`, also set *@include_old_lob_values* to `0` because its default is `1`.

When *@include_old_values* is `1` and *@include_old_lob_values* is `0`, the `old` section contains an empty value for an updated LOB column. For an unchanged LOB column, the `old` section contains an empty value if *@include_all_columns* is `1`, or skips the column if *@include_all_columns* is `0`.

> [!NOTE]
> For supported column types and limits, see [Column-level limitations](../track-changes/change-event-streaming/configure.md#column-level-limitations). On SQL Server and Azure SQL Managed Instance, configure the [max text repl size](../../database-engine/configure-windows/configure-the-max-text-repl-size-server-configuration-option.md) server configuration option to stream LOB values larger than 65,536 bytes. This option isn't available in Azure SQL Database or SQL database in Microsoft Fabric. Regardless of this setting, CES truncates each streamed LOB column value larger than 1 MB to 1 MB before it forms the outbound event. This per-column limit is separate from whole-event message splitting, which is controlled by `@max_message_size_kb`.

## Return code values

`0` (success) or `1` (failure).

## Examples

The stream group must exist before you add a table to it.

### A. Minimize the outbound message size

This example adds the `dbo.Addresses` table to `MyStreamGroup`. It includes changed columns and any primary key columns, and leaves the `old` section empty.

```sql
EXECUTE sys.sp_add_object_to_event_stream_group
    @stream_group_name = N'MyStreamGroup',
    @object_name = N'dbo.Addresses',
    @include_all_columns = 0,
    @include_old_values = 0,
    @include_old_lob_values = 0;
```

### B. Include the most information about each change

This example adds the `dbo.Addresses` table to `MyStreamGroup`. It includes all columns and the row values, including LOB values, from before the change. The column-level limits described earlier still apply.

```sql
EXECUTE sys.sp_add_object_to_event_stream_group
    @stream_group_name = N'MyStreamGroup',
    @object_name = N'dbo.Addresses',
    @include_all_columns = 1,
    @include_old_values = 1,
    @include_old_lob_values = 1;
```

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [What is change event streaming (preview)?](../track-changes/change-event-streaming/overview.md)
- [Configure change event streaming (preview)](../track-changes/change-event-streaming/configure.md)
- [sys.sp_add_object_to_change_event_stream_group (Transact-SQL)](sys-sp-add-object-to-change-event-stream-group-transact-sql.md)
