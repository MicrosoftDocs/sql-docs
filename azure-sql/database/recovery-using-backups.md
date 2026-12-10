---
title: Restore a Database from a Backup
titleSuffix: Azure SQL Database
description: Learn about point-in-time restore, which enables you to roll back a database in Azure SQL Database up to 35 days.
author: WilliamDAssafMSFT
ms.author: wiassaf
ms.reviewer: dinethi, danil
ms.date: 01/26/2026
ms.service: azure-sql-database
ms.subservice: backup-restore
ms.topic: how-to
ms.custom:
  - azure-sql-split
  - sfi-image-nochange
monikerRange: "=azuresql || =azuresql-db"
---
# Restore a database from a backup in Azure SQL Database

[!INCLUDE [appliesto-sqldb](../includes/appliesto-sqldb.md)]

<!---
Some of the content in this article is duplicated in /azure-sql/managed-instance/recovery-using-backups.md. Any relevant changes made to this article should be made in the other article as well.  
--->

> [!div class="op_single_selector"]
> * [Azure SQL Database](recovery-using-backups.md?view=azuresql-db&preserve-view=true)
> * [Azure SQL Managed Instance](../managed-instance/recovery-using-backups.md?view=azuresql-mi&preserve-view=true)

This article provides steps to recover any database from a backup in Azure SQL Database, including Hyperscale databases. 

## Overview

[Automated database backups](automated-backups-overview.md) help protect your databases from user and application errors, accidental database deletion, and prolonged outages. This built-in capability is available for all service tiers and compute sizes. The following options are available for database recovery through automated backups:

- Create a new database on the same server, recovered to a specified point in time within the retention period with [Point-in-time restore](#point-in-time-restore). 
- Create a database on the same server, recovered to the deletion time for a [deleted database](#restore-deleted-database).
- Create a new database on any server in the same region, recovered to the time of a recent backup with [long-term retention restore](#long-term-backup-restore) or [geo-restore](#geo-restore).
- Create a new database on any server in any other region, recovered to the point of the most recent replicated backups with [geo-restore](#geo-restore).

If you configured [long-term retention (LTR)](long-term-retention-overview.md), you can also create a new database from any long-term retention backup on any server.

> [!IMPORTANT]  
> - You can't overwrite an existing database during restore.
> - Database restore operations don't restore the tags of the original database.

When you're using the Standard or Premium service tier in the DTU purchasing model, your database restore might incur an extra storage cost. The extra cost happens when the maximum size of the restored database is greater than the amount of storage included with the target database's service tier and service objective.

For pricing details of extra storage, see the [SQL Database pricing page](https://azure.microsoft.com/pricing/details/sql-database/). If the actual amount of used space is less than the amount of storage included, you can avoid this extra cost by setting the maximum database size to the included amount.

[!INCLUDE [hyperscale-cross-tier-restore-note](../includes/hyperscale-cross-tier-restore-note.md)]

## Recovery time

Several factors affect the recovery time to restore a database through automated database backups:

- The size of the database
- The compute size of the database
- The size of the transaction log backups involved
- The amount of activity that needs to be replayed to recover to the restore point
- The network bandwidth if the restore is to a different region
- The number of concurrent restore requests that are processed in the target region

For a large or very active database in the service tiers other than [Hyperscale](service-tier-hyperscale.md), the restore might take several hours. A prolonged outage in a region might cause a high number of geo-restore requests for disaster recovery. When there are many requests, the recovery time for individual databases can increase. For information on recovery times, see [RTO and RPO](business-continuity-high-availability-disaster-recover-hadr-overview.md?view=azuresql-db&preserve-view=true#rto-and-rpo).

For a single subscription, you have the following limitations on the number of concurrent restore requests. These limitations apply to any combination of point-in-time restores, geo-restores, and restores from long-term retention backup.

| **Deployment option** | **Max # of concurrent requests being processed** | **Max # of concurrent requests being submitted** |
| :--- | --: | --: |
| Single database (per subscription) | 30 | 100 |
| Elastic pool (per pool) | 4 | 2,000 |

## Permissions

To recover by using automated backups, you must be either:

- A member of the Contributor role or the SQL Server Contributor role in the subscription or resource group that contains the logical server
- The subscription or resource group owner

For more information, see [Azure RBAC: Built-in roles](/azure/role-based-access-control/built-in-roles).

You can recover by using the Azure portal, PowerShell, or the REST API. You can't use Transact-SQL.

Azure SQL Database backups are managed automatically. No one has direct access to the backups. The backups are deleted once the configured retention period expires. For more information, see [Automated backups in Azure SQL Database](automated-backups-overview.md) and [Long-term retention](long-term-retention-overview.md).

## Point-in-time restore

You can restore any database to an earlier point in time within its retention period. The restore request can specify any service tier or compute size for the restored database. When you're restoring a database into an elastic pool, ensure that you have sufficient resources in the pool to accommodate the database.

When the restore is complete, it creates a new database on the same server as the original database. The restored database is charged at normal rates, based on its service tier and compute size. You don't incur charges until the database restore is complete.

You generally restore a database to an earlier point for recovery purposes. You can treat the restored database as a replacement for the original database or use it as a data source to update the original database.

- **Database replacement**

  If you want the restored database to be a replacement for the original database, you should specify the original database's compute size and service tier. You can then rename the original database and give the restored database the original name by using the [ALTER DATABASE](/sql/t-sql/statements/alter-database-azure-sql-database) command in T-SQL.

- **Data recovery**

  If you plan to retrieve data from the restored database to recover from a user or application error, you need to write and run a data recovery script that extracts data from the restored database and applies to the original database. Although the restore operation might take a long time to complete, the restoring database is visible in the database list throughout the restore process.

  If you delete the database during the restore, the restore operation is canceled. You won't be charged for the database that didn't complete the restore.

### [Azure portal](#tab/azure-portal)

To recover a database to a point in time by using the Azure portal, open the database overview page and select **Restore** on the toolbar to open the **Create SQL Database - Restore database** page:

:::image type="content" source="media/recovery-using-backups/restore-database-portal.png" alt-text="Screenshot of the restore option highlighted on the SQL database overview page in the Azure portal.":::

On the **Create SQL Database - Restore database** page, specify the source for the backup and then select the point-in-time backup point from which a new database will be created. Since the chosen database is to be restored to the current server, the source database and target server are grayed out.

### [Azure CLI](#tab/azure-cli)

To restore a database from a PITR backup by using the Azure CLI, see [az sql db restore](/cli/azure/sql/db#az-sql-db-restore).

### [PowerShell](#tab/powershell)

[!INCLUDE [updated-for-az](../includes/updated-for-az.md)]

For a sample PowerShell script that shows how to perform a point-in-time restore of a database, see [Restore a database by using PowerShell](scripts/restore-database-powershell.md).

To recover a database from a PITR backup by using PowerShell, use the following cmdlets:

| Cmdlet | Description |
| --- | --- |
| [Get-AzSqlDatabase](/powershell/module/az.sql/get-azsqldatabase) | Gets one or more databases. |
| [Restore-AzSqlDatabase](/powershell/module/az.sql/restore-azsqldatabase) | Use the `-FromPointInTimeBackup` parameter to restore to a point in time.  |

> [!IMPORTANT]  
> - Restore points represent a period between the earliest restore point and the latest log backup point. Information on the latest restore point is currently unavailable on Azure PowerShell.

### [REST API](#tab/rest-api)

To recover a database from a PITR backup by using the REST API:

| API | Description |
| --- | --- |
| [Databases - Create Or Update](/rest/api/sql/databases/create-or-update#createmode) | Use `createMode=PointInTimeRestore` to restore a database. |
| [Database Operations - List By Database](/rest/api/sql/database-operations/list-by-database) | Gets a list of operations performed on the database. |

---

### Point-in-time restore considerations

- You can perform a point-in-time restore of a database to the same server. Cross-server, cross-subscription, and cross-geo point-in-time restore is not currently supported. To restore a database to a different region using geo-replicated backups, see [Geo-restore](#geo-restore).
- You can't perform a point-in-time restore on a geo-secondary database. You can do so only on a primary database.
- The `BackupFrequency` parameter isn't supported for Hyperscale databases.  
- Database restore operations are resource-intensive and might require a service tier of S3 or greater for the restoring (target) database. Once restore completes, the database or elastic pool might be scaled down, if required.
- If you created any [In-Memory OLTP](in-memory-oltp-overview.md#in-memory-oltp) objects in a database in the Business Critical or Premium service tiers, then you must use the Business Critical or Premium service tiers for the restored database. For more information, see [Restore a database with In-Memory OLTP objects](in-memory-oltp-overview.md#restore-a-database-with-in-memory-oltp-objects).
- When you do a point-in-time restore on a database that has change data capture (CDC) enabled, ensure the source database has enough allocated space.

## Long-term backup restore

To perform a restore operation on a long-term backup, you can use the Azure portal, the Azure CLI, Azure PowerShell, or the REST API. For more information, see [Restore a long-term backup](long-term-backup-retention-configure.md#view-backups-and-restore-from-a-backup).

> [!IMPORTANT]
> Some older APIs used for long-term retention (LTR) backup operations are deprecated and no longer supported. Avoid using legacy PowerShell cmdlets such as `Copy-AzSqlDatabaseLongTermRetentionBackup`. Use the supported restore methods described in this article instead.

### [Azure portal](#tab/azure-portal)

To recover a long-term backup by using the Azure portal, go to your logical server. Select **Backups** under **Data Management**, and then select **Manage** under **Available LTR backups** for the database you're trying to restore.

:::image type="content" source="media/long-term-backup-retention-configure/ltr-available-backups-tab.png" alt-text="Screenshot of the Azure portal that shows available long-term retention backups." lightbox="media/long-term-backup-retention-configure/ltr-available-backups-tab.png":::

### [Azure CLI](#tab/azure-cli)

To restore a database by using the Azure CLI, see [az sql db ltr-backup restore](/cli/azure/sql/db/ltr-backup#az-sql-db-ltr-backup-restore).

### [PowerShell](#tab/powershell)

To restore a database by using PowerShell, use the following cmdlets:

| Cmdlet | Description |
| --- | --- |
| [Get-AzSqlDatabase](/powershell/module/az.sql/get-azsqldatabase) | Gets one or more databases. |
| [Get-AzSqlDatabaseGeoBackup](/powershell/module/az.sql/get-azsqldatabasegeobackup) | Gets a geo-redundant backup of a database. |
| [Restore-AzSqlDatabase -FromLongTermRetentionBackup](/powershell/module/az.sql/restore-azsqldatabase) | Use the `-FromLongTermRetentionBackup` parameter to restore a database from long-term backup. |

> [!WARNING]
> The `Copy-AzSqlDatabaseLongTermRetentionBackup` cmdlet uses a deprecated API and is not supported. Do not use this cmdlet. Use the supported restore methods documented in this article.

For more information, see [Restore-AzSqlDatabase](/powershell/module/az.sql/restore-azsqldatabase).

### [REST API](#tab/rest-api)

To restore a database by using the REST API:

| API | Description |
| --- | --- |
| [Databases - Create Or Update](/rest/api/sql/databases/create-or-update#createmode) | Use `createMode=RestoreLongTermRetentionBackup` to restore a database from long-term retention. |
| [Get Create or Update Database Status](/rest/api/sql/operations) | Restores a database from long-term backup. |

---

<a id="deleted-database-restore"></a>

## Restore deleted database

You can restore a deleted database to the deletion time, or an earlier point in time, on the same server by using the Azure portal, the Azure CLI, Azure PowerShell, and the REST API.

> [!IMPORTANT]  
> If you delete a server, all of its databases and their PITR backups are also deleted. You can't restore a deleted server, and you can't restore the deleted databases from PITR backups. 
>
> If you had configured LTR backups for those databases, you can use those backups to restore the databases to a different server. If the logical server has been deleted, use Azure CLI or PowerShell commands to view and restore LTR backups.

### [Azure portal](#tab/azure-portal)

To recover a deleted database to the deletion time by using the Azure portal, open the server's overview page and select **Deleted databases**. Select a deleted database that you want to restore, and then enter the name for the new database that will be created with data restored from the backup.

:::image type="content" source="media/recovery-using-backups/restore-deleted-sql-database-annotated.png" alt-text="Screenshot of the Azure portal that shows how to restore a deleted database." lightbox="media/recovery-using-backups/restore-deleted-sql-database-annotated.png":::

> [!TIP]  
> It might take several minutes for recently deleted databases to appear on the **Deleted databases** page in the Azure portal, or when you want to display deleted databases programmatically.

### [Azure CLI](#tab/azure-cli)

To restore a database by using the Azure CLI, see [az sql db restore](/cli/azure/sql/db#az-sql-db-restore).

### [PowerShell](#tab/powershell)

To restore a deleted database by using PowerShell, use the following cmdlets:

| Cmdlet | Description |
| --- | --- |
| [Get-AzSqlDatabase](/powershell/module/az.sql/get-azsqldatabase) | Gets one or more databases. |
| [Get-AzSqlDeletedDatabaseBackup](/powershell/module/az.sql/get-azsqldeleteddatabasebackup) | Gets a deleted database that you can restore. |
| [Restore-AzSqlDatabase](/powershell/module/az.sql/restore-azsqldatabase) | Use the `-FromDeletedDatabaseBackup` parameter to restore a deleted database. |

For a sample PowerShell script that shows how to restore a deleted database in Azure SQL Database, see [Restore a database by using PowerShell](scripts/restore-database-powershell.md).

### [REST API](#tab/rest-api)

To restore a deleted database by using the REST API:

| API | Description |
| --- | --- |
| [Databases - Create Or Update](/rest/api/sql/databases/create-or-update#createmode) | Use `createMode=Restore` to restore a database. |
| [Get Create or Update Database Status](/rest/api/sql/operations) | Returns the status during a restore operation. |

---

## Geo-restore

Geo-restore uses geo-replicated backups as the source. You can restore a database on any [logical server](logical-servers.md) in any Azure region from the most recent geo-replicated backups. You can request a geo-restore even if an outage has made the database or the entire region inaccessible.

> [!IMPORTANT]  
> - Geo-restore is available only for databases configured with geo-redundant or geo-zone redundant (GZRS) [backup storage](automated-backups-overview.md#backup-storage-redundancy). If you're not currently using geo-replicated backups for a database, you can change this by [configuring backup storage redundancy](automated-backups-change-settings.md#configure-backup-storage-redundancy).
> - You can perform geo-restore only on databases that reside in the same subscription.

Geo-restore is the default recovery option when your database is unavailable because of an incident in the hosting region. You can restore the database to a server in any other region.

Restoring from geo-redundant backups could potentially result in data loss in certain scenarios because Azure Geo-Redundant Storage (GRS) replicates data asynchronously to a secondary region. There is some latency involved in the replication process, but the exact latency can vary based on several factors, including the distance between the primary and secondary regions and the current network conditions. Typically, the replication latency for GRS is in the range of minutes, but it is not guaranteed to be within a specific time frame. It can take considerable time, depending on the size of each database. For more information, see [RTO and RPO](business-continuity-high-availability-disaster-recover-hadr-overview.md?view=azuresql-db&preserve-view=true#rto-and-rpo).

The following illustration shows a database restore from the last available backup in another region.

:::image type="content" source="media/recovery-using-backups/geo-restore-2.png" alt-text="Screenshot of Illustration of geo-restore." lightbox="media/recovery-using-backups/geo-restore-2.png":::

You can use geo-restore to restore a deleted database by using the Azure portal, the Azure CLI, Azure PowerShell, and the REST API.

### [Azure portal](#tab/azure-portal)

From the Azure portal, you create a new single database and select an available geo-restore backup. The newly created database contains the geo-restored backup data.

To geo-restore a single database from the Azure portal in the region and server of your choice, follow these steps:

1. Open the [**Create SQL Database**](https://portal.azure.com/#create/Microsoft.SQLDatabase) pane in the Azure portal. On the **Basics** tab, enter the required information.
1. Select **Additional settings**.
1. For **Use existing data**, select **Backup**.
1. Select a backup from the list of available geo-restore backups.

:::image type="content" source="media/recovery-using-backups/geo-restore-azure-sql-database-list-annotated.png" alt-text="Screenshot of the Azure portal that shows options to create a database." lightbox="media/recovery-using-backups/geo-restore-azure-sql-database-list-annotated.png":::

Complete the process of creating a database from the backup. When you create a database in Azure SQL Database, it contains the restored geo-restore backup.

### [Azure CLI](#tab/azure-cli)

To restore a database by using the Azure CLI, see [az sql db restore](/cli/azure/sql/db#az-sql-db-restore).

### [PowerShell](#tab/powershell)

To geo-restore a database by using PowerShell, use the following cmdlets:

| Cmdlet | Description |
| --- | --- |
| [Get-AzSqlDatabase](/powershell/module/az.sql/get-azsqldatabase) | Gets one or more databases. |
| [Get-AzSqlDatabaseGeoBackup](/powershell/module/az.sql/get-azsqldatabasegeobackup) | Gets a geo-redundant backup of a database. |
| [Restore-AzSqlDatabase](/powershell/module/az.sql/restore-azsqldatabase) | Use the `-FromGeoBackup` parameter to restore a geo-replicated database. |

For a PowerShell script that shows how to perform geo-restore for a single database, see [Use PowerShell to restore a single database to an earlier point in time](scripts/restore-database-powershell.md).

### [REST API](#tab/rest-api)

To restore a database by using the REST API:

| API | Description |
| --- | --- |
| [Databases - Create Or Update](/rest/api/sql/databases/create-or-update#createmode) | Use `createMode=Recovery` to restore a database. |
| [Get Create or Update Database Status](/rest/api/sql/operations) | Returns the status during a restore operation. |

---

### Geo-restore considerations

For more information on using geo-restore, see [Recovery using Geo-restore](recovery-using-backups.md#geo-restore).

> [!NOTE]  
> For detailed information about recover from an outage, see [disaster recovery guidance](disaster-recovery-guidance.md) and the [high availability and disaster recovery checklist](high-availability-disaster-recovery-checklist.md).

Geo-restore is the most basic disaster-recovery solution available in SQL Database. It relies on automatically created geo-replicated backups. For information on recovery times, see [RTO and RPO](business-continuity-high-availability-disaster-recover-hadr-overview.md?view=azuresql-db&preserve-view=true#rto-and-rpo). It doesn't guarantee that the target region will have the capacity to restore your databases after a regional outage, because a sharp increase of demand is likely. If your application uses relatively small databases and isn't critical to the business, geo-restore is an appropriate disaster-recovery solution.

For business-critical applications that require large databases and must ensure business continuity, use [failover groups](failover-group-sql-db.md). That feature offers a much lower RPO and RTO, and the capacity is always guaranteed.

For more information about business continuity choices, see [Overview of business continuity](business-continuity-high-availability-disaster-recover-hadr-overview.md).

> [!NOTE]  
> If you plan to use geo-restore as disaster-recovery solution, we recommend that you conduct periodic drills to verify application tolerance to any loss of recent data modifications, along with all operational aspects of the recovery procedure.


### Network security perimeter and geo-restore (preview)

> [!NOTE]  
> A [network security perimeter](network-security-perimeter.md) (preview) applies to Azure SQL Database only. Azure SQL Managed Instance isn't an onboarded resource, so this section doesn't apply to it. For the current list, see [Onboarded private link resources](/azure/private-link/network-security-perimeter-concepts#onboarded-private-link-resources).

When the source or target logical server is associated with a [network security perimeter](network-security-perimeter.md) (preview), the restore request is validated with the perimeter configuration. Geo-restore is a platform-managed operation and doesn't require a managed identity.

When you submit the request, the service checks outbound access for the source logical server and inbound access on the target logical server, and then either starts the restore or blocks it. Because the source region might be unavailable, the outbound check runs in the source region's paired region. The inbound check runs in the target logical server's region.

#### Supported configurations

Geo-restore works in both transition and enforced mode. Transition mode records traffic but doesn't block it, so a geo-restore can succeed before any rules exist. You should still configure the required rules before you switch to enforced mode.

In enforced mode, the service blocks a geo-restore that's missing a required rule. The rules you need depend on where each logical server is:

| Source logical server | Target logical server | Access rules required |
|---|---|---|
| In a perimeter | In the same perimeter | None. Resources in the same perimeter can always reach each other. |
| In a perimeter | In a different perimeter | Outbound rule for the source and inbound rule for the target. |
| In a perimeter | Not in a perimeter | Outbound rule for the source. |
| Not in a perimeter | In a perimeter | Inbound rule for the target. |
| Not in a perimeter | Not in a perimeter | None. |

#### Configure access rules for a geo-restore

1. Associate the logical servers that take part in the geo-restore with their perimeters. They start in transition mode by default.
1. If the source logical server is in a perimeter and the target logical server isn't in the same perimeter, add an outbound FQDN rule to the source logical server's perimeter profile that allows the target logical server's FQDN, for example `targetserver.database.windows.net`.
1. If the target logical server is in a perimeter and the source logical server isn't in the same perimeter, add an inbound rule to the target logical server's perimeter profile. Geo-restore traffic to the target originates in Azure SQL's management layer rather than at the source logical server, so allow the source logical server's subscription ID or the `SqlManagement` service tag.
1. Keep the logical servers in transition mode, start a test geo-restore, and confirm that it succeeds. Review the [network security perimeter diagnostic logs](/azure/private-link/network-security-perimeter-diagnostic-logs) to confirm that no unexpected denials were recorded.
1. Switch to enforced mode only after you confirm that the required rules are configured correctly.

#### Plan for a regional outage

Geo-restore is usually needed when a region is unavailable, so set up perimeter associations and access rules ahead of time, and include geo-restore in your disaster recovery drills.

> [!IMPORTANT]
> Don't plan on changing the source logical server's perimeter rules during an outage. A rule update made while the source region is unavailable can succeed in the perimeter without reaching Azure SQL, so the geo-restore is still evaluated against the earlier rules and can be blocked. Outbound rules name the target by FQDN, so decide which logical server you'll restore to, and add its rules, before you need them.

A geo-restore can also be affected if the region that hosts a perimeter or a key vault is unavailable. This condition matters if your database uses a [customer-managed TDE key](transparent-data-encryption-byok-overview.md), because the target logical server needs the key to restore the backup. To reduce this risk:

- When possible, associate the key vault with the same perimeter profile as the logical server.
- If the key vault and the logical server must be in separate perimeters, create those perimeters in different regions, so a single regional outage doesn't affect both.

## Restore database to another server

You can use the following methods to restore a database to another server:

- [Long-term backup restore](#long-term-backup-restore)
- [Geo-restore](#geo-restore)
- [Database copy](database-copy.md)
- [Active geo-replication](active-geo-replication-overview.md)

## Related content

- [Automated backups](automated-backups-overview.md)
- [Long-term retention](long-term-retention-overview.md)
- [Active geo-replication](active-geo-replication-overview.md)
- [Failover groups overview & best practices](failover-group-sql-db.md)
- [Modifiable configuration reference for Azure SQL Database](modifiable-configuration-reference.md)
