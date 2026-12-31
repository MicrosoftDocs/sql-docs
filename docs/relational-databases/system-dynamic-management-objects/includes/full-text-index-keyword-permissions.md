---
author: dimitri-furman
ms.author: dfurman
ms.date: 12/14/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: include
ms.custom: include file
ai-usage: ai-generated
---
To use this function, you need `CREATE FULLTEXT CATALOG` permission on the database and `SELECT` permission on both the full-text key column and every column in the full-text index.

`SELECT` permission on the table also grants `SELECT` permission on its columns. You don't need separate column-level grants unless you need to manage permissions at the column level.

Additional requirements apply if the table uses either of these security features:

- If the table has a [row-level security](../../security/row-level-security.md) policy, you must be a member of the **sysadmin** fixed server role or the **db_owner** fixed database role.
- If the table uses [dynamic data masking](../../security/dynamic-data-masking.md), you need `UNMASK` permission on each masked column in the full-text index.
