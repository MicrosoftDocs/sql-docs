---
title: Build Apps with Azure SQL Dev Hub and AI Coding Agents
titleSuffix: Azure SQL Database
description: Use Azure SQL Dev Hub to find current app templates, build prompts, and agent skills for building apps on Azure SQL Database with GitHub Copilot and other AI coding agents.
author: vamahtani
ms.author: vamahtani
ms.reviewer: dlevy
ms.date: 12/06/2026
ms.service: azure-sql-database
ms.subservice: development
ms.topic: overview
ai-usage: ai-assisted
monikerRange: "=azuresql || =azuresql-db"
---

# Build apps with Azure SQL Dev Hub and AI coding agents

[!INCLUDE [appliesto-sqldb](../includes/appliesto-sqldb.md)]

[Azure SQL Dev Hub](https://aka.ms/azuresql-hub) gives you what you need to build an app on Azure SQL Database with an AI coding agent, such as GitHub Copilot, Claude Code, OpenAI Codex, or Cursor:

- **Build prompts**: Give a prompt to your agent, and it builds a working app or feature on your database. Each prompt states the stack, the schema changes, and the safety rules the agent follows.
- **Agent skills**: Install the skills, and your agent uses Azure SQL Database behavior that's verified against the engine. For example, the skills cover how to connect without a password, how to keep user input out of SQL statements, and how to stop one tenant from reading or writing another tenant's rows.
- **A database to build against**: Run the Azure SQL Database container on your own computer, or start free in Azure.

This article explains each part and links to the Microsoft Learn documentation for the features the apps use. To see every template and skill, go to the hub.

## Get a database running

Start with a database you can build against. Run locally with the Azure SQL Database container, or use the free tier in Azure:

- **Azure SQL Database container (preview)**: The Azure SQL Database engine in a container on your own computer, for development, testing, and continuous integration (CI). It's free for local use and doesn't require an Azure subscription. To start one, see [Build with Azure SQL Database container](azure-sql-database-container-quickstart.md). To create and manage the container from Visual Studio Code instead of the command line, see [Build locally with Azure SQL Database container and SQL Server container](/sql/tools/visual-studio-code-extensions/mssql/mssql-local-container).

- **Azure SQL Database free tier**: A serverless database in Azure with a monthly free allowance. To create one, see [Build and test apps with the Azure SQL Database free tier](free-tier.md).

When you move from the container or the free tier to a production database, you keep your application code and update its connection settings, such as the server name and authentication method. To create a database in Azure, see [Quickstart: Create a single database](single-database-create-quickstart.md).

## Give your AI coding agent SQL skills

The [Microsoft SQL agent skills](https://aka.ms/azuresql-skills) are plugins you install in your AI coding agent. Without them, your agent writes SQL from what it learned in training, which might be out of date or meant for a different database. With them, your agent uses Azure SQL Database behavior that's verified against the engine, including cases that common answers get wrong. For example, the row-level security skill explains why a filter predicate alone still lets a tenant insert rows into another tenant's data, and how to block it.

Your agent loads a skill when a task needs it. You don't name the skill. Ask for what you want in your own words, such as "connect my app to Azure SQL without storing a password."

For local development, ask your agent to help you set up an Azure SQL Database container and connect your app to it. The container skills provide guidance for setup, connections, migrations, and moving from local development to Azure.

The skills cover areas such as connecting with drivers and Microsoft Entra authentication, schema design and safe migrations, Transact-SQL (T-SQL) correctness, row-level security, vectors and retrieval-augmented generation (RAG), local container workflows, and deployment. The skills repository lists the current plugins, the agents each one supports, and the install command for each agent.

To install the skills, follow the per-agent instructions in the [skills repository](https://aka.ms/azuresql-skills#installation).

## Start from a template

The hub's **Build** section has templates in two forms:

- **Apps**: Complete application scenarios, such as a search experience with AI answers, a dashboard you can query in plain language, or a multitenant app where each customer sees only its own data.

- **Building blocks**: Focused prompts for one piece of an application, such as a web front end, an API that connects with Microsoft Entra authentication, a serverless API on Azure Functions, or the retrieval layer for a RAG app.

Each template has a build prompt that you review and then give to your coding agent. The prompt tells the agent what to build and which SQL to run. Its **Safety** section lists the steps where the agent must stop and ask you first, such as dropping a table that has rows or granting permissions beyond the ones the prompt lists. The exact rules vary by prompt, so read that section before you run it. You start from a working app and change it to fit what you need. To see every template, go to the [hub](https://aka.ms/azuresql-hub#build).

Some prompts target a database in Azure and use Microsoft Entra authentication. If you run a prompt against the local container, adapt its connection settings first. For more information, see [Build with Azure SQL Dev Hub](azure-sql-database-container-quickstart.md#build-with-azure-sql-dev-hub).

## Add search, AI, and access control

The hub links to these capabilities, and Microsoft Learn documents each one:

| Capability | What it does | Learn more |
| --- | --- | --- |
| Vector search | Store embeddings in the native **vector** data type next to the rows they describe, and find similar rows with `VECTOR_DISTANCE`. | [Vector search and vector indexes in the SQL Database Engine](/sql/sql-server/ai/vectors?view=azuresqldb-current&preserve-view=true) |
| Embeddings in T-SQL | Generate embeddings from inside the database by calling an external model. | [AI_GENERATE_EMBEDDINGS](/sql/t-sql/functions/ai-generate-embeddings-transact-sql?view=azuresqldb-current&preserve-view=true) |
| Retrieval-augmented generation | Chunk, embed, store, and retrieve your content to ground AI responses in your own data. | [Intelligent applications and AI](ai-artificial-intelligence-intelligent-applications.md) |
| Microsoft Entra authentication | Connect without passwords by using Microsoft Entra identities and managed identities. | [Microsoft Entra authentication for Azure SQL](authentication-aad-overview.md) |
| Row-level security | Limit each user or tenant to the rows they're allowed to see. | [Row-level security](/sql/relational-databases/security/row-level-security?view=azuresqldb-current&preserve-view=true) |

## Use the tools you know

These tools work with Azure SQL Database and with the code your agent produces:

- **GitHub Copilot**: Write, explain, and fix SQL queries in Visual Studio Code. For more information, see [GitHub Copilot for MSSQL extension for Visual Studio Code](/sql/tools/visual-studio-code-extensions/github-copilot/overview).

- **MSSQL extension for Visual Studio Code**: Connect to your database, design schemas, and run queries. For more information, see [MSSQL extension for Visual Studio Code](/sql/tools/visual-studio-code-extensions/mssql/mssql-extension-visual-studio-code).

- **SQL Server Management Studio (SSMS)**: Inspect query plans and troubleshoot performance. For more information, see [What is SQL Server Management Studio (SSMS)?](/ssms/sql-server-management-studio-ssms).

## Frequently asked questions

These answers cover common questions about Azure SQL Dev Hub and how it relates to Microsoft Learn.

### What is Azure SQL Dev Hub?

Azure SQL Dev Hub is a Microsoft site at <https://aka.ms/azuresql-hub> that collects app templates, build prompts, agent skills, and links to documentation for building applications on Azure SQL Database with an AI coding agent.

### How does Azure SQL Dev Hub relate to Microsoft Learn?

The hub is where you find current templates and skills. Microsoft Learn documents the product features those templates use, such as vectors, Microsoft Entra authentication, and row-level security. The hub links to Learn for feature details, and this article links back to the hub.

### Is it safe to let an AI coding agent write to my database?

Use a development database, such as the local container or a free tier database, and give the agent an account with only the permissions it needs. Each build prompt's **Safety** section lists the steps where the agent must stop and ask you first. Review generated SQL, permissions, and schema changes before you run them.

### Is Azure SQL Database free to start?

Yes. The Azure SQL Database free offer includes a monthly allowance of compute and storage for each database. For current limits, see [Build and test apps with the Azure SQL Database free tier](free-tier.md). The Azure SQL Database container is also free for local development and testing.

### What do I need to build an app on Azure SQL with a coding agent?

You need a database, a coding agent, and optionally the Microsoft SQL agent skills. For a database in Azure, you need an Azure account. For local development, you need a container runtime to run the Azure SQL Database container.

### Which AI coding agents work with the Microsoft SQL agent skills?

The skills support GitHub Copilot (in the command line, Visual Studio Code, and SSMS), Claude Code, OpenAI Codex, Cursor, and Grok Build. For the current list and install steps for each agent, see the [skills repository](https://aka.ms/azuresql-skills).

### Can I use the Azure SQL Database container in production?

No. The container is for development, testing, CI, and demos. For production, deploy your database to Azure SQL Database. For more information, see [Build with Azure SQL Database container](azure-sql-database-container-quickstart.md).

## Related content

- [Azure SQL Dev Hub](https://aka.ms/azuresql-hub)
- [Microsoft SQL agent skills](https://aka.ms/azuresql-skills)
- [Build with Azure SQL Database container](azure-sql-database-container-quickstart.md)
- [Build and test apps with the Azure SQL Database free tier](free-tier.md)
- [Application development overview](develop-overview.md)
- [Intelligent applications and AI](ai-artificial-intelligence-intelligent-applications.md)
