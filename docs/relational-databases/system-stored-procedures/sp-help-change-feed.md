---
title: "sys.sp_help_change_feed (Transact-SQL)"
description: "The sys.sp_help_change_feed system stored procedure monitors the current configuration of Azure Synapse Link or Fabric Mirrored Database."
author: WilliamDAssafMSFT
ms.author: wiassaf
ms.reviewer: imotiwala, anagha-todalbagi, ajayj, nanikolic
ms.date: 06/23/2025
ms.service: fabric
ms.subservice: system-objects
ms.topic: "reference"
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys.sp_help_change_feed_TSQL"
  - "sys.sp_help_change_feed"
  - "sp_help_change_feed_TSQL"
  - "sp_help_change_feed"
helpviewer_keywords:
  - "sp_help_change_feed"
dev_langs:
  - "TSQL"
monikerRange: ">=sql-server-ver16 || =azuresqldb-current || =azuresqldb-mi-current || =fabric || =fabric-sqldb || =azure-sqldw-latest"
---
# sys.sp_help_change_feed (Transact-SQL)

[!INCLUDE [sqlserver2022-asdb-asdbmi-asa-fabricmirroredsqldb-fabricsqldb](../../includes/applies-to-version/sqlserver2022-asdb-asdbmi-asa-fabricmirroredsqldb-fabricsqldb.md)]

Monitors the current configuration of the change feed.

This system stored procedure is used for:

- [Mirroring for SQL database in Microsoft Fabric](/fabric/database/sql/mirroring-overview)
- [Microsoft Fabric mirrored databases](/fabric/mirroring/overview)
- [Azure Synapse Link](../../sql-server/synapse-link/synapse-link-sql-server-change-feed-manage.md)

> [!IMPORTANT]
> For **change event streaming (CES)**, use [sys.sp_help_change_event_stream](sys-sp-help-change-event-stream-transact-sql.md). Use of `sys.sp_help_change_feed` for CES is deprecated and will be removed in a future release. During the transition, the deprecated procedure remains available for CES and raises a deprecation warning when CES is enabled. This procedure remains supported for the non-CES features listed in this article.

## Syntax

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

```syntaxsql
EXECUTE sys.sp_help_change_feed;
```

## Result set

| Column name | Data type | Description |
| --- | --- | --- |
| `table_group_id` | **uniqueidentifier** | The unique identifier of the table group. |
| `table_group_name` | **nvarchar(140)** | The name of the table group. |
| `destination_location` | **nvarchar(512)** | The landing zone folder URL or streaming destination. For CES, the value includes the destination fully qualified domain name (FQDN), port, and instance name, without a URI scheme. |
| `destination_credential` | **sysname** | The database-scoped credential name used to access the destination. |
| `workspace_id` | **nvarchar(247)** | The related Synapse workspace Azure resource ID. |
| `synapse_workgroup_name` | **nvarchar(50)** | The related Synapse workspace name. |
| `schema_name` | **sysname** | The database schema name of the change feed table. |
| `table_name` | **sysname** | The name of the change feed table. |
| `table_id` | **uniqueidentifier** | The unique identifier of the change feed table. Generated during the setup workflow. |
| `table_object_id` | **int** | The object ID of the change feed table. |
| `state` | **tinyint** | The state of the change feed table. Valid state values:<br /><br />`1` - Enabled.<br />`2` - Exporting.<br />`3` - Exported.<br />`4` - Active.<br />`5` - Disabled.<br />`6` - Pending disablement.<br />`7` - Reseeding.<br />`8` - Reseed notified.<br /><br />For CES, only `1`, `4`, `5`, and `6` apply, with the same meanings. |
| `version` | **binary(10)** | For Fabric Mirroring and Azure Synapse Link, the log sequence number (LSN) captured when the table snapshot starts. Changes after this LSN are delivered as change rows after the snapshot completes. For CES, this column doesn't apply and returns `0x00000000000000000000`. |
| `snapshot_phase` | **tinyint** | Phase of the current snapshot, which progresses from one to six. This column doesn't apply to CES.<br /><br />`1` - ABORT_PRIOR_SNAPSHOT_IF_ANY<br />`2` - SET_TABLEVERSIONLSN<br />`3` - EXPORT_SCHEMA_FILE<br />`4` - EMIT_SNAPSHOT_BEGINENTRY<br />`5` - EXPORT_DATA_FILE<br />`6` - EMIT_SNAPSHOT_ENDENTRY |
| `snapshot_current_phase_time` | **datetime** | Time when the current snapshot phase started. This column doesn't apply to CES. |
| `snapshot_retry_count` | **int** | Number of times the snapshot operation attempted a retry. This column doesn't apply to CES. |
| `snapshot_start_time` | **datetime** | Start time of the snapshot phase. This column doesn't apply to CES. |
| `snapshot_end_time` | **datetime** | End time of the snapshot phase. This column doesn't apply to CES. |
| `snapshot_row_count` | **int** | The number of rows exported during the snapshot operation of the change feed table. This column doesn't apply to CES. |
| `destination_type` | **tinyint** or **smallint** | `0` = Azure Synapse Link.<br />`1` = Change event streaming.<br />`2` = Fabric Mirroring.<br /><br />The returned data type depends on the metadata storage path: **tinyint** for user metadata or **smallint** for internal metadata. |

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Examples

To check the status of tables and metadata:

```sql
EXECUTE sp_help_change_feed;
```

## Related content

- [sys.sp_help_change_feed_table (Transact-SQL)](sp-help-change-feed-table.md)
- [sys.sp_help_change_feed_table_groups (Transact-SQL)](sp-help-change-feed-table-groups.md)
- [sys.sp_help_change_feed_settings (Transact-SQL)](sp-help-change-feed-settings.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](sys-sp-help-change-event-stream-transact-sql.md)
- [sys.sp_change_feed_configure_parameters (Transact-SQL)](sp-change-feed-configure-parameters.md)
- [sys.dm_change_feed_log_scan_sessions (Transact-SQL)](../system-dynamic-management-objects/sys-dm-change-feed-log-scan-sessions.md)
- [sys.dm_change_feed_errors (Transact-SQL)](../system-dynamic-management-objects/sys-dm-change-feed-errors.md)
