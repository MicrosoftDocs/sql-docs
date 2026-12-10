---
title: "sys.dm_change_event_stream_log_scan_sessions (Transact-SQL)"
description: "Returns log scan session history for monitoring and troubleshooting change event streaming."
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
  - "sys.dm_change_event_stream_log_scan_sessions_TSQL"
  - "sys.dm_change_event_stream_log_scan_sessions"
  - "dm_change_event_stream_log_scan_sessions_TSQL"
  - "dm_change_event_stream_log_scan_sessions"
helpviewer_keywords:
  - "sys.dm_change_event_stream_log_scan_sessions dynamic management view"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.dm_change_event_stream_log_scan_sessions (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns log scan session history for monitoring and troubleshooting [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

Use this dynamic management view for CES to investigate log scan activity.

The view reads the same per-database log scan session history as [sys.dm_change_feed_log_scan_sessions](sys-dm-change-feed-log-scan-sessions.md), but it's available only while CES is enabled. If CES is disabled, this view returns no rows.

> [!NOTE]
> The shared log scan session history isn't filtered by feature. This view and `sys.dm_change_feed_log_scan_sessions` can both return the same session history.

| Column name | Data type | Description |
| --- | --- | --- |
| `session_id` | **int** | ID of the session.<br /><br />`0` = The data returned in this row is an aggregate of all sessions since the instance of [!INCLUDE [ssNoVersion](../../includes/ssnoversion-md.md)] was last started. |
| `start_time` | **datetime** | Time the session began. For SQL Server and Azure SQL Managed Instance, the time is in the local time zone of the instance. For Azure SQL Database, the time is in UTC.<br /><br />When `session_id` = 0, the time aggregated data collection began. |
| `end_time` | **datetime** | Time the session ended. For SQL Server and Azure SQL Managed Instance, the time is in the local time zone of the instance. For Azure SQL Database, the time is in UTC.<br /><br />`NULL` = The session is active.<br /><br />When `session_id` = 0, the time the last session ended. |
| `duration` | **int** | Elapsed duration, in seconds, of the session. Empty scan sessions can have a nonzero duration.<br /><br />When `session_id` = 0, the sum of the duration, in seconds, of all sessions with change feed transactions. |
| `batch_processing_phase` | **nvarchar(200)** | The stage of scan reached in a particular log scan session. The following phases are currently implemented:<br /><br />`1` = Reading configuration.<br />`2` = First scan, building hash table.<br />`3` = Second scan.<br />`4` = Second scan.<br />`5` = Second scan.<br />`6` = Schema versioning.<br />`7` = Last scan, publish, and commit.<br />`8` = Done. |
| `error_count` | **int** | Number of errors encountered.<br /><br />When `session_id` = 0, the total number of errors in all sessions. |
| `batch_start_lsn` | **nvarchar(23)** | Starting LSN for the session.<br /><br />When `session_id` = 0, the starting LSN for the last session. |
| `currently_processed_lsn` | **nvarchar(23)** | Current LSN being scanned.<br /><br />When `session_id` = 0, the current LSN is 0. |
| `batch_end_lsn` | **nvarchar(23)** | Ending LSN for the session.<br /><br />`NULL` = The session is active.<br /><br />When `session_id` = 0, the ending LSN for the last session. |
| `tran_count` | **bigint** | Number of replicated or tracked transactions processed by the shared log scan. This counter is populated in `batch_processing_phase` 2.<br /><br />When `session_id` = 0, the number of processed transactions in all sessions. |
| `currently_processed_commit_lsn` | **nvarchar(23)** | LSN of the last commit log record processed.<br /><br />When `session_id` = 0, the last commit log record LSN for any session. |
| `currently_processed_commit_time` | **datetime** | Commit time recorded in the last processed commit log record. For SQL Server and Azure SQL Managed Instance, the time is in the local time zone of the instance. For Azure SQL Database, the time is in UTC.<br /><br />When `session_id` = 0, the recorded commit time most recently copied from a session into the aggregate row. |
| `log_record_count` | **bigint** | Number of log records scanned.<br /><br />When `session_id` = 0, the number of records scanned for all sessions. |
| `schema_change_count` | **int** | Number of data definition language (DDL) operations detected. This counter is populated in `batch_processing_phase` 6.<br /><br />When `session_id` = 0, the number of DDL operations processed in all sessions. |
| `command_count` | **bigint** | Number of commands processed.<br /><br />When `session_id` = 0, the number of commands processed in all sessions. |
| `latency` | **int** | Time, in seconds, from the commit timestamp of the last tracked transaction completed for publishing to the end of the scan session. This value reflects shared log scan activity and isn't isolated by feature. This counter is populated at the end of `batch_processing_phase` 7.<br /><br />When `session_id` = 0, the last nonzero latency value recorded by a session. |
| `rows_left_to_publish` | **bigint** | Number of rows that remain to be published. |
| `empty_scan_count` | **int** | Number of consecutive scan sessions that found no log records relevant to publishing. A scan can encounter log records for objects that aren't configured for publishing. Those records are skipped, and the scan is counted as empty if it produces no change commands for publishing, even when other log records are scanned.<br /><br />When `session_id` = 0, this value is 0. |
| `failed_sessions_count` | **int** | Number of sessions that failed.<br /><br />When `session_id` = 0, this value is 0. |

## Remarks

For CES, use this view instead of `sys.dm_change_feed_log_scan_sessions`. It doesn't return the `table_groups_to_commit` column. This schema difference doesn't filter the shared log scan session history by feature.

## Permissions

To query the `sys.dm_change_event_stream_log_scan_sessions` dynamic management view, you need `VIEW DATABASE STATE` or `VIEW DATABASE PERFORMANCE STATE` permission. For more information about permissions on dynamic management views, see [Dynamic management views and functions](system-dynamic-management-objects.md).

In SQL database in Microsoft Fabric, a user must be granted `VIEW DATABASE STATE` in the database, or be a member of any [role in the Fabric workspace](/fabric/get-started/roles-workspaces).

## Example

```sql
SELECT *
FROM sys.dm_change_event_stream_log_scan_sessions
ORDER BY start_time DESC;
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.dm_change_event_stream_errors (Transact-SQL)](sys-dm-change-event-stream-errors-transact-sql.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](../system-stored-procedures/sys-sp-help-change-event-stream-transact-sql.md)
