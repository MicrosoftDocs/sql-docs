---
title: "sys.sp_disable_change_event_stream (Transact-SQL)"
description: "Disables change event streaming for the current database."
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: mathoma, randolphwest
ms.date: 08/14/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: reference
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys_sp_disable_change_event_stream_TSQL"
  - "sys_sp_disable_change_event_stream"
helpviewer_keywords:
  - "sys_sp_disable_change_event_stream"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_disable_change_event_stream (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Disables [change event streaming (CES)](../track-changes/change-event-streaming/overview.md) at the database level for the current database context, including all associated tables.

> [!NOTE]
> Disabling CES removes its configuration from the database, including stream groups and their associations with source tables. After you [re-enable CES](sys-sp-enable-change-event-stream-transact-sql.md), [recreate the stream groups](sys-sp-create-change-event-stream-group-transact-sql.md) and [add the source tables](sys-sp-add-object-to-change-event-stream-group-transact-sql.md) to the appropriate stream groups.
>
> CES doesn't track changes for any tables while it's disabled. CES captures changes for a table only after you re-enable CES and configure that table for streaming. Changes made while CES is disabled don't produce events after you re-enable it.

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_disable_change_event_stream
[ ; ]
```

## Arguments

None.

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_enable_change_event_stream (Transact-SQL)](sys-sp-enable-change-event-stream-transact-sql.md)
