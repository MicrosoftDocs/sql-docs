---
title: "sys.sp_create_event_stream_group (Transact-SQL)"
description: sys.sp_create_event_stream_group creates an event stream group for the change event streaming feature.
author: nzagorac-ms
ms.author: nzagorac
ms.reviewer: vanto
ms.date: 08/15/2026
ms.service: sql
ms.subservice: system-objects
ms.topic: "reference"
ms.custom:
  - ignite-2025
ai-usage: ai-assisted
f1_keywords:
  - "sys_sp_create_event_stream_group_TSQL"
  - "sys_sp_create_event_stream_group"
helpviewer_keywords:
  - "sys_sp_create_event_stream_group"
dev_langs:
  - "TSQL"
monikerRange: "=sql-server-ver17 || =sql-server-linux-ver17 || =azuresqldb-current || =azuresqldb-mi-current || =fabric-sqldb"
---
# sys.sp_create_event_stream_group (Transact-SQL)

[!INCLUDE [sqlserver2025](../../includes/applies-to-version/sqlserver2025-asdb-asmi-fabricsqldb.md)]

Creates a stream group for [change event streaming (CES)](../track-changes/change-event-streaming/overview.md).

[!INCLUDE [change-event-streaming-preview](../../includes/change-event-streaming-preview.md)]

> [!IMPORTANT]
> For **change event streaming (CES)**, use [sys.sp_create_change_event_stream_group](sys-sp-create-change-event-stream-group-transact-sql.md). `sys.sp_create_event_stream_group` is deprecated and will be removed in a future release. During the transition, calls to the deprecated procedure continue to work and return a deprecation warning.

:::image type="icon" source="../../includes/media/topic-link-icon.svg" border="false"::: [Transact-SQL syntax conventions](../../t-sql/language-elements/transact-sql-syntax-conventions-transact-sql.md)

## Syntax

```syntaxsql
sys.sp_create_event_stream_group
    [ @stream_group_name = ] N'stream_group_name'
    , [ @destination_type = ] N'destination_type'
    , [ @destination_location = ] N'destination_location'
    , [ @destination_credential = ] N'destination_credential'
    [ , [ @max_message_size_kb = ] max_message_size_kb ]
    [ , [ @partition_key_scheme = ] N'partition_key_scheme' ]
    [ , [ @partition_key_column_name = ] N'partition_key_column_name' ]
    [ , [ @encoding = ] N'encoding' ]
[ ; ]
```

## Arguments

Specify the stream group name, destination, message size, partitioning, and encoding.

#### [ @stream_group_name = ] N'*stream_group_name*'

Specifies the name of the stream group you want to create. *@stream_group_name* is **sysname**, with no default, and can't be `NULL`.

#### [ @destination_type = ] N'*destination_type*'

Specifies the streaming destination type. *@destination_type* is **sysname**, with no default, and can't be `NULL`.

> [!IMPORTANT]
> The AMQP protocol is deprecated. For new stream groups, use `AzureEventHubs` on Azure SQL Database and SQL database in Microsoft Fabric, or `AzureEventHubsApacheKafka` on Azure SQL Managed Instance and SQL Server 2025. For details, see [AMQP protocol deprecation](../track-changes/change-event-streaming/amqp-deprecation.md).

*@destination_type* can be one of the following values:

| Value | Supported on | Description |
| --- | --- | --- |
| `AzureEventHubs` | Azure SQL Database, SQL database in Microsoft Fabric | The only accepted value on these platforms. Uses the Kafka protocol. |
| `AzureEventHubsApacheKafka` | Azure SQL Managed Instance, SQL Server 2025 | Recommended for new stream groups on these platforms. Uses the Kafka protocol. |
| `AzureEventHubsAMQP` | Azure SQL Managed Instance, SQL Server 2025 | Deprecated. Uses the AMQP protocol. Avoid for new stream groups. |

#### [ @destination_location = ] N'*destination_location*'

Describes the Azure Event Hubs namespace and instance name. *@destination_location* is **nvarchar(4000)**, with no default, and can't be `NULL`.

For the Kafka protocol, include port `9093`. For example, `myEventHubsNamespace.servicebus.windows.net:9093/myEventHubsInstance`.

#### [ @destination_credential = ] N'*destination_credential*'

Specifies the database-scoped credential name to use. *@destination_credential* is **sysname**, with no default, and can't be `NULL`.

#### [ @max_message_size_kb = ] *max_message_size_kb*

Defines the maximum CES message size in kilobytes. *@max_message_size_kb* is **int**, with a default of `256`, and can't be `NULL`. CES splits an event that exceeds this size into multiple messages. This setting controls message splitting, not per-column value truncation. For more information, see [Message size and column truncation](../track-changes/change-event-streaming/configure.md#message-size-and-column-truncation).

*@max_message_size_kb* has the following characteristics:

| Value | Description |
| --- | --- |
| `128` (minimum) | Corresponds to 128 KB. |
| `256` (default) | Corresponds to 256 KB. |
| `1024` (maximum) | Corresponds to 1 MB. |

The *@max_message_size_kb* parameter should align with the limits of the destination. For example, the maximum message size for Azure Event Hubs is 1 MB for the Standard and Premium tiers. For more information, see [Azure Event Hubs quotas](/azure/event-hubs/event-hubs-quotas#basic-vs-standard-vs-premium-vs-dedicated-tiers).

#### [ @partition_key_scheme = ] N'*partition_key_scheme*'

Defines the type of partitioning. *@partition_key_scheme* is **sysname**, with a default of `None`, and can't be `NULL`.

*@partition_key_scheme* can be one of the following values:

| Value | Description |
| --- | --- |
| `None` (default) | Partitioning isn't specified, so events are assigned to partitions by the [event hub using a round-robin strategy](/azure/event-hubs/event-hubs-features#mapping-of-events-to-partitions). This is the most performant option for maximizing CES outbound throughput when you don't need related events in the same partition. |
| `StreamGroup` | All tables in the stream group send events to the same partition, effectively using one partition per stream group. This option might use fewer connections and threads when sending events. |
| `Table` | Partitioning is done by table so that events from the same table in the stream group are guaranteed to be sent to the same partition. The partitioning key is the internal table identifier. |
| `Column` | Partitioning is done by the value of the column specified by the *@partition_key_column_name* parameter. Events are assigned to partitions based on that column's value in the row for which the event is published. |

Event Hubs maintains arrival order within each partition, not across partitions. With `None`, related events can be sent to different partitions. Keeping related events in one partition can reduce parallelism and outbound throughput. Actual throughput depends on your workload and destination capacity.

#### [ @partition_key_column_name = ] N'*partition_key_column_name*'

Defines which column to use for partitioning when *@partition_key_scheme* is set to `Column`. *@partition_key_column_name* is **sysname**, with a default of `NULL`.

The value must be `NULL` unless *@partition_key_scheme* is `Column`. When *@partition_key_scheme* is `Column`, specify a nonempty column name.

#### [ @encoding = ] N'*encoding*'

Specifies the message encoding. *@encoding* is **sysname**, with a default of `JSON`, and can't be `NULL`.

*@encoding* can be one of the following values:

| Value | Description |
| --- | --- |
| `JSON` (default) | Encodes messages as native JSON. |
| `Binary` | Encodes messages as Avro binary. |

> [!NOTE]
> `Binary` encoding typically produces smaller events and offers better streaming performance than `JSON`. The size reduction and performance benefit depend on your data and workload.

## Return code values

`0` (success) or `1` (failure).

## Permissions

A user with `CONTROL` database permissions, **db_owner** database role membership, or **sysadmin** server role membership can execute this procedure.

## Examples

Use these examples to create a stream group for your platform.

### A. Create event stream group on Azure SQL Database

```sql
EXECUTE sys.sp_create_event_stream_group
    @stream_group_name = N'myStreamGroup',
    @destination_type = N'AzureEventHubs',
    @destination_location = N'myEventHubsNamespace.servicebus.windows.net:9093/myEventHubsInstance',
    @destination_credential = N'MyDatabaseScopedCredentialForCes';
```

### B. Create event stream group on Azure SQL Managed Instance or SQL Server 2025

```sql
EXECUTE sys.sp_create_event_stream_group
    @stream_group_name = N'myStreamGroup',
    @destination_type = N'AzureEventHubsApacheKafka',
    @destination_location = N'myEventHubsNamespace.servicebus.windows.net:9093/myEventHubsInstance',
    @destination_credential = N'MyDatabaseScopedCredentialForCes';
```

## Related content

- [What is change event streaming (preview)?](../track-changes/change-event-streaming/overview.md)
- [Configure change event streaming (preview)](../track-changes/change-event-streaming/configure.md)
- [sys.sp_create_change_event_stream_group (Transact-SQL)](sys-sp-create-change-event-stream-group-transact-sql.md)
