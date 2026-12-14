---
title: "sys.sp_enable_event_stream (Transact-SQL)"
description: "Enables the change event streaming feature."
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: vanto
ms.date: 12/17/2025
ms.service: sql
ms.subservice: system-objects
ms.topic: "reference"
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys_sp_enable_event_stream_TSQL"
  - "sys_sp_enable_event_stream"
helpviewer_keywords:
  - "sys_sp_enable_event_stream"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---
# sys.sp_enable_event_stream (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Enables [change event streaming (CES)](../track-changes/change-event-streaming/overview.md) at the database level for the current database context.

After you enable CES, you can create stream groups. CES tracks changes only in tables that you configure for streaming and add to a stream group. Enabling CES by itself doesn't start tracking changes.

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

> [!IMPORTANT]
> For **change event streaming (CES)**, use [sys.sp_enable_change_event_stream](sys-sp-enable-change-event-stream-transact-sql.md) instead. `sys.sp_enable_event_stream` is deprecated and will be removed in a future release. Calls to the deprecated procedure temporarily continue to work and return a deprecation warning.

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_enable_event_stream
[ ; ]
```

## Arguments

None.

## Return code values

`0` (success) or `1` (failure).

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [What is change event streaming (preview)?](../track-changes/change-event-streaming/overview.md)
- [Configure change event streaming (preview)](../track-changes/change-event-streaming/configure.md)
- [sys.sp_enable_change_event_stream (Transact-SQL)](sys-sp-enable-change-event-stream-transact-sql.md)
