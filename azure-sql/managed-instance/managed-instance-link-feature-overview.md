---
title: Managed Instance link overview
titleSuffix: Azure SQL Managed Instance
description: This article describes the Managed Instance link, which you can use to replicate data continuously between SQL Server and Azure SQL Managed Instance for scenarios such as migrating to the cloud with minimal downtime, or disaster recovery.
author: danimir
ms.author: danil
ms.reviewer: vanto
ms.date: 12/07/2026
ms.service: azure-sql-managed-instance
ms.subservice: data-movement
ms.topic: concept-article
ai-usage: ai-assisted
---

# Overview of the Managed Instance link

[!INCLUDE[appliesto-sqlmi](../includes/appliesto-sqlmi.md)]

This article provides an overview of the Managed Instance link, which enables near real-time data replication between SQL Server and [Azure SQL Managed Instance](sql-managed-instance-paas-overview.md). The link provides hybrid flexibility and database mobility as it unlocks several scenarios, such as scaling read-only workloads, offloading analytics and reporting to Azure, and migrating to Azure. And, with SQL Server 2022 and later, the link enables online disaster recovery with fail back to SQL Server, as well as configuring the link from SQL Managed Instance to SQL Server. 

To get started, review [prepare your environment for the link](managed-instance-link-preparation.md). 

## Overview

The Managed Instance link uses [distributed availability groups](/sql/database-engine/availability-groups/windows/distributed-availability-groups) to extend your data estate in a safe and secure manner. It replicates databases in near real-time from SQL Server hosted anywhere to Azure SQL Managed Instance, or from Azure SQL Managed Instance to SQL Server 2022 or later hosted anywhere.

The link supports single node and multiple-node SQL Server instances with or without existing availability groups. Through the link, you can use benefits of Azure without migrating your entire SQL Server data estate to the cloud. 

The link feature currently offers the following functionality:

- **One-way replication from SQL Server versions 2016, 2017 and 2019**: Use the link feature to replicate data one way from SQL instance to Azure SQL Managed Instance. Although you can manually fail over to your managed instance if there's a disaster, doing so breaks the link, and failing back isn't supported. 
- **Disaster recovery (SQL Server 2022 and SQL Server 2025)**: Use the link feature to replicate data between SQL Server 2022 or SQL Server 2025 and SQL Managed Instance, manually fail over to your secondary during a disaster, and fail back to your primary after you mitigate the disaster. Either SQL Server or SQL Managed Instance can be the initial primary. 

You can keep running the link for as long as you need it, for months and even years at a time. And for your modernization journey, if or when you're ready to migrate to Azure, the link enables a considerably improved migration experience. Migration through the link offers minimal downtime compared to all other available migrations options, providing a true online migration to your SQL Managed Instance.

You can use databases that are replicated through the link between SQL Server and Azure SQL Managed Instance for several scenarios, such as:

- Disaster recovery
- Using Azure services without migrating to the cloud
- Offloading read-only workloads to Azure
- Migrating to Azure
- Copying data on-premises

:::image type="content" source="./media/managed-instance-link-feature-overview/mi-link-main-scenario.svg" alt-text="Diagram that illustrates the main Managed Instance link scenario." :::

## Link modes

The Managed Instance link supports two modes. The mode determines whether a link replicates one database or all databases in an existing SQL Server Always On availability group.

| Link mode | Replication scope | SQL Server availability | Configuration guide |
| --- | --- | --- | --- |
| **Single-database** | One database per link. To replicate multiple databases, create a separate link for each database. The SQL Server availability group used by each link contains one database. | SQL Server 2016 and later with the [required servicing update](#version-supportability). | Configure the link with [SSMS](managed-instance-link-configure-how-to-ssms.md) or [scripts](managed-instance-link-configure-how-to-scripts.md). |
| **Multiple-database** | All databases in an existing SQL Server Always On availability group through one link. You don't need to split the existing availability group into single-database availability groups. | SQL Server 2022 and later with the [required service update](managed-instance-link-extend-availability-group.md#supportability). | [Extend an Always On availability group to Azure SQL Managed Instance](managed-instance-link-extend-availability-group.md). |

Multiple-database mode requires specific SQL Server cumulative updates, supported editions, and opt-in on every SQL Server replica in the Always On availability group. For these requirements, see [Multiple-database link supportability](managed-instance-link-extend-availability-group.md#supportability).

In either link mode, one-way replication supports matching engine versions or replication from a lower to a higher engine version, never from a higher to a lower engine version. For SQL Managed Instance, the update policy determines the applicable engine version. Two-way replication, including role reversal and failback, requires matching engine versions.

For example, SQL Managed Instance with the SQL Server 2022 update policy can replicate to SQL Server 2022 or SQL Server 2025. However, failback is supported only with SQL Server 2022. For supported combinations and destination database access restrictions, see [One-way replication](managed-instance-link-configure-how-to-ssms.md#one-way-replication) and [Two-way replication](managed-instance-link-configure-how-to-ssms.md#two-way-replication).

Links in single-database link mode and multiple-database link mode can't coexist on the same SQL Server instance. You can't change a link's mode in place. To switch modes, remove all existing links, [change the mode on every SQL Server replica](managed-instance-link-extend-availability-group.md#enable-multiple-database-link-mode), and then recreate the links.

<a id="prerequisites"></a>

## Version supportability

Both the General Purpose and Business Critical service tiers of Azure SQL Managed Instance support the Managed Instance link. The link feature works with the Enterprise, Developer, and Standard editions of SQL Server.  

One-way replication from SQL Server to Azure SQL Managed Instance is generally available for every supported SQL Server version. Disaster recovery with two-way replication and failback is supported starting with SQL Server 2022, and is based on the [update policy](update-policy.md) your SQL managed instance is configured with. [Multiple-database](managed-instance-link-extend-availability-group.md) link mode is available starting with SQL Server 2022 with the required cumulative update installed.

The following table lists the functionality of the link feature and the minimum supported SQL Server versions:

| Initial primary version | Operating system (OS) | Disaster recovery options | Minimum required servicing update |
| --- | --- | --- | --- |
| Azure SQL Managed Instance | [Windows Server](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2022#operating-system-support) and [Linux](/sql/linux/sql-server-linux-setup#supported-platforms) for the secondary SQL Server instance replica | One-way replication to a matching or higher engine version. [Two-way replication](#disaster-recovery) requires matching engine versions. | Configuring a link *from* Azure SQL Managed Instance to SQL Server supports:<br /><br />Two-way replication: SQL Server 2022 or 2025 with SQL MI using the matching SQL Server 2022 or 2025 update policy, respectively.<br /><br />One-way replication:<br />- SQL MI with the [SQL Server 2022 update policy](update-policy.md#sql-server-2022-update-policy) to SQL Server 2022 or 2025.<sup>1</sup><br />- SQL MI with the [SQL Server 2025 update policy](update-policy.md#sql-server-2025-update-policy) to SQL Server 2025. |
| SQL Server 2025 (17.x) | [Windows Server](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2025#operating-system-support) and [Linux](/sql/linux/sql-server-linux-setup#supported-platforms) | [Two-way replication](#disaster-recovery) with the SQL Server 2025 update policy. | [SQL Server 2025 RTM (17.0.1000.7)](/sql/sql-server/sql-server-2025-release-notes).<br /><br />[SQL Server 2025 CU11 (17.0.5065.9)](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5129223-cu11): Support for multiple-database link mode. |
| SQL Server 2022 (16.x) | [Windows Server](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2022#operating-system-support) and [Linux](/sql/linux/sql-server-linux-setup#supported-platforms) | [Two-way replication](#disaster-recovery) with the SQL Server 2022 update policy. | [SQL Server 2022 RTM (16.0.1000.6)](/sql/sql-server/sql-server-2022-release-notes): Creating a link *from* SQL Server 2022 to SQL MI.<br /><br />[SQL Server 2022 CU10 (16.0.4095.4)](/troubleshoot/sql/releases/sqlserver-2022/cumulativeupdate10): Creating a link *from* SQL MI to SQL Server 2022.<sup>2</sup><br /><br />[SQL Server 2022 CU13 (16.0.4125.3)](/troubleshoot/sql/releases/sqlserver-2022/cumulativeupdate13): Failing over the link using [Transact-SQL](managed-instance-link-failover-how-to.md?tabs=tsql#fail-over-a-database).<br /><br />[SQL Server 2022 CU28 (16.0.4325.4)](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5125472-cu28): Support for multiple-database link mode. |
| SQL Server 2019 (15.x) | [Windows Server](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2019#operating-system-support) and [Linux](/sql/linux/sql-server-linux-setup#supported-platforms) | From SQL Server to SQL MI only | [SQL Server 2019 CU20 (15.0.4312.2)](https://support.microsoft.com/topic/kb5024276-cumulative-update-20-for-sql-server-2019-4b282be9-b559-46ac-9b6a-badbd44785d2). |
| SQL Server 2017 (14.x) | [Windows Server](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server#operating-system-support-for-sql-server-2017) and [Linux](/sql/linux/sql-server-linux-setup#supported-platforms) | From SQL Server to SQL MI only | [SQL Server 2017 CU31 (14.0.3456.2)](/troubleshoot/sql/releases/sqlserver-2017/cumulativeupdate31) and the matching [SQL Server 2017 Azure Connect pack (14.0.3490.10)](/troubleshoot/sql/releases/sqlserver-2017/azureconnect). |
| SQL Server 2016 (13.x) | [Windows Server only](/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server#operating-system-support-for-sql-server-2017) | From SQL Server to SQL MI only | [SQL Server 2016 SP3 (13.0.6300.2)](/troubleshoot/sql/releases/sqlserver-2016/build-versions#sql-server-2016-service-pack-3-sp3-cumulative-update-cu-builds) and the matching [SQL Server 2016 Azure Connect pack (13.0.7000.253)](/troubleshoot/sql/releases/sqlserver-2016/build-versions#sql-server-2016-service-pack-3-sp3-azure-connect-pack-builds). |
| SQL Server 2014 (12.x) and earlier | N/A | N/A | Not supported. |

<sup>1</sup> When replicating from SQL MI with the SQL Server 2022 update policy to SQL Server 2025, the destination database remains inaccessible while the link is active. It becomes available after cutover, so read-only access isn't available during replication. This restriction doesn't apply when replicating from SQL MI with the SQL Server 2022 update policy to SQL Server 2022.

<sup>2</sup> While creating a link with SQL Server 2022 as the initial primary is supported starting with the RTM version of SQL Server 2022, creating a link with Azure SQL Managed Instance as the initial primary is supported only starting with SQL Server 2022 CU10. If you create the link from a SQL Managed Instance initial primary, downgrading SQL Server below CU10 isn't supported while the link is active as it can cause issues after failing over in either direction.

Multiple-database link mode requires Enterprise or Developer edition and must be enabled on every SQL Server replica. The cumulative update requirements in the SQL Server rows apply regardless of which instance is the initial primary. For complete requirements, see [Multiple-database link supportability](managed-instance-link-extend-availability-group.md#supportability).

SQL Server versions prior to SQL Server 2016 (SQL Server 2008 - 2014) aren't supported because the link feature relies on distributed availability group technology, which was introduced in SQL Server 2016. 

In addition to the supported SQL Server version, you need:

- Network connectivity between your SQL Server instance and your managed instance. If SQL Server is running on-premises, use a VPN link or Azure ExpressRoute. If SQL Server is running on an Azure virtual machine (VM), either deploy your VM to the same virtual network as your managed instance or use virtual network peering to connect the two separate subnets. 
- An Azure SQL Managed Instance deployment, provisioned to any service tier.

You also need the following tools:

| Tool | Notes  | 
| --- | --- |
| The latest [SSMS](/ssms/install/install) | SQL Server Management Studio (SSMS) is the easiest way to use the Managed Instance link since it provides wizards that automate link setup. |
| The latest [Az.SQL](https://www.powershellgallery.com/packages/Az.Sql) or [Azure CLI](/cli/azure/install-azure-cli) | For link setup via scripts. |

> [!NOTE]
> The Managed Instance link feature is available in all global Azure regions and national or government clouds.

## How the link works

The link feature for SQL Managed Instance works by creating a distributed availability group between SQL Server and Azure SQL Managed Instance. The solution supports single-node systems with or without existing availability groups, or multiple node systems with existing availability groups.  

:::image type="content" source="./media/managed-instance-link-feature-overview/mi-link-distributed-availability-group.svg" alt-text="Diagram showing how the link feature for SQL Managed Instance works using distributed availability group technology.":::

A private connection such as a VPN or Azure ExpressRoute connects an on-premises network and Azure. If you host SQL Server on an Azure VM, the internal Azure backbone can connect the VM and SQL managed instance, such as with virtual network peering. The two systems establish trust using certificate-based authentication, where SQL Server and SQL Managed Instance exchange public keys of their respective certificates.

Azure SQL Managed Instance supports multiple links from the same or different SQL Server sources. Database capacity is shared across all links and any other databases on the managed instance. General Purpose and Business Critical support up to 100 databases per instance, and [Next-gen General Purpose](service-tiers-next-gen-general-purpose-use.md) supports up to 500. Existing databases reduce the capacity available for linked databases. For details, see [Resource limits](resource-limits.md).

In single-database mode, each link replicates one database. In multiple-database mode, one link can replicate multiple databases, and every replicated database counts toward the same instance-wide database limit. Creating more links doesn't increase that limit. For example, a managed instance with a 100-database limit and 10 existing databases has capacity for 90 more databases, whether you replicate them through one multiple-database link or separate single-database links from appropriately configured SQL Server instances.

A single SQL Server instance can create multiple parallel links with several managed instances, even in different Azure regions. All links on that SQL Server instance must use the same link mode.

## Use the link

To help you set up the initial environment, see the guide to prepare your SQL Server environment to use the link feature with SQL Managed Instance:

- Prepare environment for the link for [SQL Server 2019 and later](managed-instance-link-preparation.md), or for [SQL Server 2016](managed-instance-link-preparation-wsfc.md)
- Automate preparing your environment for the Managed Instance link by using a downloadable script. For more information, see the [Automating link setup blog](https://techcommunity.microsoft.com/t5/modernization-best-practices-and/automating-the-setup-of-azure-sql-managed-instance-link/ba-p/3696961). 

After you meet the initial environment requirements, create the link by using the automated wizard in SQL Server Management Studio (SSMS), or set up the link manually using scripts: 

- [Configure link with SSMS](managed-instance-link-configure-how-to-ssms.md)
- [Configure link with scripts](managed-instance-link-configure-how-to-scripts.md)

After you create the link, follow best practices to maintain the link:

- [Best practices to maintain the link](managed-instance-link-best-practices.md)

## Extend an Always On availability group to Azure

Use [multiple-database link mode](#link-modes) to extend an existing SQL Server Always On availability group to Azure SQL Managed Instance. For requirements and setup, see [Extend an Always On availability group to Azure SQL Managed Instance](managed-instance-link-extend-availability-group.md).

## Disaster recovery

The Managed Instance link enables [disaster recovery](managed-instance-link-disaster-recovery.md), where, in the event of a disaster, you can manually fail over your workload from your primary to your secondary. To get started, review [Disaster recovery with Managed Instance link](managed-instance-link-disaster-recovery.md). 

With SQL Server 2016 to SQL Server 2019, the primary is always SQL Server and failover to the secondary SQL managed instance is one-directional. Failing back to SQL Server isn't supported. However, you can recover your data to SQL Server by using data movement options such as [transactional replication](replication-transactional-overview.md) or [exporting a bacpac](../database/database-export.md). 

Online disaster recovery requires matching engine versions: SQL Server 2022 with SQL MI configured with the SQL Server **2022** [update policy](update-policy.md), or SQL Server 2025 with SQL MI configured with the SQL Server **2025** update policy. Either instance can be the initial primary. You can manually fail over to the secondary and fail back after you mitigate the disaster. Replication flows from the current primary to the secondary, not simultaneously in both directions. Both single-database and multiple-database link modes support this scenario.

When failing back to SQL Server, you can choose to fail back: 
-  _online_ by using the Managed Instance link directly. 
-  _offline_ by taking a backup of your database from SQL Managed Instance and [restoring it to your SQL Server instance](restore-database-to-sql-server.md). 

:::image type="content" source="media/managed-instance-link-feature-overview/disaster-recovery-scenario.png" alt-text="Diagram showing the disaster recovery scenario.":::

## Use Azure services

Use the link feature to take advantage of Azure services by using SQL Server data without migrating it to the cloud. Examples include reporting, analytics, backups, machine learning, and other jobs that send data to Azure. 

## Offload workloads to Azure

You can also use the link feature to offload workloads to Azure. For example, an application could use SQL Server for read/write workloads, while it offloads read-only workloads to SQL Managed Instance deployments in any Azure region worldwide. After the link is established, the primary database on SQL Server is read/write accessible, while replicated data to your SQL managed instance in Azure is read-only accessible. This arrangement allows for various scenarios where replicated databases on your SQL managed instance can be used for read scale-out and offloading read-only workloads to Azure. Your SQL managed instance, in parallel, can also host independent read/write databases, which also allows copying the replicated database to another read/write database on the same SQL managed instance for further data processing.

To offload your workload to your SQL managed instance, connect your application to the replicated database and direct read-only queries to it. You can connect by using one of the following endpoints:

- The [VNet-local endpoint](/azure/azure-sql/managed-instance/connectivity-architecture-overview#vnet-local-endpoint), which is accessible from within the virtual network that hosts your SQL managed instance or from peered networks. This is the recommended approach when your application runs in Azure or connects through a VPN or ExpressRoute.
- The [public endpoint](/azure/azure-sql/managed-instance/connectivity-architecture-overview#public-endpoint), which is accessible over the internet. Use this approach when your application needs to connect from outside the virtual network and peering or private endpoints aren't available. The public endpoint carries client traffic only and can't be used for the link's data replication, which always uses the VNet-local endpoint.

The link allows for consolidation and deconsolidation of workloads in Azure. For example, you can replicate databases from multiple SQL Server instances to a single SQL Managed Instance deployment in Azure (consolidation), or you can replicate databases from a single SQL Server instance to multiple managed instances in any Azure region worldwide (deconsolidation). The latter option provides you with an efficient way to quickly bring your workloads closer to your customers in any region worldwide, which you can use as read-only replicas.

## Migrate to Azure

The link feature also facilitates migrating from SQL Server to SQL Managed Instance, which enables: 

- The most performant, minimal downtime migration, compared to all other solutions available today.
- True online migration to SQL Managed Instance in any service tier. 

The link feature enables minimal-downtime migration, so you can migrate to your managed instance while keeping your primary workload online, and then perform a short cutover. Although other solutions, such as log shipping with Log Replay Service (LRS), support online migrations to the *General Purpose* service tier, the link feature is the only solution that allows true online migrations to the *Business Critical* service tier. For an in-depth migration comparison between the link and LRS, see [Compare the Managed Instance link to LRS](log-replay-service-compare-mi-link.md). To migrate with the link, follow [Migrate with the link](managed-instance-link-migrate.md).

> [!NOTE]
> The Managed Instance link offers a minimal-downtime migration solution for Azure SQL Managed Instance with near real-time replication. For how-to instructions, see [Migrate with the link](managed-instance-link-migrate.md).

## Copy data on-premises

With SQL Server 2022 and later, you can establish a link from SQL Managed Instance to SQL Server for scenarios such as copying databases outside Azure, testing business continuity plans, and meeting compliance requirements. For example, SQL MI configured with the SQL Server **2022** [update policy](update-policy.md) can replicate to SQL Server 2022 or SQL Server 2025, and SQL MI configured with the SQL Server **2025** update policy can replicate to SQL Server 2025. The destination SQL Server engine version must match or be higher than the engine version determined by your SQL MI update policy.

For SQL MI with the SQL Server 2022 update policy replicating to SQL Server 2025, a restriction applies: the destination database remains inaccessible while the link is active. It becomes available after cutover, so read-only access isn't available during replication. This restriction doesn't apply when replicating from SQL MI with the SQL Server 2022 update policy to SQL Server 2022.

Follow the link creation instructions for [SSMS](managed-instance-link-configure-how-to-ssms.md) or [scripts](managed-instance-link-configure-how-to-scripts.md), choosing SQL Managed Instance as the initial primary and SQL Server as the secondary replica.

## Automated backups

After you configure a link with Azure SQL Managed Instance, databases on the SQL managed instance are automatically backed up to Azure storage whether or not SQL Managed Instance is primary. Automated backups with the link take full and transaction log backups, but not differential backups, which can lead to longer restore times. 

You can reduce your on-premises management and operation costs while enjoying the reliability of Azure backups for your replicated databases. You can then perform a [point-in-time restore](point-in-time-restore.md) of your replicated database to any SQL Managed Instance deployment in the same region, as with any other [automated backup](automated-backups-overview.md). 

## License-free passive DR replica

You can save on vCore licensing costs if you activate the [hybrid failover benefit](business-continuity-high-availability-disaster-recover-hadr-overview.md#license-free-dr-replicas) for secondary passive disaster recovery only managed instances that don't have any workloads.

To get started, review [License-free passive replica](managed-instance-link-disaster-recovery.md#license-free-passive-dr-replica). 

### Cost benefit

If you designate a managed instance replica for disaster recovery only, Microsoft doesn't charge you SQL Server licensing costs for the vCores that the secondary instance uses. The instance is billed at an hour granularity, and you might still be charged licensing costs for a full hour if you update the licensing benefit during the hour. 

The benefit works differently for the pay-as-you-go billing model and the [Azure Hybrid Benefit](../azure-hybrid-benefit.md). For a pay-as-you-go billing model, the vCores are discounted on your invoice. If you use the Azure Hybrid Benefit for the passive replica, the number of vCores that the secondary replica uses are returned to your pool of licenses.

For example, as a pay-as-you-go customer, if you have 16 vCores assigned to the secondary instance, a discount for 16 vCores appears on your invoice if you designate your secondary instance for hybrid failover.

In another example, if you have 16 Azure Hybrid Benefit licenses and your secondary SQL managed instance uses 8 vCores, after you designate the secondary instance for hybrid failover, 8 vCores are returned to your license pool for you to use with other Azure SQL deployments.

For precise terms and conditions of the Hybrid failover rights benefit, see the SQL Server licensing terms online in the [SQL Server – Fail-over Rights](https://www.microsoft.com/licensing/terms/productoffering/SQLServer/EAEAS) section.

## Limitations

Consider the following limitations when you're using the link.

Version supportability limitations include:

- You can't use Windows 10 or Windows 11 to host your SQL Server instance because you can't enable the Always On availability group feature required for the link when SQL Server is hosted on these operating systems. You must host SQL Server instances on Windows Server 2012 or later, or a supported Linux operating system.
- The link feature doesn't support SQL Server versions 2008 to 2014, because the SQL engine of these releases doesn't have built-in support for distributed availability groups required for the link. Upgrade to a newer version of SQL Server to use the link.
- You can't replicate data or fail over from SQL Managed Instance with the **Always-up-to-date** update policy to SQL Server 2022 or SQL Server 2025. To replicate from SQL Managed Instance to SQL Server, use a supported SQL Server **2022** or SQL Server **2025** [update policy](update-policy.md), and a destination SQL Server engine version that matches or is higher.
- After failover from SQL Server to SQL Managed Instance with a higher engine version, including instances with the **Always-up-to-date** update policy, you can't replicate data or fail back to the original SQL Server instance.

Data replication limitations include:

- You can replicate only user databases. Replication of system databases isn't supported.
- The solution doesn't replicate server-level objects, agent jobs, or user logins from SQL Server to SQL Managed Instance.
- For SQL Server versions 2016, 2017 and 2019, replication of user databases from SQL Server instances to SQL Managed Instance deployments is one way. You can't replicate user databases from SQL Managed Instance deployments back to SQL Server instances via the link. Two-way replication with failback to a SQL Server instance is available only for SQL Server 2022 or SQL Server 2025 when SQL Managed Instance is configured with the corresponding [update policy](update-policy.md).
- Configuring a link from SQL Managed Instance to SQL Server is unsupported for SQL Managed Instance databases that are already linked.

Configuration limitations include: 

- Single-database and multiple-database links can't coexist on the same SQL Server instance. All links on that instance must use the same link mode.
- If you host multiple SQL Server instances on the same server, each instance requires a separate database mirroring endpoint with a dedicated port. Use port 5022 for the default instance and a different port for each named instance.
- In single-database link mode, each link replicates one database. You can replicate multiple databases by establishing separate single-database links. To replicate all databases in an existing availability group through one link, use [multiple-database link mode](managed-instance-link-extend-availability-group.md). The required cumulative updates and opt-in are mandatory on every SQL Server replica; see [Supportability for extending an Always On availability group](managed-instance-link-extend-availability-group.md#supportability).
- Single-database link mode requires an availability group containing only one database. This restriction doesn't apply to multiple-database link mode, which replicates all databases in the existing group. Don't remove databases from your availability group to use multiple-database mode; follow [Extend an Always On availability group to Azure SQL Managed Instance](managed-instance-link-extend-availability-group.md).
- A single General Purpose or Business Critical SQL Managed Instance supports up to 100 links, and a single Next-gen General Purpose SQL Managed Instance supports up to 500 links, from the same, or from multiple SQL Server sources.
- A Managed Instance link can replicate a database of any size if it fits into the chosen storage size of the target SQL Managed Instance deployment.
- Managed Instance link authentication between SQL Server and SQL Managed Instance is certificate-based and available only through an exchange of certificates. You can't use Windows authentication to establish the link between the SQL Server instance and the SQL managed instance. However, Windows authentication used between local SQL Server replicas in an Always On availability group can coexist with certificate-based authentication between SQL Server and SQL Managed Instance.
- You can establish a link with only a [VNet-local endpoint](connectivity-architecture-overview.md#vnet-local-endpoint) to SQL Managed Instance. 
- You can't use public endpoint or private endpoints to establish the link with the managed instance.
- You can't replicate databases with multiple log files, because SQL Managed Instance doesn't support multiple log files.

Feature limitations include:

- You can't use [failover groups](failover-group-sql-mi.md) with instances that use the link feature. You can't establish a link on a SQL managed instance that's part of a failover group, and conversely, you can't configure a failover group on an instance that has a link established.
- The [stop and start feature](instance-stop-start-how-to.md) isn't supported with multiple-database mode links. This restriction applies to all SQL Managed Instance service tiers, including instances that use the [Azure SQL Managed Instance free offer](free-offer.md). It doesn't apply to single-database mode links.
- If you're using Change Data Capture (CDC), log shipping, or a service broker with databases that are replicated on the SQL Server instance, when the database is migrated to a SQL Managed Instance deployment, during a failover to Azure, clients need to connect by using the instance name of the current global primary replica. You need to manually reconfigure these settings. 
- If you're using [transactional replication](/sql/relational-databases/replication/transactional/transactional-replication) on a database with an established link, consider the following: 
   - The linked database on the secondary replica can't be a Publisher in a transactional replication topology.
   - If you're migrating a database that is configured as a Publisher in a transactional replication topology by using the link, you must reconfigure the database as a Publisher on the target instance after the migration is complete.
- If you're using distributed transactions with a database that's replicated from the SQL Server instance and, in a migration scenario, on the cutover to the cloud, Distributed Transaction Coordinator capabilities won't be transferred. It's not possible for the migrated database to get involved in distributed transactions with the SQL Server instance, because the SQL Managed Instance deployment doesn't support distributed transactions with SQL Server at this time. For reference, SQL Managed Instance today supports distributed transactions only between other managed instances. For more information, see [Distributed transactions across cloud databases](../database/elastic-transactions-overview.md#transactions-for-sql-managed-instance).
- If you're using Transparent Data Encryption (TDE) to encrypt SQL Server databases, you need to export the database encryption key from SQL Server and upload it to Azure Key Vault, and you need to also configure the BYOK TDE option on SQL Managed Instance before creating the link.
- If [Service Broker](/sql/database-engine/configure-windows/sql-server-service-broker) is disabled on a source SQL Server database, the disabled setting is preserved when you migrate that database to Azure SQL Managed Instance. You can't enable Service Broker yourself on the migrated database. Contact Microsoft Support to enable it on that database. This is a per-database setting, so other databases on the managed instance aren't affected.
- You can't link SQL Managed Instance databases that are encrypted with service-managed TDE keys to SQL Server. You can link an encrypted database to SQL Server only if you encrypted it with a customer-managed key and the destination server has access to the same key that's used to encrypt the database. For more information, see [Set up SQL Server TDE with Azure Key Vault](/sql/relational-databases/security/encryption/setup-steps-for-extensible-key-management-using-the-azure-key-vault). 
- You can't establish a link between SQL Server and SQL Managed Instance if the functionality that you use on the SQL Server instance isn't supported on the SQL managed instance. For example: 
    - You can't replicate databases with file tables and file streams, because SQL Managed Instance doesn't support file tables or file streams.
    - You can replicate databases that use In-Memory OLTP only to SQL Managed Instance in the *Business Critical* service tier, because the *General Purpose* service tier doesn't support In-Memory OLTP. SQL Managed Instance doesn't support databases with multiple In-Memory OLTP files and you can't replicate them.

Trying to add an unsupported functionality to a replicated database in: 
   - SQL Server 2017, 2019 and 2022 fails with an error. 
   - SQL Server 2016 results in breaking the link, which you then need to delete and recreate.

For the full list of differences between SQL Server and SQL Managed Instance, see [T-SQL differences between SQL Server and Azure SQL Managed Instance](./transact-sql-tsql-differences-sql-server.md).

## Related content

To use the link: 
- [Prepare environment for the Managed Instance link](./managed-instance-link-preparation.md)
- [Configure link between SQL Server and SQL Managed instance with SSMS](managed-instance-link-configure-how-to-ssms.md)
- [Configure link between SQL Server and SQL Managed instance with scripts](managed-instance-link-configure-how-to-scripts.md)
- [Fail over the link](managed-instance-link-failover-how-to.md)
- [Migrate with the link](managed-instance-link-migrate.md)
- [Best practices for maintaining the link](managed-instance-link-best-practices.md)
- [Troubleshoot issues with the link](managed-instance-link-troubleshoot-how-to.md)

To learn more about the link: 
- [Disaster recovery with Managed Instance link](managed-instance-link-disaster-recovery.md)

For other replication and migration scenarios, consider:

- [Transactional replication with SQL Managed Instance](replication-transactional-overview.md)
- [Log Replay Service (LRS)](log-replay-service-overview.md)
- [Modifiable configuration reference for Azure SQL Managed Instance](modifiable-configuration-reference.md)
