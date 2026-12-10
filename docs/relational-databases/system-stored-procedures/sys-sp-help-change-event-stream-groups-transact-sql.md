---
title: "sys.sp_help_change_event_stream_groups (Transact-SQL)"
description: "Returns configured change event streaming groups."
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
  - "sys_sp_help_change_event_stream_groups_TSQL"
  - "sys_sp_help_change_event_stream_groups"
helpviewer_keywords:
  - "sys_sp_help_change_event_stream_groups"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_help_change_event_stream_groups (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns the stream groups configured for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_help_change_event_stream_groups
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
| `enabled` | **bit** | Indicates whether the stream group is enabled.<br /><br />`1` = Yes.<br />`0` = No. |
| `destination_type` | **tinyint** or **smallint** | Numeric destination category. The returned data type depends on the metadata storage path: **tinyint** for user metadata or **smallint** for internal metadata.<br /><br />`1` = Change event streaming. |
| `max_message_size_bytes` | **int** | Maximum message size, in bytes. |
| `partition_scheme` | **tinyint** or **smallint** | Partitioning scheme configured for the stream group. The returned data type depends on the metadata storage path.<br /><br />`0` = None.<br />`1` = Stream group.<br />`2` = Table.<br />`3` = Column. |
| `partition_column_name` | **sysname** | Column used for partitioning when column partitioning is configured. |
| `encoding` | **tinyint** | Message encoding configured for the stream group.<br /><br />`1` = JSON.<br />`2` = Binary. |
| `streaming_dest_type` | **sysname** | The streaming destination type name. This string is distinct from the numeric `destination_type` column. |

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Example

```sql
EXECUTE sys.sp_help_change_event_stream_groups;
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](sys-sp-help-change-event-stream-transact-sql.md)
- [sys.sp_help_change_event_stream_tables (Transact-SQL)](sys-sp-help-change-event-stream-tables-transact-sql.md)
- [sys.sp_help_change_event_stream_settings (Transact-SQL)](sys-sp-help-change-event-stream-settings-transact-sql.md)
