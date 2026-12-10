---
title: "sys.sp_help_change_event_stream_settings (Transact-SQL)"
description: "Returns change event streaming settings for the current database."
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: mathoma, randolphwest
ms.date: 10/14/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: reference
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys_sp_help_change_event_stream_settings_TSQL"
  - "sys_sp_help_change_event_stream_settings"
helpviewer_keywords:
  - "sys_sp_help_change_event_stream_settings"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_help_change_event_stream_settings (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Returns [change event streaming (CES)](../track-changes/change-event-streaming/overview.md) settings for the current database.

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_help_change_event_stream_settings
[ ; ]
```

## Arguments

None.

## Result set

| Column name | Data type | Description |
| --- | --- | --- |
| `maxtrans` | **int** | Maximum number of transactions to process in each cycle. |
| `seqno` | **binary(10)** | Log sequence number (LSN) marker that tracks the last published LSN (log record). |
| `schema_version` | **int** | Tracks the current schema version of the database. Determines whether the schema needs to be updated on startup. |
| `pollinterval` | **int** | The frequency, in seconds, at which the log is scanned for new changes. |

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Example

```sql
EXECUTE sys.sp_help_change_event_stream_settings;
```

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_help_change_event_stream (Transact-SQL)](sys-sp-help-change-event-stream-transact-sql.md)
- [sys.sp_help_change_event_stream_groups (Transact-SQL)](sys-sp-help-change-event-stream-groups-transact-sql.md)
- [sys.sp_help_change_event_stream_tables (Transact-SQL)](sys-sp-help-change-event-stream-tables-transact-sql.md)
