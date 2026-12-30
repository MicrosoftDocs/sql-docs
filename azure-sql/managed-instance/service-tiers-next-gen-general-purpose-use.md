---
title: Next-gen General Purpose deployment and upgrade
description: Learn when Next-gen General Purpose becomes the default for Azure SQL Managed Instance, how to upgrade from Classic, and how to update deployment automation.
author: urosmil
ms.author: urmilano
ms.reviewer: wiassaf
ms.date: 12/30/2026
ms.service: azure-sql-managed-instance
ms.subservice: service-overview
ms.topic: how-to
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
---
# Deploy or upgrade to Next-gen General Purpose - Azure SQL Managed Instance
[!INCLUDE[appliesto-sqlmi](../includes/appliesto-sqlmi.md)]

[Azure SQL Managed Instance](sql-managed-instance-paas-overview.md) is moving the General Purpose service tier from the Classic storage platform to Next-gen General Purpose. Next-gen General Purpose is a platform upgrade, not a separate service tier. This article explains when the change applies, how to upgrade an existing instance, and how to prepare deployment automation.

## Overview

[!INCLUDE [azure-sql-managed-instance-compare-service-tiers](../includes/sql-managed-instance/azure-sql-managed-instance-next-gen-general-purpose-upgrade.md)]

## Transition to Next-gen General Purpose

The rollout applies to **standalone General Purpose instances in Azure public cloud**.

| When | What changes |
| --- | --- |
| February 1, 2027 | New General Purpose instances created with API version `2026-11-01` or later default to Next-gen. These API versions can't create Classic instances. To create a Classic instance, use an earlier supported API version. |
| When Azure starts the upgrade rollout | Azure sends a follow-up notification when the rollout starts and gradually upgrades existing Classic instances during their [configured maintenance windows](maintenance-window.md). You can upgrade your instance yourself before Azure schedules it. |
| February 1, 2028 | You can no longer create Classic instances with any API version. A valid create request using an earlier API version that would have provisioned Classic instead provisions Next-gen. Requests already rejected on newer API versions remain invalid. |

[Instance pools](instance-pools-overview.md) and instances in Azure Government keep their existing behavior, including with API version `2026-11-01`. You don't need to change automation for those deployments. The transition starts applying in each Azure national cloud when Next-gen General Purpose becomes available there.

For rollout details, see the [Next-gen General Purpose transition announcement](https://techcommunity.microsoft.com/blog/azuresqlblog/azure-sql-managed-instance-what-to-expect-as-general-purpose-moves-to-next-gen/4586378).

## Upgrade existing instances

You can upgrade a standalone Classic instance in place. If you wait for Azure to upgrade your instance, you don't need to take any action to start the upgrade. In either case, you don't need to redeploy your instance or move your databases yourself.

### Prepare for the upgrade

- To plan capacity after the upgrade, use [`sys.master_files`](/sql/relational-databases/system-catalog-views/sys-master-files-transact-sql) to count your current database files and factor in the files you expect to add. Compare that projected total with the upcoming [Next-gen limit of 4,096 files per instance](resource-limits.md#service-tier-characteristics-comparison).
- Review your [maintenance window](maintenance-window.md) if you plan to wait for Azure to upgrade your instance. Check that your applications can [reconnect and handle transient errors](high-availability-disaster-recovery-checklist.md) after a failover.

Azure prepares the target platform and copies and synchronizes data while your instance continues to serve traffic. A planned failover at the end can briefly drop connections and interrupt in-flight transactions. Total upgrade time includes the background work and isn't the same as the connection interruption. See [management operation duration](management-operations-duration.md) for factors that affect elapsed time.

### Upgrade in the Azure portal

1. Go to your SQL managed instance resource in the [Azure portal](https://portal.azure.com).
1. Select **Compute + storage** under **Settings** to open the **Compute + storage** pane.
1. On the **Compute + storage** pane, select **Enable** for **Next-gen General Purpose**.

   :::image type="content" source="media/service-tiers-next-gen-general-purpose-use/existing-instance.png" alt-text="Screenshot of the compute and storage page for your instance in the Azure portal, with next-gen general purpose selected.":::

1. Optionally, use the sliders to adjust the IOPS and memory for the instance. Review **Cost per IOPS** and **Cost per GB** in the **Estimated costs per month** box.
1. Select **Apply** to save your changes.

For an upgrade you start, you can [monitor the operation](management-operations-monitor.md) in the Azure portal, Azure CLI, or Azure PowerShell. After the upgrade, compare latency, IOPS, and throughput with your workload baseline before changing resource settings. Some updates, such as adjusting IOPS, can happen in place without data copying or failover.

## New instances

Use your preferred deployment method to configure a new Next-gen General Purpose instance. For REST, Bicep, and ARM templates, see [Deployment automation](#deployment-automation).

#### [Azure portal](#tab/portal)

1. Go to the [Create Azure SQL Managed Instance](https://portal.azure.com/#create/Microsoft.SQLManagedInstance) pane in the Azure portal.
1. On the **Networking** tab, under **Virtual network / subnet**, select a subnet from the dropdown list.
1. On the **Basics** tab, select **Configure Managed Instance** under **Compute + storage** to open the **Compute + storage** pane.

   :::image type="content" source="media/service-tiers-next-gen-general-purpose-use/new-instance-configure.png" alt-text="Screenshot of the Create Azure SQL Managed Instance page in the Azure portal, with Configure Managed Instance selected.":::

1. Select **General Purpose**. If the pane offers a **Next-gen General Purpose** option, select **Enabled**. If the option isn't available, verify that your deployment supports Next-gen General Purpose. For example, Next-gen General Purpose isn't supported in [instance pools](instance-pools-overview.md). If your deployment supports Next-gen but you can't verify that it's the default, use the [REST create operation](/rest/api/sql/managed-instances/create-or-update). With an API version earlier than `2026-11-01` that supports Next-gen, set `properties.isGeneralPurposeV2` to `true`. For API version `2026-11-01` or later, follow the [create request rules](#create-requests).

   If you continue in the portal, you can adjust the IOPS and memory sliders. Review **Cost per IOPS** and **Cost per GB** in the **Estimated costs per month** box.

   :::image type="content" source="media/service-tiers-next-gen-general-purpose-use/new-instance-configure-managed-instance.png" alt-text="Screenshot of the compute + storage page when you configure your new Azure SQL Managed Instance in the Azure portal.":::

   > [!NOTE]
   > Default IOPS and memory values are included in the price. You can increase resources at any time after deployment.

1. Select **Apply** to save your instance configuration and go back to the **Create Azure SQL Managed Instance** pane.
1. Fill out the rest of the values to configure your new instance.
1. Select **Review + create** to review your settings, and then select **Create** to deploy your instance.

#### [Azure PowerShell](#tab/powershell)

Use [New-AzSqlInstance](/powershell/module/az.sql/new-azsqlinstance) with the `GeneralPurpose` edition. The following example relies on the [Next-gen default](#transition-to-next-gen-general-purpose) for API version `2026-11-01` or later. If your command uses an earlier supported API version, add `-IsGeneralPurposeV2 $true` to explicitly select Next-gen.

```powershell
$adminCredential = Get-Credential
$subnetId = "/subscriptions/<subscriptionId>/resourceGroups/<resourceGroupName>/providers/Microsoft.Network/virtualNetworks/<vnetName>/subnets/<subnetName>"

New-AzSqlInstance `
    -Name "my-nextgen-mi" `
    -ResourceGroupName "myResourceGroup" `
    -Location "eastus" `
    -AdministratorCredential $adminCredential `
    -SubnetId $subnetId `
    -LicenseType "LicenseIncluded" `
    -StorageSizeInGB 512 `
    -VCore 4 `
    -Edition "GeneralPurpose" `
    -ComputeGeneration "Gen5"
```

#### [Azure CLI](#tab/cli)

Use [az sql mi create](/cli/azure/sql/mi#az-sql-mi-create) with the `GeneralPurpose` tier. The following example relies on the [Next-gen default](#transition-to-next-gen-general-purpose) for API version `2026-11-01` or later. If your command uses an earlier supported API version, add `--gpv2 true` to explicitly select Next-gen.

```azurecli
az sql mi create \
    --name my-nextgen-mi \
    --resource-group myResourceGroup \
    --location eastus \
    --admin-user adminuser \
    --admin-password "<your-password>" \
    --subnet "/subscriptions/<subscriptionId>/resourceGroups/<resourceGroupName>/providers/Microsoft.Network/virtualNetworks/<vnetName>/subnets/<subnetName>" \
    --capacity 4 \
    --tier GeneralPurpose \
    --family Gen5 \
    --storage 512 \
    --license-type LicenseIncluded
```

---

## Deployment automation

For standalone instances in Azure public cloud, the API version determines how Azure interprets `isGeneralPurposeV2`. The same rules apply to REST, Bicep, and ARM templates. Azure PowerShell and Azure CLI follow the rules of the REST API version their commands use.

### Create requests

Starting February 1, 2027, use API version `2026-11-01` or later and omit `isGeneralPurposeV2` when creating a standalone General Purpose instance. Next-gen is the default. Setting `isGeneralPurposeV2` to `false` requests Classic, which Azure rejects on these API versions.

If you still need to create a Classic instance before February 1, 2028, explicitly target an earlier supported API version in Bicep, an ARM template, or REST. For example, use the [2025-01-01 managed instance API](/rest/api/sql/managed-instances/create-or-update?view=rest-sql-2025-01-01) and follow that version's Classic provisioning behavior. A PowerShell parameter or Azure CLI option can't override the API version's rules.

### Update requests

With API version `2026-11-01` or later, updating an existing Classic instance doesn't automatically upgrade it to Next-gen. When you [explicitly upgrade Classic to Next-gen](#upgrade-existing-instances) through the API, specify the General Purpose SKU and set `isGeneralPurposeV2` to `true`. Omit the property for other updates.

| Current configuration | Requested update | `isGeneralPurposeV2` | Result |
| --- | --- | --- | --- |
| Classic General Purpose | Routine update, with or without specifying the General Purpose SKU. | Omit or set to `false`. | Stays on Classic. |
| Classic General Purpose | Upgrade by specifying the General Purpose SKU. | Set to `true`. | Upgrades to Next-gen. |
| Classic General Purpose | Update without specifying a target SKU. | Set to `true`. | Azure rejects the update. |
| Next-gen General Purpose | Routine update, with or without specifying the General Purpose SKU. | Omit. Azure also accepts `true`. | Stays on Next-gen. |
| Next-gen General Purpose | Any update. | Set to `false`. | Azure rejects the update. You can't move back to Classic. |
| Business Critical | Change to General Purpose. | Omit. Azure also accepts `true`. | Moves to Next-gen General Purpose. |
| Business Critical | Change to General Purpose. | Set to `false`. | Azure rejects the update. Classic isn't a valid target. |
| Any configuration | Change to Business Critical or stay on Business Critical. | Omit. Azure rejects `true` and `false`. | Moves to or stays on Business Critical when you omit the property. |

Review your templates and scripts for `isGeneralPurposeV2`, `-IsGeneralPurposeV2`, and `--gpv2` before changing API or tool versions. In particular, templates that always send `false` can fail when updating Next-gen instances, switching from Business Critical to General Purpose, or targeting Business Critical. Test create and update requests separately. For command details, see [Set-AzSqlInstance](/powershell/module/az.sql/set-azsqlinstance) and [az sql mi update](/cli/azure/sql/mi#az-sql-mi-update).

## Remarks

- Zone redundancy for next-gen General Purpose is generally available. For more information, see [availability through local and zone redundancy](high-availability-sla-local-zone-redundancy.md).
- Use [flexible memory](resource-limits.md#flexible-memory) to adjust instance memory without changing the number of vCores.
- Next-gen General Purpose zone redundancy requires Azure Elastic SAN zone-redundant storage (ZRS). It isn't available in some multi-zone regions that support zone redundancy for SQL Managed Instance. For Elastic SAN ZRS availability, see [Create and deploy an Azure Elastic SAN](/azure/storage/elastic-san/elastic-san-create#limitations).

## Related content

- To get started, see [Creating a SQL Managed Instance using the Azure portal](instance-create-quickstart.md)
- For pricing details, see 
    - [Azure SQL Managed Instance single instance pricing page](https://azure.microsoft.com/pricing/details/azure-sql-managed-instance/single/)
    - [Azure SQL Managed Instance pools pricing page](https://azure.microsoft.com/pricing/details/azure-sql-managed-instance/pools/)
- For details about the specific compute and storage sizes available in the General Purpose and Business Critical service tiers, see [vCore-based resource limits for Azure SQL Managed Instance](resource-limits.md).
- [SLA for Azure SQL Managed Instance](https://azure.microsoft.com/support/legal/sla/azure-sql-sql-managed-instance/)
- [Frequently asked questions](frequently-asked-questions-faq.yml#next-gen-general-purpose-service-tier-upgrade)
- [Modifiable configuration reference for Azure SQL Managed Instance](modifiable-configuration-reference.md)
