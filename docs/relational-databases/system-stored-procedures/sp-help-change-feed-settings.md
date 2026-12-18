---
title: "sys.sp_help_change_feed_settings (Transact-SQL)"
description: "The sys.sp_help_change_feed_settings system stored procedure returns state information for Microsoft Fabric Mirroring."
author: WilliamDAssafMSFT
ms.author: wiassaf
ms.reviewer: imotiwala, ajayj, nanikolic
ms.date: 12/17/2025
ms.service: fabric
ms.subservice: system-objects
ms.topic: "reference"
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
f1_keywords:
  - "sys.sp_help_change_feed_settings_TSQL"
  - "sys.sp_help_change_feed_settings"
  - "sp_help_change_feed_settings_TSQL"
  - "sp_help_change_feed_settings"
helpviewer_keywords:
  - "sp_help_change_feed_settings"
dev_langs:
  - "TSQL"
monikerRange: ">=sql-server-ver16 || =azuresqldb-current || =azuresqldb-mi-current || =fabric || =fabric-sqldb || =azure-sqldw-latest"
---
# sys.sp_help_change_feed_settings (Transact-SQL)

[!INCLUDE [sqlserver2022-asdb-asdbmi-asa-fabricmirroredsqldb-fabricsqldb](../../includes/applies-to-version/sqlserver2022-asdb-asdbmi-asa-fabricmirroredsqldb-fabricsqldb.md)]

Provides the status and configuration of the [Fabric Mirrored Database](/fabric/database/mirrored-database/overview) change feed feature. Changes to change feed settings are made with [sys.sp_change_feed_configure_parameters](sp-change-feed-configure-parameters.md).

This system stored procedure is used for:

- [Mirroring for SQL database in Microsoft Fabric](/fabric/database/sql/mirroring-overview)
- [Microsoft Fabric mirrored databases](/fabric/mirroring/overview)
- [Azure Synapse Link](../../sql-server/synapse-link/synapse-link-sql-server-change-feed-manage.md)

> [!IMPORTANT]
> For **change event streaming (CES)**, use [sys.sp_help_change_event_stream_settings](sys-sp-help-change-event-stream-settings-transact-sql.md). Use of `sys.sp_help_change_feed_settings` for CES is deprecated and will be removed in a future release. During the transition, the deprecated procedure remains available for CES and raises a deprecation warning when CES is enabled. This procedure remains supported for the non-CES features listed in this article.

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_help_change_feed_settings
[ ; ]
```

## Arguments

None.

## Result set

The result set includes the following four columns. For Azure Synapse Link and for CES, these are the only columns returned.

| Column name | Data type | Description |
| --- | --- | --- |
| `maxtrans` | **int** | Maximum number of transactions to process in each cycle. |
| `seqno` | **binary(10)** | Log sequence number (LSN) marker that tracks the last published LSN (log record). |
| `schema_version` | **int** | Tracks the current schema version of the database. Determines whether the schema needs to be updated on startup. |
| `pollinterval` | **int** | The frequency, in seconds, at which the log is scanned for new changes. |

For Fabric Mirroring, the procedure might also return the following columns, depending on the platform and metadata schema version. These columns don't apply to CES.

| Column name | Data type | Description |
| --- | --- | --- |
| `reseed_state` | **tinyint** | `0` = Normal.<br /><br />`1` = The database starts reinitializing to Fabric. Transitional state.<br /><br />`2` = The database reinitializes to Fabric and waits for replication to restart. Transitional state. When replication starts, `reseed_state` returns to `0`. |
| `autoreseed` | **nvarchar(11)** | Whether automatic reseeding is enabled for the current database in Fabric Mirroring.<br /><br />`0` = Disabled.<br />`1` = Enabled.<br /><br />The autoreseed feature is disabled by default in SQL Server 2025. The autoreseed feature is enabled and can't be managed or disabled in Azure SQL Database and Azure SQL Managed Instance. For more information, see [Configure automatic reseed for Fabric mirrored databases from SQL Server](/fabric/database/mirrored-database/sql-server-configure-automatic-reseed). |
| `autoreseedthreshold` | **nvarchar(11)** | If `autoreseed` is enabled, the transaction log usage percentage at which to trigger automatic reseed. The default is `70`. For SQL Server 2025, configure this value when `autoreseed` is enabled. |
| `dynamicmaxtrans` | **nvarchar(11)** | Whether the dynamic maximum transactions setting is enabled. The dynamic maximum transactions feature is enabled by default in SQL Server 2025. The dynamic maximum transactions feature is enabled and can't be managed or disabled in Azure SQL Database and Azure SQL Managed Instance. Fabric Mirroring follows the maximum number of transactions to process in each scan cycle defined by the `maxtrans` setting. When `dynamicmaxtrans` = `1`, Fabric Mirroring dynamically adjusts the number of transactions to process per scan between `dynamicmaxtranslowerbound` and `maxtrans`. For more information, see [Mirrored databases from SQL Server performance](/fabric/database/mirrored-database/sql-server-performance). |
| `dynamicmaxtranslowerbound` | **nvarchar(11)** | The lower bound for the dynamic maximum transactions setting for Fabric Mirroring. The default is `200`. To change this value, use [sys.sp_change_feed_configure_parameters](sp-change-feed-configure-parameters.md). |

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Related content

- [sys.sp_change_feed_configure_parameters (Transact-SQL)](sp-change-feed-configure-parameters.md)
- [sys.sp_help_change_feed (Transact-SQL)](sp-help-change-feed.md)
- [sys.sp_help_change_feed_table (Transact-SQL)](sp-help-change-feed-table.md)
- [sys.sp_help_change_feed_table_groups (Transact-SQL)](sp-help-change-feed-table-groups.md)
- [sys.sp_help_change_event_stream_settings (Transact-SQL)](sys-sp-help-change-event-stream-settings-transact-sql.md)
- [sys.dm_change_feed_log_scan_sessions (Transact-SQL)](../system-dynamic-management-objects/sys-dm-change-feed-log-scan-sessions.md)
- [sys.dm_change_feed_errors (Transact-SQL)](../system-dynamic-management-objects/sys-dm-change-feed-errors.md)
