---
title: "sys.dm_tran_session_transactions (Transact-SQL)"
description: sys.dm_tran_session_transactions returns correlation information for associated transactions and sessions.
author: dimitri-furman
ms.author: dfurman
ms.date: 11/18/2025
ms.service: sql
ms.subservice: system-objects
ms.topic: "reference"
ms.custom:
  - ignite-2025
f1_keywords:
  - "dm_tran_session_transactions"
  - "sys.dm_tran_session_transactions"
  - "sys.dm_tran_session_transactions_TSQL"
  - "dm_tran_session_transactions_TSQL"
helpviewer_keywords:
  - "sys.dm_tran_session_transactions dynamic management view"
dev_langs:
  - "TSQL"
monikerRange: "=azuresqldb-current || =azure-sqldw-latest || >=sql-server-2017 || >=sql-server-linux-2017 || =azuresqldb-mi-current || =fabric || =fabric-sqldb"
---
# sys.dm_tran_session_transactions (Transact-SQL)

[!INCLUDE [sql-asdb-asdbmi-asa-fabricse-fabricdw-fabricsqldb](../../includes/applies-to-version/sql-asdb-asdbmi-asa-fabricse-fabricdw-fabricsqldb.md)]

  The `sys.dm_tran_session_transactions` dynamic management view returns correlation information for associated transactions and sessions.  

|Column name|Data type|Description|  
|-----------------|---------------|-----------------|  
| `session_id` |**int**|ID of the session under which the transaction is running.|  
| `transaction_id` |**bigint**|ID of the transaction.|  
| `transaction_descriptor` |**binary(8)**|Transaction identifier used by [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] when communicating with the client driver.|  
| `enlist_count` |**int**|Number of active requests in the session working on the transaction.|  
| `is_user_transaction` |**bit**|1 = The transaction was initiated by a user request.<br /><br /> 0 = System transaction.|  
| `is_local` | **bit** | `1` = The session has neither enlisted into a distributed transaction nor bound to another session's transaction. The transaction can be local or distributed.<br /><br />`0` = The session has enlisted into a distributed transaction or bound to another session's transaction. |
| `is_enlisted` |**bit**|1 = Enlisted distributed transaction.<br /><br /> 0 = Not an enlisted distributed transaction.|  
| `is_bound` |**bit**|1 = The transaction is active on the session via bound sessions.<br /><br /> 0 = The transaction is not active on the session via bound sessions.|  
| `open_transaction_count` |**int**|The number of open transactions for each session.|  
| `pdw_node_id` |**int**|**Applies to**: [!INCLUDE[ssazuresynapse-md](../../includes/ssazuresynapse-md.md)]<br /><br /> The identifier for the node that this distribution is on.|  

## Permissions

On [!INCLUDE[ssNoVersion_md](../../includes/ssnoversion-md.md)] and SQL Managed Instance, requires `VIEW SERVER STATE` permission.

In Microsoft Fabric, membership in the **Contributor** [workspace role](/fabric/fundamentals/roles-workspaces#-workspace-roles) or more privileged role is needed to query `sys.dm_tran_session_transactions`.

On SQL Database **Basic**, **S0**, and **S1** service objectives, and for databases in **elastic pools**, the [server admin](/azure/azure-sql/database/logins-create-manage#existing-logins-and-user-accounts-after-creating-a-new-database) account, the [Microsoft Entra admin](/azure/azure-sql/database/authentication-aad-overview#administrator-structure) account, or membership in the `##MS_ServerStateReader##` [server role](/azure/azure-sql/database/security-server-roles) is required. On all other SQL Database service objectives, either the `VIEW DATABASE STATE` permission on the database, or membership in the `##MS_ServerStateReader##` server role is required.

### Permissions for SQL Server 2022 and later

Requires VIEW SERVER PERFORMANCE STATE permission on the server.

## Remarks

 Through bound sessions and distributed transactions, it's possible for a transaction to be running under more than one session. In such cases, `sys.dm_tran_session_transactions` shows multiple rows for the same `transaction_id`, one for each session under which the transaction is running. Because of differences in how they are recorded, `open_transaction_count` might not match `sys.dm_exec_sessions`.`open_transaction_count`.

 By executing multiple requests in autocommit mode using multiple active result sets (MARS), it's possible to have more than one active transaction on a single session. In such cases, `sys.dm_tran_session_transactions` shows multiple rows for the same `session_id`, one for each transaction running under that session.  

 To call from [!INCLUDE[ssazuresynapse-md](../../includes/ssazuresynapse-md.md)], use the name `sys.dm_pdw_nodes_tran_session_transactions`. [!INCLUDE[synapse-analytics-od-unsupported-syntax](../../includes/synapse-analytics-od-unsupported-syntax.md)] 

A session that starts a distributed transaction, or starts a local transaction that is later promoted, can report `is_local = 1` and `is_enlisted = 0`. These values alone don't show whether the transaction is distributed.

## Related content

- [System dynamic management views and functions](system-dynamic-management-objects.md)
- [Transaction Related Dynamic Management Views and Functions (Transact-SQL)](transaction-related-dynamic-management-views-and-functions-transact-sql.md)
