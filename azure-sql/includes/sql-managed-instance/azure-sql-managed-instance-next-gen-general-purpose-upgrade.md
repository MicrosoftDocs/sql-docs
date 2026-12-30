---
author: bluefooted
ms.author: pamela
ms.reviewer: vanto
ms.date: 12/30/2026
ms.service: azure-sql-managed-instance
ms.topic: include
ai-usage: ai-assisted
ms.custom:
  - ignite-2025
---

Next-gen General Purpose is an architectural upgrade of the Classic General Purpose platform within the General Purpose service tier. It offers the following key characteristics:

- Designed for businesses with higher performance requirements while offering the same baseline cost as Classic General Purpose
- Support of up to **500 databases per instance**, and a max storage size of 32 TB
- Significant upgrades to performance, scalability and resource flexibility over Classic General Purpose
- Log write throughput of **6 MiB/s per vCore**, up to **220 MiB/s per instance**, on standard-series (Gen5), premium-series, and memory optimized premium-series hardware.
- Uses [Elastic SAN](/azure/storage/elastic-san/elastic-san-introduction) instead of page blobs, which drastically improve storage performance metrics 
- 3 free IOPS for every GB of reserved storage
- Scale your instance resources independently by manually adjusting vCores, memory, storage, and IOPS, such as by using the [Create Or Update REST API](/rest/api/sql/managed-instances/create-or-update) or sliders in the Azure portal: 

   :::image type="content" source="media/azure-sql-managed-instance-next-gen-general-purpose-upgrade/scale-next-gen-resources.png" alt-text="Screenshot of scaling your SQL managed instance resources independently in the Azure portal.":::

Because Next-gen General Purpose is an upgrade within the General Purpose service tier, your billing statement always reflects the *General Purpose* service tier, and your existing General Purpose reservations continue to apply.

#### Architectural model

Next-gen General Purpose is an upgrade to Classic General Purpose that uses an upgraded remote storage layer to store instance data and log files on Elastic SAN instead of page blobs. This upgrade offers faster storage latency, IOPS, and throughput than Classic General Purpose, with increased limits to storage, the number of vCores, and the max number of databases. Additionally, since the performance quotas are shared by the whole instance, you no longer have to resize individual files to improve their performance. The baseline cost of Next-gen General Purpose is the same as Classic General Purpose, but you can use sliders to increase your IO performance and memory to vCore ratio, which is then billed separately.

Next-gen General Purpose supports [flexible memory](../../managed-instance/resource-limits.md#flexible-memory), which allows you to choose the amount of memory you want to allocate to your instance. This feature is a significant improvement over Classic General Purpose, which has a fixed memory allocation based on the number of selected vCores.

Next-gen General Purpose helps reduce cost by offering free IOPS at three IOPS for every GB of reserved storage. The price of the storage includes the minimum IOPS. If you go above the minimum, you're charged as follows: 1 IOPS = storage price (by region) divided by three.

For example: 
- If 1 GB of storage costs 0.115, then 1 IOPS = 0.115/3 = 0.038 per IOPS. 
- A 1,024-GB instance receives 3,072 IOPS for free. You can choose to increase your IOPS up to the [VM limit](../../managed-instance/resource-limits.md#iops-and-throughput) for an additional cost. 

#### When to choose this service tier

Choose Next-gen General Purpose if your business is budget-oriented but the performance metrics and limits of Classic General Purpose are insufficient.

The key reasons why you should choose Next-gen General Purpose instead of Classic General Purpose are:

- Better performance for the same baseline cost
- Improved latency, throughput, and IOPS
- Greater storage capacity
- More flexibility for your compute 
- You need over 100 databases for a single instance 
- You need more than 16 TB of reserved storage
