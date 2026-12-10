---
title: "sys.dm_change_event_stream_errors (Transact-SQL)"
description: "Returns recent errors for monitoring and troubleshooting change event streaming."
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
  - "sys.dm_change_event_stream_errors_TSQL"
  - "sys.dm_change_event_stream_errors"
  - "dm_change_event_stream_errors_TSQL"
  - "dm_change_event_stream_errors"
helpviewer_keywords:
  - "sys.dm_change_event_stream_errors dynamic management view"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.dm_change_event_stream_errors (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns recent errors for monitoring and troubleshooting [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

Use this dynamic management view for CES to investigate errors that occur while publishing change events.

The view reads the same per-database error history as [sys.dm_change_feed_errors](sys-dm-change-feed-errors.md), but it's available only while CES is enabled. If CES is disabled, this view returns no rows.

> [!NOTE]
> The shared error history isn't filtered by feature. This view and `sys.dm_change_feed_errors` can both return CES errors.

| Column name | Data type | Description |
| --- | --- | --- |
| `session_id` | **int** | The `session_id` from [sys.dm_change_event_stream_log_scan_sessions](sys-dm-change-event-stream-log-scan-sessions-transact-sql.md). Use this column to join log scan sessions with change event stream errors. |
| `source_task` | **tinyint** | Internal change-feed task identifier for CES errors.<br /><br />`0` = Undefined.<br />`1` = Timer.<br />`2` = Capture.<br />`3` = Publish.<br />`4` = Commit. |
| `stream_group_id` | **uniqueidentifier** | Stream group identifier for CES errors. |
| `table_id` | **int** | The `object_id` of the relevant table. |
| `capture_phase_number` | **int** | Log reader scan phase. If the capture job finishes but the publish or commit job is still in progress, the phase number stays at the last scan (batch processing phase 7). For more information, see `batch_processing_phase` in [sys.dm_change_event_stream_log_scan_sessions](sys-dm-change-event-stream-log-scan-sessions-transact-sql.md). |
| `entry_time` | **datetime** | The date and time when the error was logged. This value corresponds to the timestamp in the SQL error log. In SQL Server and Azure SQL Managed Instance, this time is reported in the configured local time zone. In Azure SQL Database, the time zone is UTC. |
| `error_number` | **int** | ID of the error message. |
| `error_severity` | **int** | Severity level of the message, between 1 and 25. |
| `error_state` | **int** | State number of the error. |
| `error_message` | **nvarchar(1024)** | Message text of the error. |
| `batch_start_lsn` | **nvarchar(23)** | Starting LSN value of the rows being processed when the error occurred.<br /><br />`0` = The error didn't occur within a log scan session. |
| `batch_end_lsn` | **nvarchar(23)** | End LSN value of the rows being processed when the error occurred.<br /><br />`0` = The error didn't occur within a log scan session. |
| `tran_begin_lsn` | **nvarchar(23)** | `Begin_lsn` of the failed transaction. |
| `tran_commit_lsn` | **nvarchar(23)** | Commit LSN for the change row in the change data row set on which the failure occurred. |
| `sequence_value` | **nvarchar(23)** | LSN value of the rows being processed when the error occurred.<br /><br />`0` = The error didn't occur within a log scan session. |
| `command_id` | **int** | Command ID from the change row that failed to publish. |

## Remarks

This DMV shows up to the 64 most recently logged errors. The DMV might include multiple errors per log scan session, such as retry attempts after failures that occur while publishing changes.

The list of errors auto-rotates. Newer errors push out earlier entries. Errors that stop occurring remain until newer errors push them out or the list clears completely. The error list is stored in SQL memory, so events such as SQL engine restarts, or disabling the underlying change feed, clear it.

For CES, use this view instead of `sys.dm_change_feed_errors`. It renames `table_group_id` to `stream_group_id` and doesn't return the `monitoring_error` column. These schema differences don't filter the shared error history by feature.

## Permissions

To query the `sys.dm_change_event_stream_errors` dynamic management view, you need `VIEW DATABASE STATE` or `VIEW DATABASE PERFORMANCE STATE` permission. For more information about permissions on dynamic management views, see [Dynamic management views and functions](system-dynamic-management-objects.md).

In SQL database in Microsoft Fabric, a user must be granted `VIEW DATABASE STATE` in the database, or be a member of any [role in the Fabric workspace](/fabric/get-started/roles-workspaces).

## Example

```sql
SELECT *
FROM sys.dm_change_event_stream_errors
ORDER BY entry_time DESC;
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.dm_change_event_stream_log_scan_sessions (Transact-SQL)](sys-dm-change-event-stream-log-scan-sessions-transact-sql.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](../system-stored-procedures/sys-sp-help-change-event-stream-transact-sql.md)
