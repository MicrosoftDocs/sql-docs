---
title: "Step 2: Create a SQL Database for Ruby Development"
description: "Step 2 of this getting started guide involves creating the AdventureWorks sample database in SQL Server or Azure SQL Database for the Ruby samples."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---
# Step 2: Create a SQL database for Ruby development

[!INCLUDE[CreateDatabase](../../includes/createdatabase.md)]

On SQL Server 2017, 2019, or 2022, restore the full AdventureWorks OLTP backup that matches your version, for example `AdventureWorks2022.bak`. A backup from a newer version of SQL Server can't be restored on an older version. For the download links, see [AdventureWorks sample databases](../../samples/adventureworks-install-configure.md#download-backup-files).

> [!NOTE]
> The **Sample** option in the Azure portal creates `AdventureWorksLT`, which doesn't have the `Sales` and `Production` schemas that the Ruby samples use. To use Azure SQL Database, restore the full [!INCLUDE [sssampledbobject-md](../../includes/sssampledbobject-md.md)] database to SQL Server, and then [deploy it to Azure SQL Database](../../samples/adventureworks-install-configure.md#deploy-a-database-from-sql-server).

## Related content

- [Step 1: Configure development environment for Ruby development](step-1-configure-development-environment-for-ruby-development.md)
- [Step 3: Proof of concept connecting to SQL using Ruby](step-3-proof-of-concept-connecting-to-sql-using-ruby.md)
