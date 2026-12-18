---
title: include file
description: include file
author: bluefooted
ms.author: pamela
ms.date: 12/11/2026
ms.service: azure-sql-database
ms.topic: include
ms.custom: include file
ai-usage: ai-assisted
---
## Specify application intent

You can specify the keyword `ApplicationIntent` in your connection string. The assignable values are `ReadWrite` (the default) or `ReadOnly`.

When you set `ApplicationIntent=ReadOnly`, the client requests a read workload when connecting. The server enforces the intent at connection time, and during a `USE` database statement.

The `ApplicationIntent` keyword doesn't work with legacy read-only databases.  

### Targets of ReadOnly

| Target | What `ApplicationIntent=ReadOnly` does |
| --- | --- |
| [Always On availability group](../../database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server.md) | Routes the connection to a readable secondary when you connect to the listener, the availability group has read-only routing configured, and the secondary allows reads with `SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY)` or `ALL`. |
| [Read scale-out](/azure/azure-sql/database/read-scale-out) | Routes the connection to a read-only high availability replica of the same database. Available in Azure SQL Database Premium, Business Critical, and Hyperscale, and in Azure SQL Managed Instance Business Critical. |
| [Geo-replication](/azure/azure-sql/database/active-geo-replication-overview) and [failover groups](/azure/azure-sql/database/failover-group-sql-db) | When the geo-secondary has read scale-out, routes the connection to one of its read-only replicas. Connect to the secondary server or to the failover group's read-only listener. Without `ReadOnly`, the connection goes to the geo-secondary's primary replica, which is also read-only. |

If the database has none of these read targets, the connection goes to the primary.

The `ApplicationIntent` keyword enables *read-only routing*.

## Read-only routing

Read-only routing is a feature that can ensure the availability of a read-only replica of a database. To enable read-only routing, all of the following apply:

- You must connect to an Always On availability group listener.

- The `ApplicationIntent` connection string keyword must be set to `ReadOnly`.

- The database administrator must configure the availability group to enable read-only routing.

Multiple connections that each use read-only routing might not all connect to the same read-only replica. Changes in database synchronization or changes in the server's routing configuration can result in client connections to different read-only replicas.

You can ensure that all read-only requests connect to the same read-only replica by *not* passing an availability group listener to the `Server` connection string keyword. Instead, specify the name of the read-only instance.

Read-only routing might take longer than connecting to the primary. This is because read-only routing first connects to the primary, and then looks for the best available readable secondary. Due to these multiple steps, you should increase your `login` timeout to at least 30 seconds.
