---
title: "sys.sp_enable_change_event_stream (Transact-SQL)"
description: "Enables change event streaming for the current database."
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
  - "sys_sp_enable_change_event_stream_TSQL"
  - "sys_sp_enable_change_event_stream"
helpviewer_keywords:
  - "sys_sp_enable_change_event_stream"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_enable_change_event_stream (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Enables [change event streaming (CES)](../track-changes/change-event-streaming/overview.md) at the database level for the current database context.

After you enable CES, you can create stream groups. CES tracks changes only in tables that you configure for streaming and add to a stream group. Enabling CES by itself doesn't start tracking changes.

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_enable_change_event_stream
[ ; ]
```

## Arguments

None.

## Return code values

`0` (success) or `1` (failure).

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_disable_change_event_stream (Transact-SQL)](sys-sp-disable-change-event-stream-transact-sql.md)
- [sys.sp_create_change_event_stream_group (Transact-SQL)](sys-sp-create-change-event-stream-group-transact-sql.md)
