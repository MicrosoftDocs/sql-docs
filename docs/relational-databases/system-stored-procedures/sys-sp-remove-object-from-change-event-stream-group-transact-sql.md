---
title: "sys.sp_remove_object_from_change_event_stream_group (Transact-SQL)"
description: "Removes a table from a change event streaming group."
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
  - "sys_sp_remove_object_from_change_event_stream_group_TSQL"
  - "sys_sp_remove_object_from_change_event_stream_group"
helpviewer_keywords:
  - "sys_sp_remove_object_from_change_event_stream_group"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---

# sys.sp_remove_object_from_change_event_stream_group (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Removes a table from a stream group for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

[!INCLUDE [change-event-streaming-t-sql-availability](../../includes/change-event-streaming-t-sql-availability.md)]

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_remove_object_from_change_event_stream_group
    [ @stream_group_name = ] N'stream_group_name'
    , [ @object_name = ] N'schema_name.object_name'
[ ; ]
```

## Arguments

Specify the stream group and the source table to remove from it.

#### [ @stream_group_name = ] N'*stream_group_name*'

Specifies the name of the stream group from which you want to remove the table. *@stream_group_name* is **sysname**, with no default, and can't be `NULL`.

#### [ @object_name = ] N'*schema_name.object_name*'

Specifies the name of the table you want to remove from the specified stream group. *@object_name* is **nvarchar(512)**, with no default, and can't be `NULL`. Use a two-part table name that includes both the schema name and table name.

## Return code values

`0` (success) or `1` (failure).

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [Configure change event streaming](../track-changes/change-event-streaming/configure.md)
- [sys.sp_add_object_to_change_event_stream_group (Transact-SQL)](sys-sp-add-object-to-change-event-stream-group-transact-sql.md)
- [sys.sp_drop_change_event_stream_group (Transact-SQL)](sys-sp-drop-change-event-stream-group-transact-sql.md)
