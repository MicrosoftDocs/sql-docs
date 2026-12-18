---
title: "Database Mail"
description: "Database Mail"
author: WilliamDAssafMSFT
ms.author: wiassaf
ms.date: 12/18/2026
ms.service: sql
ms.topic: concept-article
helpviewer_keywords:
  - "architecture [SQL Server], Database Mail"
  - "Database Mail [SQL Server], architecture"
  - "Database Mail [SQL Server], components"
ai-usage: ai-assisted
monikerRange: ">=sql-server-2017 || >=sql-server-linux-2017 || =azuresqldb-mi-current"
---
# Database Mail

[!INCLUDE [SQL Server SQL MI](../../includes/applies-to-version/sql-asdbmi.md)]

  Database Mail is an enterprise solution for sending e-mail messages from the [!INCLUDE[ssDEnoversion](../../includes/ssdenoversion-md.md)] or [Azure SQL Managed Instance](/azure/sql-database/sql-database-managed-instance-index). Your applications can send e-mail messages to users using Database Mail via an external SMTP server. The messages can contain query results, and can also include files from any resource on your network.  

> [!NOTE] 
> Database Mail is available in [!INCLUDE[ssDEnoversion](../../includes/ssdenoversion-md.md)] and [Azure SQL Managed Instance](/azure/sql-database/sql-database-managed-instance-index), but not in Azure SQL Database and elastic pools. For more information on using Database Mail in [!INCLUDE[ssazuremi-md](../../includes/ssazuremi-md.md)], see [Automate management tasks using SQL Agent jobs in Azure SQL Managed Instance](/azure/azure-sql/managed-instance/job-automation-managed-instance).

> [!IMPORTANT] 
> Microsoft Exchange Online is retiring Basic authentication for SMTP AUTH during January 2027. Database Mail doesn't support OAuth 2.0 authentication, which is a modern alternative authentication method recommended by Exchange Online. If you use Database Mail with Exchange Online and Basic authentication, review your configuration and evaluate alternative email delivery solutions to avoid disruption. For more information about the retirement, see [the Exchange Online SMTP AUTH Basic authentication deprecation announcement](https://techcommunity.microsoft.com/blog/exchange/reminder-smtp-auth-basic-authentication-will-be-disabled-by-default-soon/4583078).

<a id="Benefits"></a>

## Benefits of using Database Mail

 Database Mail is designed for reliability, scalability, security, and supportability.  

### Reliability

- Database Mail uses the standard Simple Mail Transfer Protocol (SMTP) to send mail. You can use Database Mail without installing an Extended MAPI client on the computer that runs [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)].  

- Process isolation. To minimize the impact on [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)], the component that delivers e-mail runs outside of [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)], in a separate process. [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] will continue to queue e-mail messages even if the external process stops or fails. The queued messages will be sent once the outside process or SMTP server comes online.  

- Failover accounts. A Database Mail profile allows you to specify more than one SMTP server. Should an SMTP server be unavailable, mail can still be delivered to another SMTP server.  

- Cluster support. Database Mail is cluster-aware and is fully supported on a cluster.  

### Scalability

- Background Delivery: Database Mail provides background, or asynchronous, delivery. When you call `sp_send_dbmail` to send a message, Database Mail adds a request to a [!INCLUDE[ssSB](../../includes/sssb-md.md)] queue. The stored procedure returns immediately. The external e-mail component receives the request and delivers the e-mail.  

- Multiple profiles: Database Mail allows you to create multiple profiles within a [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] instance. Optionally, you can choose the profile that Database Mail uses when you send a message.  

- Multiple accounts: Each profile can contain multiple failover accounts. You can configure different profiles with different accounts to distribute e-mail across multiple e-mail servers.  

- 64-bit compatibility: Database Mail is fully supported on 64-bit installations of [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)].  

### Security

- Off by default: To reduce the surface area of [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)], Database Mail stored procedures are disabled by default.  

   - To configure Database Mail, you must be a member of the **sysadmin** fixed server role.

- Mail Security: To send Database Mail, you must be a member of the **DatabaseMailUserRole** database role in the `msdb` database.  

- Profile security: Database Mail enforces security for mail profiles. You choose the `msdb` database users or groups that have access to a Database Mail profile. You can grant access to either specific users, or all users in `msdb`. A private profile restricts access to a specified list of users. A public profile is available to all users in a database.  

- Attachment size governor: Database Mail enforces a configurable limit on the attachment file size. You can change this limit by using the [sysmail_configure_sp](../system-stored-procedures/sysmail-configure-sp-transact-sql.md) stored procedure.  

- Prohibited file extensions: Database Mail maintains a list of prohibited file extensions. Users can't attach files with an extension that appears in the list. You can change this list by using sysmail_configure_sp.  

- Database Mail runs under the [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] Engine service account. To attach a file from a folder to an email, the [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] engine account should have permissions to access the folder with the file.  

### Supportability

- Integrated configuration: Database Mail maintains the information for e-mail accounts within [!INCLUDE[ssDEnoversion](../../includes/ssdenoversion-md.md)]. There's no need to manage a mail profile in an external client application. Database Mail Configuration Wizard provides a convenient interface for configuring Database Mail. You can also create and maintain Database Mail configurations using [!INCLUDE[tsql](../../includes/tsql-md.md)].  

- Logging. Database Mail logs e-mail activity to [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)], the Microsoft Windows Application event log, and to tables in the `msdb` database.  

- Auditing: Database Mail keeps copies of messages and attachments sent in the `msdb` database. You can easily audit Database Mail usage and review the retained messages.  

- Support for HTML: Database Mail allows you to send e-mail formatted as HTML.  

<a id="VisualElement"></a>

## Database mail architecture

 Database Mail is designed on a queued architecture that uses service broker technologies. When users execute `sp_send_dbmail`, the stored procedure inserts an item into the mail queue and creates a record that contains the e-mail message. Inserting the new entry in the mail queue starts the external Database Mail process (DatabaseMail.exe). The external process reads the e-mail information and sends the e-mail message to the appropriate e-mail server or servers. The external process inserts an item in the Status queue for the outcome of the send operation. Inserting the new entry in the status queue starts an internal stored procedure that updates the status of the e-mail message. Besides storing the sent, or unsent, e-mail message, Database Mail also records any e-mail attachments in the system tables. Database Mail views provide the status of messages for troubleshooting, and stored procedures allow for administration of the Database Mail queue.  

 :::image type="content" source="media/database-mail/database-mail.png" alt-text="Diagram of how the msdb system database sends messages to an SMTP mail server.":::  

<a id="ComponentsAndConcepts"></a>

## Introduction to Database Mail components

 Database Mail consists of the following main components:  

- Configuration and security components  

     Database Mail stores configuration and security information in the `msdb` database. Configuration and security objects create profiles and accounts used by Database Mail.  

- Messaging components  

     The `msdb` database acts as the mail-host database that holds the messaging objects that Database Mail uses to send e-mail. These objects include the `sp_send_dbmail` stored procedure and the data structures that hold information about messages.  

- Database Mail executable  

     The Database Mail executable is an external program that reads from a queue in the `msdb` database and sends messages to e-mail servers.  

- Logging and auditing components  

     Database Mail records logging information in the `msdb` database and the [!INCLUDE[msCoName](../../includes/msconame-md.md)] Windows Application event log.  

<a id="configuring-sql-agent-to-use-database-mail"></a>

### Configure SQL Agent to use Database Mail

 SQL Server Agent can be configured to use Database Mail. This is required for alert notifications and automatic notification when a job completes.  

> [!WARNING]  
> Individual job steps within a job can also send e-mail without configuring [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] Agent to use Database Mail. For example, a [!INCLUDE[tsql](../../includes/tsql-md.md)] job step can use Database Mail to send the results of a query to a list of recipients.  

 You can configure [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] Agent to send e-mail messages to predefined operators when:  

- An alert is triggered. Alerts can be configured to send e-mail notification of specific events that occur. For example, alerts can be configured to notify an operator of a particular database event or operating system condition that might need immediate action. For more information about configuring alerts, see [Alerts](/ssms/agent/alerts).  

- A scheduled task, such as a database backup or replication event, succeeds or fails. For example, you can use [!INCLUDE[ssNoVersion](../../includes/ssnoversion-md.md)] Agent Mail to notify operators if an error occurs during processing at the end of a month.  

To get started configuring SQL Agent to use Database Mail, see [Configure SQL Server Agent mail to use Database Mail](configure-sql-server-agent-mail-to-use-database-mail.md).

### Database mail with contained availability groups

 To use Database mail with contained availability groups, you must connect to the instance and enable the [Database Mail XPs (server configuration option)](../../database-engine/configure-windows/database-mail-xps-server-configuration-option.md) using the `sp_configure` system stored procedure. This step must be completed on all replicas in the contained availability group. 

 - If you attempt to enable the `sp_configure` option for database mail when connected to the contained availability group listener, you will receive the expected error: `Changes to server configuration options are not permitted in the connection to Contained Availability Group. Change connection to SQL Server instance level and retry the operation. (Microsoft SQL Server, Error: 5874)`

 After enabling the `Database Mail XPs` option on all replicas, connect to the contained availability group listener to continue with the database mail configuration, as described in [Select Configuration Task](configure-database-mail.md#select-configuration-task). This will ensure the database mail objects exist within the contained availability group and remain synchronized.

### TDS 8.0 support

[!INCLUDE [sssql25-md](../../includes/sssql25-md.md)] introduced [TDS 8.0](../security/networking/tds-8.md) support for Database Mail. The TDS 8.0 protocol provides enhanced security and encryption for data transmitted between SQL Server and client applications. This allows Database Mail to work in environments where TLS 1.3 encryption and TDS 8.0 are enforced.

<a id="troubleshooting"></a>

### Database Mail with Exchange Online

Microsoft Exchange Online is retiring Basic authentication for SMTP AUTH in January 2027. Database Mail doesn't support OAuth 2.0 authentication for SMTP connections, and you should consider alternative solutions.

To identify Database Mail accounts configured to use Basic authentication with Exchange Online, run the following query:

```sql
SELECT a.name AS account_name,
       s.servername AS smtp_server,
       s.port,
       s.enable_ssl,
       s.username
FROM msdb.dbo.sysmail_account AS a
JOIN msdb.dbo.sysmail_server AS s
    ON a.account_id = s.account_id
WHERE s.servername = 'smtp.office365.com'
    AND s.use_default_credentials = 0
    AND s.username IS NOT NULL
    AND s.username <> ''
```

Depending on your requirements, consider the following alternatives:
- Use a secure SMTP relay that handles modern authentication with Exchange Online on behalf of Database Mail. This approach typically doesn't require changes to existing application code or SQL Agent jobs.
- On SQL Server 2025 or Azure SQL Managed Instance with the **SQL Server 2025** or **Always-up-to-date** [update policy](/azure/azure-sql/managed-instance/update-policy), use [sp_invoke_external_rest_endpoint](../system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql.md) to invoke external email delivery services instead of Database Mail. This approach requires code changes and enabling the stored procedure, which is disabled by default.
- Move notification workflows outside the database engine using services such as Azure Logic Apps or Azure Functions.
- Use Azure Monitor alerts and action groups for operational notifications based on available metrics and logs.

When evaluating alternatives, consider authentication, network connectivity, message delivery reliability, and monitoring requirements. 
For Azure SQL Managed Instance, also consider outbound SMTP connectivity restrictions and the availability of external REST endpoint invocation.

## Troubleshoot

For troubleshooting Database Mail, visit:

- [Troubleshoot Database Mail issues](/troubleshoot/sql/tools/troubleshoot-database-mail-issues)
- [General database mail troubleshooting steps](database-mail-general-troubleshooting.md)
- [Database mail: Mail queued, not delivered](database-mail-mail-queued-not-delivered.md)
- [Common errors with database mail](database-mail-common-errors.md)

## Next step

> [!div class="nextstepaction"]
> [Configure database mail](configure-database-mail.md)

<a id="RelatedContent"></a>

## Related content

- [Configure SQL Server Agent mail to use Database Mail](configure-sql-server-agent-mail-to-use-database-mail.md)
- [Database Mail log and audits](database-mail-log-and-audits.md)
- [Automate management tasks using SQL Agent jobs in Azure SQL Managed Instance](/azure/azure-sql/managed-instance/job-automation-managed-instance)
