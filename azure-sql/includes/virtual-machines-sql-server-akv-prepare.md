---
title: "Include file"
description: "Include file"
author: bluefooted
ms.author: pamela
ms.reviewer: diberry
ms.date: 04/30/2018
ms.service: azure-vm-sql-server
ms.subservice: security
ms.topic: include
ms.custom:
  - include file
  - sfi-image-nochange
ms.devlang: na
tags: azure-service-management
---
## Prepare for Azure Key Vault (AKV) Integration
To use Azure Key Vault Integration to configure your SQL Server VM, there are several prerequisites: 

1. [Install Azure PowerShell](#install)
2. [Create a Microsoft Entra tenant](#register)
3. [Create a key vault](#createkeyvault)

The following sections describe these prerequisites and the information you need to collect to later run the PowerShell cmdlets.

[!INCLUDE [updated-for-az](./updated-for-az.md)]

### <a id="install"></a> Install Azure PowerShell
Make sure you have installed the latest Azure PowerShell module. For more information, see [How to install and configure Azure PowerShell](/powershell/azure/install-az-ps).

### <a id="register"></a> Register an application in your Microsoft Entra ID

First, you need to have an [Microsoft Entra](https://azure.microsoft.com/trial/get-started-active-directory/) tenant in your subscription. Among many benefits, this allows you to grant permission to your key vault for certain users and applications.

Next, register an application with Microsoft Entra ID. This gives you a Service Principal account that has access to your key vault, which your VM needs. In the Azure Key Vault article, you can find these steps in the [Register an application with Microsoft Entra ID](/azure/key-vault/general/manage-with-cli2#registering-an-application-with-azure-active-directory) section, or you can see the steps with screenshots in the **Get an identity for the application section** of [this blog post](/archive/blogs/kv/azure-key-vault-step-by-step). Before completing these steps, you need to collect the following information during this registration that is needed later when you enable Azure Key Vault Integration on your SQL VM.

* After the application is added, find the **Application ID** (also known as ClientID or AppID) on the **Registered app** pane.
    The application ID is assigned later to the **$spName** (Service Principal name) parameter in the PowerShell script to enable Azure Key Vault Integration.

   ![Application ID](./media/virtual-machines-sql-server-akv-prepare/aad-application-id.png)

* During these steps when you create your key, copy the secret for your key as is shown in the following screenshot. This key secret is assigned later to the **$spSecret** (Service Principal secret) parameter in the PowerShell script.

   ![AAD secret](./media/virtual-machines-sql-server-akv-prepare/aad-sp-secret.png)

* The application ID and the secret will also be used to create a credential in SQL Server.

* You must authorize this new application ID (or client ID) to have the following access permissions: **get**, **wrapKey**, **unwrapKey**. This is done with the [Set-AzKeyVaultAccessPolicy](/powershell/module/az.keyvault/set-azkeyvaultaccesspolicy) cmdlet. For more information, see [Azure Key Vault overview](/azure/key-vault/general/overview).

### <a id="createkeyvault"></a> Create a key vault
In order to use Azure Key Vault to store the keys you'll use for encryption in your VM, you need access to a key vault. If you have not already set up your key vault, create one by following the steps in the [Getting Started with Azure Key Vault](/azure/key-vault/general/overview) article. Before completing these steps, there's some information you need to collect during this set up that is needed later when you enable Azure Key Vault Integration on your SQL VM.

```azurepowershell
New-AzKeyVault -VaultName 'ContosoKeyVault' -ResourceGroupName 'ContosoResourceGroup' -Location 'East Asia'
```

When you get to the Create a key vault step, note the returned **vaultUri** property, which is the key vault URL. In the example provided in that step, shown later, the key vault name is ContosoKeyVault, therefore the key vault URL would be `https://contosokeyvault.vault.azure.net/`.

The key vault URL is assigned later to the **$akvURL** parameter in the PowerShell script to enable Azure Key Vault Integration.

After the key vault is created, we need to add a key to the key vault, this key will be referred when we create an asymmetric key create in SQL Server later.
