---
title: "sys.sp_help_change_event_stream (Transact-SQL)"
description: "Returns the current change event streaming configuration."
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
  - "sys_sp_help_change_event_stream_TSQL"
  - "sys_sp_help_change_event_stream"
helpviewer_keywords:
  - "sys_sp_help_change_event_stream"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_help_change_event_stream (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns the current stream group and table configuration for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_help_change_event_stream
[ ; ]
```

## Arguments

None.

## Result set

| Column name | Data type | Description |
| --- | --- | --- |
| `stream_group_id` | **uniqueidentifier** | The unique identifier of the stream group. |
| `stream_group_name` | **nvarchar(140)** | The name of the stream group. |
| `destination_location` | **nvarchar(512)** | The streaming destination, represented by its fully qualified domain name (FQDN), port, and instance name, without a URI scheme. |
| `destination_credential` | **sysname** | The database-scoped credential name used to access the destination. |
| `destination_type` | **tinyint** or **smallint** | `1` = Change event streaming.<br /><br />The returned data type depends on the metadata storage path: **tinyint** for user metadata or **smallint** for internal metadata. |
| `enabled` | **bit** | Indicates whether the stream group is enabled.<br /><br />`1` = Yes.<br />`0` = No. |
| `max_message_size_bytes` | **int** | Maximum message size, in bytes. |
| `partition_scheme` | **tinyint** or **smallint** | Partitioning scheme configured for the stream group. The returned data type depends on the metadata storage path.<br /><br />`0` = None.<br />`1` = Stream group.<br />`2` = Table.<br />`3` = Column. |
| `partition_column_name` | **sysname** | Column used for partitioning when column partitioning is configured. |
| `encoding` | **tinyint** | Message encoding configured for the stream group.<br /><br />`1` = JSON.<br />`2` = Binary. |
| `streaming_dest_type` | **sysname** | Streaming destination type name. |
| `schema_name` | **sysname** | The database schema name of the streamed table. |
| `table_name` | **sysname** | The name of the streamed table. |
| `table_id` | **uniqueidentifier** | The unique identifier for the streamed table. Generated during the setup workflow. |
| `table_object_id` | **int** | The object ID of the streamed table. |
| `state` | **tinyint** | The state of the streamed table. Valid CES state values:<br /><br />`1` - Enabled.<br />`4` - Active.<br />`5` - Disabled.<br />`6` - Pending disablement. |
| `version` | **binary(10)** | This column doesn't apply to CES and returns `0x00000000000000000000`. |
| `enable_lsn` | **binary(10)** | Log sequence number (LSN) at which streaming was enabled for the table. |
| `disable_lsn` | **binary(10)** | LSN at which streaming was disabled for the table. |
| `include_old_values` | **bit** | Indicates whether old values are included. |
| `include_all_columns` | **bit** | Indicates whether all columns are included. |
| `include_old_lob_values` | **bit** | Indicates whether old LOB values are included. |

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Example

```sql
EXECUTE sys.sp_help_change_event_stream;
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_help_change_event_stream_groups (Transact-SQL)](sys-sp-help-change-event-stream-groups-transact-sql.md)
- [sys.sp_help_change_event_stream_tables (Transact-SQL)](sys-sp-help-change-event-stream-tables-transact-sql.md)
- [sys.sp_help_change_event_stream_settings (Transact-SQL)](sys-sp-help-change-event-stream-settings-transact-sql.md)
