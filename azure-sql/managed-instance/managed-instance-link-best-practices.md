---
title: Managed Instance link best practices
titleSuffix: Azure SQL Managed Instance
description: Learn about best practices when using the link feature for Azure SQL Managed Instance.
author: danimir
ms.author: danil
ms.reviewer: vanto
ms.date: 12/09/2026
ms.service: azure-sql-managed-instance
ms.subservice: data-movement
ms.topic: how-to
ai-usage: ai-assisted
---
# Managed Instance link best practices - Azure SQL Managed Instance
[!INCLUDE[appliesto-sqlmi](../includes/appliesto-sqlmi.md)]

This article outlines best practices for using the [Managed Instance link](managed-instance-link-feature-overview.md) to replicate data between [Azure SQL Managed Instance](sql-managed-instance-paas-overview.md) and your SQL Server instances hosted anywhere. The link provides near real-time data replication between the linked replicas.

## Add startup trace flags

Enable [trace flags](/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql) `-T1800` and `-T9567` as startup parameters on SQL Server to optimize data replication performance and enable data compression for the Managed Instance link. See [Enable startup trace flags](managed-instance-link-preparation.md#enable-startup-trace-flags) to learn more.

## Take log backups regularly

Before creating links, especially for large databases or many databases in multiple-database link mode, use [trace flag 12381 on supported SQL Server builds](managed-instance-link-troubleshoot-how-to.md#prevent-premature-log-truncation-with-trace-flag-12381) to prevent premature log truncation during seeding. Log backups can continue while the flag is enabled, but retained log records aren't made reusable. Monitor log usage, growth rate, and free disk space, and disable the flag as soon as seeding finishes for all links being created. Seeding errors 1408 or 1412 in the SQL Managed Instance error log can indicate premature log truncation. Review the linked troubleshooting guidance before recreating the link.

When SQL Server is primary, you can continue transaction log backups during seeding if trace flag 12381 is enabled on a supported build. If you pause log backups to prevent premature truncation, resume them after initial seeding finishes. If you haven't started log backups, take the first one after initial seeding finishes. After seeding completes for all links being created, disable the flag if you enabled it and take **SQL Server transaction log backups regularly** while SQL Server remains primary.

The link feature replicates data by using the [distributed availability groups](/sql/database-engine/availability-groups/windows/distributed-availability-groups) technology based on Always On availability groups. Distributed availability group data replication is based on replicating transaction log records. The primary SQL Server instance can't truncate any transaction log records from the database until they're replicated to the database on the secondary replica. If network connection issues cause transaction log record replication to be slow or blocked, the log file keeps growing on the primary instance. The intensity of workload and the network speed determine the growth speed. If a network connection outage is prolonged and the workload on primary instance is heavy, the log file can take all available storage space.

Regular transaction log backups allow inactive log records to become reusable when nothing else prevents truncation. They don't release records retained by trace flag 12381, replication, or an active transaction, and they don't shrink the physical log file. When SQL Managed Instance is primary, [transaction log backups are taken automatically](automated-backups-overview.md), but you still need to monitor log usage and replication health. Automatic backups don't release log records retained for replication to an unavailable secondary SQL Server instance. See [Prevent transaction log buildup when the secondary is unavailable](#prevent-transaction-log-buildup-when-the-secondary-is-unavailable). Schedule regular SQL Server log backups based on your workload and monitor log usage and free disk space.

You can use a Transact-SQL (T-SQL) script to back up the log file, such as the sample provided in this section. Replace the placeholders in the sample script with name of your database, name and path of the backup file, and the description.

To back up your transaction log, use the following sample Transact-SQL (T-SQL) script on SQL Server: 

```sql
-- Execute on SQL Server
-- Take log backup
BACKUP LOG [<DatabaseName>]
TO DISK = N'<DiskPathandFileName>'
WITH NOFORMAT, NOINIT,
NAME = N'<Description>', SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 1
```

Use the following Transact-SQL (T-SQL) command to check the log spaced used by your database on SQL Server: 

```sql
-- Execute on SQL Server
DBCC SQLPERF(LOGSPACE); 
```

The query output looks like the following example for sample database `tpcc`:

:::image type="content" source="./media/managed-instance-link-best-practices/database-log-file-size.png" alt-text="Screenshot with results of the command showing log file size and space used.":::

In this example, the database has used 76% of the available log, with an absolute log file size of approximately 27 GB (27,971 MB). The thresholds for action vary based on your workload. In the previous example, the transaction log size and the percentage of use of the log typically indicates that you should take a transaction log backup to truncate the log file and free up some space, or, you should take more frequent log backups. It could also be an indication that the transaction log truncation is being blocked by open transactions. For more on troubleshooting a transaction log in SQL Server, see [Troubleshoot a Full Transaction Log (SQL Server Error 9002)](/sql/relational-databases/logs/troubleshoot-a-full-transaction-log-sql-server-error-9002). For more on troubleshooting a transaction log in Azure SQL Managed Instance, see [Troubleshoot transaction log errors with Azure SQL Managed Instance](../managed-instance/troubleshoot-transaction-log-errors-issues.md?view=azuresql-mi&preserve-view=true).


> [!NOTE]
> When participating in a link, SQL Managed Instance takes automated full and transaction log backups whether or not it's the primary replica. Differential backups aren't taken, which can lead to longer restore times. 

## Match performance capacity between replicas

When you use the link feature, match the performance capacity between SQL Server and SQL Managed Instance. This matching helps you avoid performance problems if the secondary replica can't keep up with replication from the primary replica, or after failover. Performance capacity includes CPU cores (or vCores in Azure), memory, and I/O throughput.  

You can monitor the performance of replication by checking the redo queue size on the secondary replica. The redo queue size shows the number of log records that are waiting to be redone on the secondary replica. A consistently high redo queue size shows that the secondary replica can't keep up with the primary replica. You can check the redo queue size in the following ways:
 
- The `redo_queue_size` value in the [sys.dm_hadr_database_replica_states](/sql/relational-databases/system-dynamic-management-views/sys-dm-hadr-database-replica-states-transact-sql) dynamic management view on the primary replica. 
- The `InstanceRedoLagReplicationSeconds` value in [Get-AzSqlInstanceLink](/powershell/module/az.sql/get-azsqlinstancelink) on the primary replica. 

If the redo queue size is consistently high, consider increasing resources on the secondary replica.

## Monitor replication lag

Monitoring replication lag helps you determine the speed of which the secondary replica synchronizes with the primary replica. A large discrepancy indicates that the secondary replica is having trouble keeping up with the primary replica. This condition is typically caused by slow network throughput in the link between the two instances, mismatched resource allocation between the two replicas, or by an excessively high workload on the primary replica.

Monitoring replication lag is especially important when performing a planned failover, which requires the secondary replica to be fully synchronized with the primary replica before the failover can be executed. If replication lag is high, the failover might take longer to complete. In some cases, it might even fail.

Use the following T-SQL query on both SQL Server and SQL Managed Instance to monitor replication lag between the replicas:

```sql
-- Execute on SQL Server and SQL Managed Instance 
USE master
DECLARE @link_name varchar(max) = '<DAGname>'
SELECT
   ag.name [Link name], 
   ars1.role_desc [Link role],
   ars2.connected_state_desc [Link connected state],
   ars2.synchronization_health_desc [Link sync health],
   drs.secondary_lag_seconds [Link replication latency (seconds)]
FROM
   sys.availability_groups ag 
   JOIN sys.dm_hadr_availability_replica_states ars1
   ON ag.group_id = ars1.group_id
   JOIN sys.dm_hadr_availability_replica_states ars2
   ON ag.group_id = ars2.group_id
   JOIN sys.dm_hadr_database_replica_states drs
   ON ars2.replica_id = drs.replica_id
WHERE 
   ag.is_distributed = 1 AND ag.name = @link_name AND ars1.is_local = 1 AND ars2.is_local = 0
GO
```

## Rotate endpoint certificates

The Managed Instance link uses certificates to authenticate connections between the database mirroring endpoints on SQL Server and SQL Managed Instance. Rotate the SQL Server endpoint certificate before it expires. SQL Managed Instance automatically manages and rotates its endpoint certificate.

### SQL Server

The certificate that you use to secure the database mirroring endpoint on SQL Server can expire. If the certificate expires, it can lead to link degradation. To prevent this problem, *rotate the certificate* before it expires.

Use the following Transact-SQL (T-SQL) command to check the expiration date of the current certificate: 

```sql
-- Run on SQL Server
USE MASTER
GO
SELECT * FROM sys.certificates WHERE pvt_key_encryption_type = 'MK' 
```

If your certificate is about to expire, or has already expired, [create a new certificate](managed-instance-link-configure-how-to-scripts.md#create-a-certificate-on-sql-server-and-import-its-public-key-to-sql-managed-instance), and then alter the existing endpoint to [replace the current certificate](managed-instance-link-configure-how-to-scripts.md#alter-an-existing-endpoint). 

After you configure the endpoint to use the new certificate, you can [drop](/sql/t-sql/statements/drop-certificate-transact-sql) the expired certificate.

### SQL Managed Instance

The database mirroring endpoint certificate on SQL Managed Instance is automatically rotated periodically. You don't need to monitor the expiration date for the database mirroring endpoint certificate on SQL Managed Instance, as long as you can [validate the certificate chain on SQL Server](managed-instance-link-best-practices.md#validate-the-certificate-chain-on-sql-server) successfully.

## Validate the certificate chain on SQL Server

> [!NOTE]
> Validate the certificate chain from SQL Managed Instance on SQL Server for existing links or to troubleshoot certificate authentication failures. If you're configuring a new link or recently completed the steps in sections [Get the certificate public key from SQL Managed Instance and import it to SQL Server](managed-instance-link-configure-how-to-scripts.md#get-the-certificate-public-key-from-sql-managed-instance-and-import-it-to-sql-server) and [Import Azure-trusted root certificate authority keys to SQL Server](managed-instance-link-configure-how-to-scripts.md#import-azure-trusted-root-certificate-authority-keys-to-sql-server), skip this section.

If SQL Server can't validate the certificate chain from SQL Managed Instance, it might not accept a replacement endpoint certificate after SQL Managed Instance automatically rotates it. As a result, authentication between SQL Server and SQL Managed Instance fails and replication through the link stops. To prevent this problem, validate the certificate chain from SQL Managed Instance on SQL Server.

If the SQL Managed Instance endpoint certificate appears to expire repeatedly and requires frequent manual replacement on SQL Server, this condition can indicate that SQL Server can't validate and accept the certificates automatically rotated by SQL Managed Instance. In this case, you need to [validate the certificate chain on SQL Server](#validate-the-certificate-chain-on-sql-server) and troubleshoot the issue.

Certificate validation problems can occur after:

- Scheduled certificate rotation on SQL Managed Instance.
- Unintentional changes to certificates on SQL Server, such as dropping or altering certificates needed to establish trust.

First, determine the `certificate_id` of the imported SQL Managed Instance endpoint certificate. Replace `<ManagedInstanceFQDN>` with the fully qualified domain name (FQDN) of your SQL managed instance, which you can find on the instance's **Overview** page in the Azure portal. Run the following query on SQL Server:

```sql
-- Run on SQL Server
USE master;
GO
SELECT name, subject, certificate_id, start_date, expiry_date
FROM sys.certificates
WHERE issuer_name LIKE '%Microsoft Corporation%'
  AND name = '<ManagedInstanceFQDN>';
GO
```

Next, validate the certificate by replacing `<certificate_id>` with the value from the previous query and running the following command on SQL Server:

```sql
-- Run on SQL Server
USE master;
GO
EXEC sp_validate_certificate_ca_chain <certificate_id>;
GO
```

A response of `Commands completed successfully. Completion time: ...` indicates that the SQL Managed Instance endpoint certificate was successfully validated.

> [!IMPORTANT]
> Certificate-chain validation requires internet connectivity from the SQL Server host. The stored procedure `sp_validate_certificate_ca_chain` relies on host operating system services that perform certificate validation, including online certificate revocation checks. Without the required internet access, validation can fail even when the certificate chain is valid.

If your SQL Server environment doesn't allow the internet access required for certificate-chain validation, manually replace the imported SQL Managed Instance endpoint certificate when it expires. First, retrieve the current public key by following [Get the certificate public key from SQL Managed Instance and import it to SQL Server](managed-instance-link-configure-how-to-scripts.md#get-the-certificate-public-key-from-sql-managed-instance-and-import-it-to-sql-server). Before running that procedure's `CREATE CERTIFICATE` statement, run `DROP CERTIFICATE [<ManagedInstanceFQDN>]` in the `master` database on SQL Server, replacing the placeholder with your managed instance's FQDN. Then import the replacement public key under the same certificate name. Don't drop the SQL Server endpoint certificate or the Azure-trusted root CA certificates.

If your environment allows the required internet access but validation still fails, verify that SQL Server has the required certificates. Follow [Import Azure-trusted root certificate authority keys to SQL Server](managed-instance-link-configure-how-to-scripts.md#import-azure-trusted-root-certificate-authority-keys-to-sql-server), and then validate the certificate chain again.

## Prevent transaction log buildup when the secondary is unavailable

If the secondary replica stops, disconnects, or becomes unavailable, the primary retains transaction log records needed for replication. As write transactions continue on the primary, the transaction log grows. The Managed Instance link automatically resumes replication when the secondary becomes available and connectivity is restored, but a large backlog can take longer to transfer while new writes continue.

Monitor transaction log usage, log growth rate, available storage, and [replication lag](#monitor-replication-lag). Configure alerts based on your workload's log generation rate and the time needed to restore the secondary and catch up. If the log reaches its storage limit, write transactions on the primary fail. Transaction log backups alone don't release records retained for replication.

### SQL Server is primary

In this scenario, SQL Server is primary and SQL Managed Instance is secondary. You can [stop and start](instance-stop-start-how-to.md) the secondary only if it uses the [Azure SQL Managed Instance free offer](free-offer.md) in the General Purpose service tier with single-database mode links.

Before stopping SQL Managed Instance, ensure that SQL Server has enough log storage for the downtime and replication catch-up period. If log usage grows rapidly or storage becomes low, start SQL Managed Instance promptly and verify that replication resumes. Don't rely only on a scheduled start. If necessary, reduce writes on SQL Server while replication catches up.

As a last resort, remove the link to release log records retained for replication. Then take a transaction log backup to truncate the log so eligible space can be reused. If truncation remains blocked, see [Troubleshoot a full transaction log](/sql/relational-databases/logs/troubleshoot-a-full-transaction-log-sql-server-error-9002).

Removing the link stops replication. The secondary doesn't contain changes that hadn't replicated. To replicate again, you must recreate the link and start over with initial seeding.

### SQL Managed Instance is primary

In this scenario, SQL Managed Instance is primary and SQL Server is secondary. The secondary might become unavailable for various reasons, including a SQL Server outage, SQL Server patching or updates, or a network interruption. Restore SQL Server availability and connectivity promptly. Replication resumes automatically when communication is reestablished. Verify that replication is progressing and the backlog is decreasing.

Azure service monitoring alerts Microsoft engineering to critical transaction log buildup on SQL Managed Instance. As a last resort, Microsoft engineering might remove the link to protect the primary managed instance's availability. If the link is removed, you must recreate it and start over with initial seeding.

## Use synchronous commit with caution 

The default commit mode for the link is asynchronous. While it's possible to change the commit mode to synchronous, it's not recommended and not necessary to secure against potential data loss. 

During a planned linked failover, replication temporarily switches to synchronous commit mode until the failover completes. After failover, the commit mode switches back to asynchronous, even if it's explicitly set to synchronous commit mode before the failover.

Using synchronous commit mode for the link can affect the performance of your primary replica, especially if there's high network latency between the replicas. In synchronous commit mode, transactions on the primary replica must wait for confirmation that the transaction log records are hardened on the secondary replica before the transaction can be committed on the primary. This waiting time increases with higher network latency, which can lead to increased transaction response times and reduced throughput on the primary replica.

## Related content

To use the link, see:
- [Prepare environment for the Managed Instance link](./managed-instance-link-preparation.md)
- [Configure link between SQL Server and SQL Managed instance with SSMS](managed-instance-link-configure-how-to-ssms.md)
- [Configure link between SQL Server and SQL Managed instance with scripts](managed-instance-link-configure-how-to-scripts.md)
- [Fail over the link](managed-instance-link-failover-how-to.md)
- [Migrate with the link](managed-instance-link-migrate.md)
- [Troubleshoot issues with the link](managed-instance-link-troubleshoot-how-to.md)

To learn more about the link, see:
- [Managed Instance link overview](managed-instance-link-feature-overview.md)
- [Disaster recovery with Managed Instance link](managed-instance-link-disaster-recovery.md)
- [Best practices for maintaining the link](managed-instance-link-best-practices.md)

For other replication and migration scenarios, consider:
- [Transactional replication with SQL Managed Instance](replication-transactional-overview.md)
- [Log Replay Service (LRS)](log-replay-service-overview.md)
