---
title: "sys.sp_help_change_event_stream_tables (Transact-SQL)"
description: "Returns tables configured for change event streaming."
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: mathoma, randolphwest
ms.date: 09/01/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: reference
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys_sp_help_change_event_stream_tables_TSQL"
  - "sys_sp_help_change_event_stream_tables"
helpviewer_keywords:
  - "sys_sp_help_change_event_stream_tables"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_help_change_event_stream_tables (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns table configuration and state information for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_help_change_event_stream_tables
    [ [ @stream_group_id = ] 'stream_group_id' ]
    [ , [ @table_id = ] 'table_id' ]
    [ , [ @source_schema = ] N'source_schema' ]
    [ , [ @source_name = ] N'source_name' ]
[ ; ]
```

## Arguments

Use these arguments to filter the table configuration information returned.

#### [ @stream_group_id = ] '*stream_group_id*'

The unique identifier of the stream group. *@stream_group_id* is **uniqueidentifier**, with a default of `NULL`.

#### [ @table_id = ] '*table_id*'

The source table identifier. *@table_id* is **uniqueidentifier**, with a default of `NULL`.

If you specify *@table_id*, you must also specify *@stream_group_id*.

#### [ @source_schema = ] N'*source_schema*'

The source table schema name. *@source_schema* is **sysname**, with a default of `dbo`.

#### [ @source_name = ] N'*source_name*'

The source table name. *@source_name* is **sysname**, with a default of `NULL`.

## Result set

| Column name | Data type | Description |
| --- | --- | --- |
| `stream_group_id` | **uniqueidentifier** | The unique identifier of the stream group. |
| `stream_group_name` | **nvarchar(140)** | The name of the stream group. |
| `schema_name` | **sysname** | The schema name of the original table. |
| `table_name` | **sysname** | The name of the original table. |
| `table_id` | **uniqueidentifier** | The source table identifier. |
| `destination_location` | **nvarchar(512)** | The streaming destination, represented by its fully qualified domain name (FQDN), port, and instance name, without a URI scheme. |
| `state` | **tinyint** | The current state of the table. Valid CES state values:<br /><br />`1` - Enabled.<br />`4` - Active.<br />`5` - Disabled.<br />`6` - Pending disablement. |
| `table_object_id` | **int** | The object ID of the streamed table. |
| `version` | **binary(10)** | This column doesn't apply to CES and returns `0x00000000000000000000`. |
| `enable_lsn` | **binary(10)** | LSN at which streaming was enabled for the table. |
| `disable_lsn` | **binary(10)** | LSN at which streaming was disabled for the table. |
| `include_old_values` | **bit** | Indicates whether old values are included. |
| `include_all_columns` | **bit** | Indicates whether all columns are included. |
| `include_old_lob_values` | **bit** | Indicates whether old LOB values are included. |

## Remarks

You can call this procedure in the following ways:

- Specify *@stream_group_id* and *@table_id* to return one table. Specifying only *@table_id* returns an error.
- Specify *@source_schema* and *@source_name* to return a table by name. If you omit *@source_schema*, it defaults to `dbo`.
- Specify only *@stream_group_id* to return all tables in the stream group.
- Omit all arguments to return all tables in all stream groups.

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Examples

Use these examples to return table configuration and state information.

### A. Return all configured tables for all configured stream groups

Return information about all configured stream groups and their tables in the current database:

```sql
EXECUTE sys.sp_help_change_event_stream_tables;
```

### B. Return tables in one stream group

Return information about all tables in the specified stream group. Replace the sample GUID with your stream group ID:

```sql
EXECUTE sys.sp_help_change_event_stream_tables
    @stream_group_id = '9c76afbb-7cf6-4d84-9e2d-d4a74b17be60';
```

### C. Return a table by source name

Return information for `dbo.MyTable`. The *@source_schema* argument is optional and defaults to `dbo`:

```sql
EXECUTE sys.sp_help_change_event_stream_tables
    @source_schema = N'dbo',
    @source_name = N'MyTable';
```

### D. Return a table by stream group and table IDs

Return information for one table. Replace the sample GUIDs with the stream group ID and table ID from the output of example A:

```sql
EXECUTE sys.sp_help_change_event_stream_tables
    @stream_group_id = '9c76afbb-7cf6-4d84-9e2d-d4a74b17be60',
    @table_id = 'b467cc7e-56e3-4740-89cb-81b9daba39e3';
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](sys-sp-help-change-event-stream-transact-sql.md)
- [sys.sp_help_change_event_stream_groups (Transact-SQL)](sys-sp-help-change-event-stream-groups-transact-sql.md)
- [sys.sp_help_change_event_stream_settings (Transact-SQL)](sys-sp-help-change-event-stream-settings-transact-sql.md)
