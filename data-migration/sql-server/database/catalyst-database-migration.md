---
title: "Tutorial: Migrate SQL Server to Azure SQL Database with Azure Catalyst (offline)"
titleSuffix: Azure Catalyst
description: Learn how to migrate SQL Server databases to Azure SQL Database Hyperscale elastic pools by using Azure Catalyst.
author: ajithkr-ms
ms.author: ajithkr
ms.reviewer: ajithkr
ms.date: 12/21/2026
ms.service: azure-sql
ms.topic: tutorial
ms.collection:
  - sql-migration-content
  - migration
  - onprem-to-azure
ai-usage: ai-assisted
---

# Tutorial: Migrate SQL Server to Azure SQL Database with Azure Catalyst (offline)

[!INCLUDE [appliesto-sqlserver-sqldb](../../includes/appliesto-sqlserver-sqldb.md)]

Use Azure Catalyst to discover and assess SQL Server databases. Group the databases into migration waves. Azure Catalyst supports offline migration to all Azure SQL Database targets. This tutorial uses a Hyperscale elastic pool. Azure Catalyst uses SqlDbCopy to copy schema and data.

In this tutorial, you learn how to:

> [!div class="checklist"]
> - Prepare Azure Catalyst and the target credentials.
> - Configure and start a migration wave.
> - Monitor the migration and complete cutover.

> [!IMPORTANT]
> Azure Catalyst wave planning and execution are in preview. Migration to Azure SQL Database with Azure Catalyst is also in preview. For wave migration details, see [Overview of wave migrations in Azure Catalyst](/azure/migrate/wave-migrations-overview).

## Migration options

This tutorial uses an offline migration wave. Stop application writes to the source before the copy. Keep writes stopped until cutover is complete.

### Prerequisites

Before you begin:

- Use an Azure Catalyst project with a deployed appliance.
- Ensure that the source instances are at least SQL Server 2008 and the databases have one or more user tables.
- Add a SQL Server login for each source instance to the appliance. Windows credentials don't provide the source credential for this migration.
- Map the SQL Server login to a user in each source database. Give that user `SELECT` permission on all user tables, or use the [`db_datareader` role](/sql/relational-databases/security/authentication-access/database-level-roles#fixed-database-roles). Grant database-level [`VIEW DEFINITION`](/sql/relational-databases/security/metadata-visibility-configuration) to let the user read schema definitions. If the source uses [dynamic data masking](/sql/relational-databases/security/dynamic-data-masking), also grant database-level `UNMASK` so the copy reads the original values. SQL Server limits which [users and roles](/sql/relational-databases/system-catalog-views/sys-database-principals-transact-sql#permissions) and [permissions](/sql/relational-databases/system-catalog-views/sys-database-permissions-transact-sql#permissions) the migration account can see.
- If the source uses [row-level security](/sql/relational-databases/security/row-level-security), ensure that the security policies allow the migration login to read every row in every source table throughout copy and validation. `SELECT` permission and membership in `db_datareader` or `db_owner` don't bypass row-level security.
- Get a [role that allows wave execution](/azure/migrate/reference-wave-migrations#permissions) on the Azure Catalyst project.
- Assign the managed identity of the Azure Catalyst project the following execution roles and the **Contributor** role.
    - **Azure Migrate Execute Expert** on the resource group containing the Azure Catalyst project and each target subscription used by the wave.
    - **Contributor** on the Azure Catalyst resource group and each target subscription and resource group.
    - **Key Vault Secrets User** on the Azure Key Vault containing the SQL admin credentials. 
- Assign the [Service Principal Name (SPN) of the Execution Agent (Appliance)](/azure/migrate/how-to-register-appliance-using-entra-app) **Key Vault Secrets User** on the Azure Key Vault containing the SQL admin credentials.
- If you use **Create** mode, create the target resource group first. The workflow doesn't create resource groups.
- Create or select an Azure Key Vault for the target SQL login name and password. This SQL login needs to have administrator permissions. See [Prepare target credentials](#prepare-target-credentials).
- Allow the appliance to connect to the TCP port that the source SQL Server uses. Use a fixed port. Azure Catalyst builds the connection string from the port that discovery records. If a dynamic port changes after discovery, Azure Catalyst might use the old port.
- Allow network access from the appliance to the target logical server on TCP port 1433. For public endpoints using the **Redirect** connection policy, allow outbound access to all Azure SQL IP addresses in the target region on TCP ports 1433 and 11000–11999. This requirement also applies to **Default** connections originating in Azure when the client supports redirection. See [Connection policy](/azure/azure-sql/database/connectivity-connection-policy#redirect-connection-policy).
- The appliance encrypts connections to the source SQL Server. Use a SQL Server certificate that the appliance trusts.
- Review the [known limitations](#limitations)

### Prepare target credentials

Azure Catalyst reads the target SQL login name and password from Azure Key Vault at run time. The credentials don't appear in the execution plan, parameter file, or logs.

- If **Create** mode creates a logical server, the workflow uses these credentials for the administrator login.
- If the workflow uses an existing server, provide a SQL login mapped to a user with administrator permissions to create schema objects, copy data, and create database users and permissions in the target database. The workflow doesn't reset existing server credentials.

1. Create a key vault, or select an existing one, in the same Microsoft Entra tenant as the Azure Catalyst project. Use the Azure role-based access control (Azure RBAC) permission model. See [Quickstart: Create a key vault using the Azure portal](/azure/key-vault/general/quick-create-portal).
1. Create a secret for the SQL login that has administrator permissions on the target:

   ```azurecli
   az keyvault secret set --vault-name <key-vault-name> --name SQLAdminUsername --value <sql-login-name>
   ```

1. Create a secret for the password. To keep the password out of your shell history, read it from a file or create the secret in the Azure portal:

   ```azurecli
   az keyvault secret set --vault-name <key-vault-name> --name SQLAdminPassword --file <path-to-password-file> --output none
   ```

1. Copy the secret identifiers in versionless form. For example, use `https://<key-vault-name>.vault.azure.net/secrets/SQLAdminUsername`.
1. Make sure the identity that retrieves the credentials can read both secrets. The **Key Vault Secrets User** role grants permission to read secret values. See [Grant access with Azure RBAC](/azure/key-vault/general/rbac-guide). Assign the managed identity of the Azure Catalyst project and the [Service Principal Name (SPN) of the Execution Agent (Appliance)](/azure/migrate/how-to-register-appliance-using-entra-app) **Key Vault Secrets User** permissions on the Key Vault. 
1. If the appliance uses the public vault endpoint, allow its public outbound IPv4 address or range on the firewall. See [Configure network security for Azure Key Vault](/azure/key-vault/general/network-security).

### Configure a migration wave

1. Discover your SQL Server instances and databases with the Azure Catalyst appliance. See [Discover SQL Server instances in an existing project](/azure/migrate/how-to-discover-sql-existing-project).
1. Run an Azure SQL assessment for the discovered databases. See [Assess SQL instances for migration to Azure SQL](/azure/migrate/tutorial-assess-sql).
1. Create a wave plan from the assessment. Review and commit the waves. See [Configure a wave plan](/azure/migrate/how-to-configure-wave-plan).
1. Open a wave. Set **Azure SQL Database** as the target and **Azure Catalyst** as the migration method. See [Configure and customize a migration wave](/azure/migrate/configure-customize-wave).
1. Open **Execution plan**. Review the values from discovery and assessment. Set the required [step inputs or workload overrides](#parameter-reference).

#### Parameter reference

SqlDbCopy runs on the appliance and copies tables in parallel. It also copies most schema objects and database users. For more information, see the [SqlDbCopy download page](https://www.microsoft.com/download/details.aspx?id=108911).

Under **Step inputs**, set values that apply to every workload in the step. A workload is a source database in this tutorial. To set a different value, choose the database under **Workload level overrides**. Select **Override for this workload** for the editable field. To restore inheritance, select **Use step default**. You can't override read-only fields.

The execution plan stores these values in a parameter file. See [Plan parameters and customization](/azure/migrate/wave-migrations#plan-parameters-and-customization).

1. Validate source database readiness.
 
   This step checks the assessment result against the readiness policy before migration preparation.
 
   | Parameter | Requirement | Description |
   | --- | --- | --- |
   | `assessmentReadiness` | Required, read-only | Readiness result for each database from the linked assessment. `NotAvailable` means Azure Catalyst has no assessment result for that database. |
   | `readinessPolicy` | Required | `FailIfNotReady` allows `Ready` or `ReadyWithConditions` and is the default. `FailIfReadyWithConditionsOrNotReady` allows only `Ready`. `IgnoreReadiness` allows preparation regardless of the assessment result but doesn't skip later checks. |
 
1. Configure and validate target and its connectivity.
   
   For the Hyperscale elastic pool in this tutorial, **Create** uses resource names and **Validate** uses resource IDs. Both modes require an empty target database. Neither mode overwrites a database, resets existing credentials, or resizes an existing pool. An existing logical server must already allow public network access. The next step checks whether the appliance can connect to the databases.
   
   | Parameter | Requirement | Description |
   | --- | --- | --- |
   | `targetResourceAction` | Required | **Create** creates missing resources or reuses compatible resources. **Validate** checks existing resources without creating new ones. The default is **Validate**. |
   | `targetUsernameSecretUri` | Required | Versionless URI of the Key Vault secret that contains the target SQL login name. Store both secrets in the same vault. |
   | `targetPasswordSecretUri` | Required | Versionless URI of the Key Vault secret that contains the target SQL password. Don't enter the password itself. |
   | `applianceEgressIpRanges` | Required | Public outbound IPv4 ranges for the appliance. Add a `startIp` and `endIp` for each range. Every address in each range gets access, so add only the ranges you need. The start must be less than or equal to the end. Use the same address for both ends to allow one IP address. **Create** adds missing firewall rules. **Validate** requires existing rules that cover every range. |
   | `targetLocation` | Required for **Create** | Azure region for the target resources. Any resources that **Create** reuses must be in this region. |
   | `targetSubscriptionId` | Required for **Create** | ID of the subscription that contains the target resources. |
   | `targetResourceGroupName` | Required for **Create** | Name of the existing resource group for the target resources. |
   | `targetServerName` | Required for **Create** | Name of the logical server to create or reuse. Enter the name only, not the fully qualified server name or resource ID. |
   | `targetPoolName` | Required for **Create** | Name of the Hyperscale elastic pool to create or reuse on the selected server. |
   | `targetDatabaseName` | Required for **Create** | Name of the database to create or reuse in the selected pool. You can't use `master` as the target. |
   | `targetDatabaseCollation` | Optional for **Create** | Collation for a new database. Match the source database collation for reliable migration. If you leave this setting at its default, a new database uses `SQL_Latin1_General_CP1_CI_AS`. If you reuse a database and specify a collation, it must match the existing collation. |
   | `targetDatabaseCatalogCollation` | Optional for **Create** | Controls how the catalog compares object names. The default, `DATABASE_DEFAULT`, follows the target database collation. Choose `SQL_Latin1_General_CP1_CI_AS` to keep catalog comparisons case-insensitive, regardless of the database collation. |
   | `targetServerId` | Required for **Validate** | Resource ID of the existing logical server. |
   | `targetPoolId` | Required for **Validate** | Resource ID of the existing Hyperscale elastic pool on the selected server. |
   | `targetDatabaseId` | Required for **Validate** | Resource ID of the existing target database in the selected pool. You can't use `master` as the target. |
   | `poolSku` | Required for **Create** | Configuration for a new Hyperscale pool. **Create** uses this input only when it creates a pool. Set `name` to a configuration available in the target region. Set `tier` to `Hyperscale` and `capacity` to a supported number of vCores. Set `family` if you need to specify a hardware family. |
 
   Azure Catalyst can prefill some **Create** inputs for each workload. Review those values. Resource names, resource IDs, and the pool configuration have no built-in defaults.
 
1. Configure and validate source and its connectivity.
   
   This step checks source and target connectivity and permissions, the empty target, the optional schema copy profile, and the migration tool.
   
   | Parameter | Requirement | Description |
   | --- | --- | --- |
   | `executionAgentResourceId` | Required | Resource ID of the execution agent registered on the migration appliance. The agent runs the checks, copy, and validation. |
   | `sourceServerName` | Required, read-only | Server name from discovery. It includes the instance name or port when needed. Correct any errors in discovery, not in the execution plan. |
   | `sourceDatabaseName` | Required, read-only | Database name from discovery. You can't migrate system databases such as `master`. |
   | `sourceRunAsAccount` | Required | Name or ID of the source SQL login credential saved on the selected appliance. Don't enter a password or a Key Vault secret URI. |
   | `schemaCopyProfilePath` | Optional | Full local path and file name on the appliance to a JSON file with backslashes escaped. Use supported setting names with Boolean values (`true` or `false`). Don't use a relative or network path. Azure Catalyst uses the profile to populate the SqlDbCopy `appsettings.json` file. If you omit the profile, Azure Catalyst uses built-in settings. The workflow always copies schemas and all user tables, but doesn't copy filegroups. You can't select tables or filter rows. |
   | `jobTimeoutInSeconds` | Optional | Maximum time for the checks, excluding queue time. The default is 3,600 seconds (one hour). The allowed range is 1 to 604,800 seconds. The overall wave execution limit still applies. |
   | `maxWaitSeconds` | Optional | Maximum time a job waits for the appliance before starting work. The default is 86,400 seconds (24 hours). The allowed range is 1 to 86,400 seconds. Set this value in step 3. Steps 4 and 5 reuse the same setting, with a separate wait limit for each step. |
 
1. Start migration.
   
   This step copies the source schema and data after you approve migration. Pause source database writes before you approve. Keep them paused until migration and validation finish.
   
   | Parameter | Requirement | Description |
   | --- | --- | --- |
   | `jobTimeoutInSeconds` | Optional | Maximum time for the copy, excluding queue time. The default is 86,400 seconds (24 hours). The allowed range is 1 to 604,800 seconds. The overall wave execution limit still applies. |
   | `migrationMaxThreads` | Optional | Maximum number of concurrent tasks for copying tables and partitions or building indexes and foreign keys. The default is 4. The allowed range is 1 to 32. Choose a value that the source, target, and appliance can support. |
   | `bulkCopyBatchSize` | Optional | Number of rows per batch. The default is 10,000. The allowed range is 1 to 100,000. This setting doesn't limit the total rows or select which tables to copy. |
   
1. Validate migrated database.
   
   This step compares the migrated database with the source. Keep source writes paused during validation in either mode.
   
   | Parameter | Requirement | Description |
   | --- | --- | --- |
   | `validationMode` | Required | **Express**, the default, checks that required objects exist and that source and target row counts match. **Comprehensive** also compares database structure and checksums to detect data differences. It can take longer and use more resources. |
   | `jobTimeoutInSeconds` | Optional | Maximum time for validation, excluding queue time. The default is 86,400 seconds (24 hours). The allowed range is 1 to 604,800 seconds. The overall wave execution limit still applies. |
   | `validationMaxThreads` | Optional | Maximum number of tables checked at the same time within one validation job. This setting doesn't control the number of jobs. The default is 2. The allowed range is 1 to 16. |
   
1. Update SQL Database migration status in Azure Catalyst.
   
   This step has no parameters.
 
### Start a new migration

1. Select **Start execution**. See [Execute a migration wave in Azure Catalyst](/azure/migrate/execute-wave-migration).
1. Wait for source and target validation to succeed. If validation fails, resolve the reported error. Then retry the failed step.
1. Stop all writes to the source database.
1. Approve the step that confirms source writes are paused.

### Monitor the database migration

Open **Execution runs** to monitor data copy and validation. Resolve reported errors before you retry a failed step. Don't retry a copy against a target that still contains schema or data from the failed copy. For migration statuses and controls, see [Wave migration reference for Azure Catalyst](/azure/migrate/reference-wave-migrations).

### Complete migration cutover

After the copy and validation succeed, complete the cutover:

1. Re-create or replace the instance-level objects your application needs, such as server logins and SQL Server Agent jobs.
1. Verify that the target has the database users, role memberships, and permissions your application needs.
1. Test the application against the target database.
1. Approve the completion step.
1. Update the application connection strings to use Azure SQL Database.

Follow the [post-migration steps](guide.md#post-migration) to verify data and application performance.

## Limitations

- **Offline migration only.** This method doesn't replicate changes. Stop writes to the source before you approve the paused-writes step. Azure Catalyst doesn't verify that writes have stopped.
- **Preview.** Wave planning, execution, and Azure SQL Database migration with Azure Catalyst are in preview.
- **The target resource group must exist.** **Create** mode doesn't create it. The step fails with `SqlDbCopy.ServerCreationFailed` if the resource group doesn't exist.
- **The target database must be empty.** Use a unique target database for each source database in the wave.
- **Database name conflicts can stop migration.** The step fails if a database with the same name exists on the server in a different elastic pool. Choose another database name or select the existing pool.
- **A failed copy can leave partial schema or data.** Use an empty target database if you retry the copy.
- **One database copy runs per appliance at a time.** Other databases wait for an available slot. If the wait time ends first, the step fails with `MigrationConflict`.
- **The appliance's public outbound IP address depends on your network.** Your network can translate the appliance's IP address at the network edge. If preflight reports a firewall rejection, check the public outbound IP address that the target sees. Update the target firewall rule to allow that address.
- **Source credentials must use SQL Server authentication.**
- **Case-sensitive databases need a compatible catalog collation.** A case-insensitive catalog treats object names that differ only by letter case as duplicates. When you create a database with a case-sensitive collation, use `DATABASE_DEFAULT` to make the catalog follow that collation.
- **Instance-level objects aren't migrated.** Server logins, SQL Server Agent jobs, linked servers, and other instance-level objects aren't migrated. Re-create them or use database-level features. See [Transact-SQL differences between SQL Server and Azure SQL Database](/azure/azure-sql/database/transact-sql-tsql-differences-sql-server).
- **A database can belong to one wave only.** After a wave completes, it's locked. To migrate the same source database again, use a new project.
- **Some database objects aren't copied.** SqlDbCopy doesn't copy ledger tables, columns encrypted with Always Encrypted, memory-optimized user tables, temporal tables with inaccessible history tables, deprecated rules and defaults, or numbered stored procedures. It doesn't copy permissions. Check the target for the permissions your application needs.
- **Wave execution doesn't roll back.** Pause and cancel stop new work but don't undo or clean up a copy. Each wave run times out after 90 days. See [Limits, defaults, and timeouts](/azure/migrate/reference-wave-migrations#limits-defaults-and-timeouts).

## Related content

- [Quickstart: Create a single database - Azure SQL Database](/azure/azure-sql/database/single-database-create-quickstart)
- [What is Azure SQL Database?](/azure/azure-sql/database/sql-database-paas-overview)
- [Azure SQL Database and Azure SQL Managed Instance connect and query articles](/azure/azure-sql/database/connect-query-content-reference-guide)
- [Discover SQL Server instances in an existing project](/azure/migrate/how-to-discover-sql-existing-project)
- [Assess SQL instances for migration to Azure SQL](/azure/migrate/tutorial-assess-sql)
- [Configure a wave plan](/azure/migrate/how-to-configure-wave-plan)
- [Execute a migration wave in Azure Catalyst](/azure/migrate/execute-wave-migration)
- [Wave migration reference for Azure Catalyst](/azure/migrate/reference-wave-migrations)
- [SqlDbCopy download](https://www.microsoft.com/download/details.aspx?id=108911)
