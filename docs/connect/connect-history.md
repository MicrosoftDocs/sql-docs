---
title: Driver History for Microsoft SQL Server
description: Learn how Microsoft's data access technologies for SQL Server evolved, from MDAC and SQL Server Native Client to the current drivers.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, vanto
ms.date: 12/08/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
---
# Driver history for Microsoft SQL Server

This article covers how Microsoft's data access technologies for SQL Server evolved and which driver replaces each older one. For the features that each current driver supports, see [Driver feature support matrix](driver-feature-matrix.md).

## ODBC

There are three generations of Microsoft ODBC drivers for SQL Server. The first "SQL Server" ODBC driver still ships with [Windows Data Access Components](#microsoft-or-windows-data-access-components). [SQL Server Native Client](#sql-server-native-client) followed, and was the ODBC driver for SQL Server 2005 through SQL Server 2012. Since SQL Server 2014, the [Microsoft ODBC Driver for SQL Server](#microsoft-odbc-driver-for-sql-server) gets new server features. Use ODBC Driver 18 for new applications.

### SQL Server Native Client

SQL Server Native Client (SNAC) was a stand-alone library for both OLE DB and ODBC. It was introduced with SQL Server 2005. Its last version, SQL Server Native Client 11.0, shipped with SQL Server 2012 through SQL Server 2019 and supports features up to SQL Server 2012. [!INCLUDE [snac-removed-oledb-and-odbc](../includes/snac-removed-oledb-and-odbc.md)]

For complete documentation of SQL Server Native Client, see [SQL Server Native Client Programming](../relational-databases/native-client/sql-server-native-client-programming.md).

### Microsoft ODBC Driver for SQL Server

The Microsoft ODBC Driver for SQL Server replaced SQL Server Native Client for ODBC after SQL Server 2012. ODBC Driver 18 is the current major version, and ODBC Driver 17 remains supported for applications that need version 17 behavior. For more information, see [Microsoft ODBC Driver for SQL Server](odbc/microsoft-odbc-driver-for-sql-server.md) and [Support lifecycle for Microsoft ODBC Driver for SQL Server](odbc/support-lifecycle.md).

## OLE DB

There are three generations of Microsoft OLE DB providers for SQL Server. The first, the Microsoft OLE DB Provider for SQL Server (SQLOLEDB), still ships with [Windows Data Access Components](#microsoft-or-windows-data-access-components) and doesn't get new features. [SQL Server Native Client](#sql-server-native-client) followed with its OLE DB provider (SQLNCLI), which shipped with SQL Server 2005 through SQL Server 2019. Microsoft [deprecated OLE DB in 2011](/archive/blogs/sqlnativeclient/microsoft-is-aligning-with-odbc-for-native-relational-data-access), then [undeprecated it in 2017 and announced a new driver](/archive/blogs/sqlnativeclient/announcing-the-new-release-of-ole-db-driver-for-sql-server). That driver is the [Microsoft OLE DB Driver for SQL Server](oledb/oledb-driver-for-sql-server.md) (MSOLEDBSQL). OLE DB Driver 19 is the current major version. Use it for new applications.

## ADO.NET

ADO.NET is a set of classes for accessing relational and non-relational data sources. It was introduced with .NET Framework and continues in .NET. SqlClient is the ADO.NET data provider for SQL Server and Azure SQL.

### System.Data.SqlClient

System.Data.SqlClient is part of .NET Framework, and it also shipped as a NuGet package for .NET Core and .NET. Feature development stopped in 2019, when SqlClient moved to its own package outside of .NET.

In August 2024, Microsoft [announced the deprecation of the System.Data.SqlClient package](https://techcommunity.microsoft.com/blog/sqlserver/announcement-system-data-sqlclient-package-is-now-deprecated/4227205). The package supported .NET up to .NET 8, and .NET 8 support ended in November 2026. System.Data.SqlClient in .NET Framework receives only critical security updates. Use [Microsoft.Data.SqlClient](#microsoftdatasqlclient) for new development, and migrate existing applications to it.

### Microsoft.Data.SqlClient

[Introduced in 2019](https://devblogs.microsoft.com/dotnet/introducing-the-new-microsoftdatasqlclient/), Microsoft.Data.SqlClient is the actively developed ADO.NET data provider for SQL Server. It supports .NET and .NET Framework applications. For more information, see [Microsoft ADO.NET for SQL Server and Azure SQL Database](ado-net/microsoft-ado-net-sql-server.md) and [SqlClient driver support lifecycle](ado-net/sqlclient-driver-support-lifecycle.md).

## JDBC

### Microsoft JDBC Driver for SQL Server

Microsoft released its first JDBC driver for SQL Server 2000 in 2002, and open-sourced the Microsoft JDBC Driver for SQL Server in 2016. Microsoft continues to develop and maintain it. For the latest information, including how to download the driver, see [Overview of the JDBC driver](jdbc/overview-of-the-jdbc-driver.md).

## PHP

### Microsoft Drivers for PHP for SQL Server

Introduced in 2009 as an open-source project, the Microsoft Drivers for PHP for SQL Server continue to be developed and maintained. For the latest information, including how to download the PHP driver, see [Microsoft Drivers for PHP for SQL Server](php/microsoft-php-driver-for-sql-server.md).

## Node.js

### Tedious

Tedious is the open-source Node.js driver for SQL Server, and Microsoft contributes to it. To report issues, request features, or contribute, use the [tediousjs/tedious](https://github.com/tediousjs/tedious) repository. For more information, see [Node.js driver for Microsoft SQL - Tedious](node-js/tedious/node-js-driver-for-sql-server.md).

## Python

### mssql-python

mssql-python is Microsoft's Python driver for SQL Server. Version 1.0 released in November 2025. It connects without an external driver manager. Use mssql-python for new applications. For more information, see [Microsoft Python Driver for SQL Server - mssql-python](python/mssql-python/python-sql-driver-mssql-python.md).

### pyodbc

pyodbc is an open-source Python module that connects through an ODBC driver, such as the Microsoft ODBC Driver for SQL Server. Microsoft contributed to pyodbc in the past but no longer does. Use pyodbc when you need a feature that mssql-python doesn't support yet, such as Always Encrypted or MARS. For more information, see the [pyodbc wiki](https://github.com/mkleehammer/pyodbc/wiki).

## Go

### go-mssqldb

go-mssqldb started as the open-source `denisenkom/go-mssqldb` project. Microsoft forked it to `microsoft/go-mssqldb` and published its first release, v0.16.0, in August 2022. Microsoft maintains the driver and accepts community contributions. For more information, see [Microsoft go-mssqldb Driver for SQL Server](golang/microsoft-go-mssqldb-driver.md).

## Microsoft or Windows Data Access Components

Windows ships and supports Microsoft Data Access Components (MDAC) and Windows Data Access Components (WDAC) for application backward compatibility. They aren't part of the current SQL Server technology stack. MDAC and WDAC components don't get new features. Use the current drivers in this article for new application development.

For the purposes of this article, you can divide the MDAC and WDAC stack into the following components, based on technology and products:

- **ADO** (including ADOMD and ADOX)
- **OLE DB** (including OLE DB Core Services, SQL Server OLE DB Provider, Oracle OLE DB Provider, OLE DB Provider for ODBC Drivers, Data Shape Provider, and Remote Data Provider)
- **ODBC** (including ODBC Driver Manager, SQL ODBC Driver, and Oracle ODBC Driver)

<a id="mdacwdac-components"></a>

### MDAC and WDAC components

MDAC and WDAC include these components:

- **ODBC:** The Microsoft Open Database Connectivity (ODBC) interface is a C programming-language interface that allows applications to access data from different kinds of Database Management Systems (DBMS). Applications that use this API are limited to accessing relational data sources only.
- **OLE DB:** OLE DB is a set of COM interfaces for accessing data in different kinds of data stores. OLE DB providers exist for accessing data in databases, file systems, message stores, directory services, workflow, and document stores.
- **ADO:** ActiveX Data Objects (ADO) provides a high-level programming model. Although a little less performant than coding to OLE DB or ODBC directly, ADO is straightforward to learn and use. It can be used from script languages, such as Microsoft Visual Basic Scripting Edition (VBScript) or Microsoft JScript.
- **ADOMD:** ADO Multi-Dimensional (ADOMD) is to be used with multidimensional data providers such as Microsoft OLAP Provider, also known as Microsoft Analysis Services Provider. No major feature enhancements have been made to it since MDAC 2.0.
- **ADOX:** ADO Extensions for DDL and Security (ADOX) enable the creation and modification of definitions of a database, table, index, or stored procedure. You can use ADOX with any provider. The Microsoft Jet OLE DB Provider provides full support for ADOX, while the Microsoft SQL Server OLE DB Provider provides limited support.
- **Microsoft SQL Server Network Libraries:** The SQL Server Network Libraries allow SQLOLEDB and SQLODBC to communicate with the SQL Server database. The following SQL Server Network Libraries are deprecated in MDAC and WDAC releases: Banyan Vines, AppleTalk, ServerNet, IPX/SPX, Giganet, and RPC. TCP/IP and Named Pipes remain supported and are available on 64-bit Windows.
- **MSDASQL:** The Microsoft OLE DB Provider for ODBC (MSDASQL) allows applications that are built on OLE DB and ADO (which uses OLEDB internally) to access data sources through an ODBC driver. MSDASQL is an OLEDB provider that connects to ODBC, instead of a database. It's meant as a bridge from OLE DB to an ODBC driver when no direct OLE DB provider exists for a data source. MSDASQL ships with the Windows operating system, and Windows Server 2008 and Vista SP1 were the first Windows releases to include a 64-bit version of the technology.

<a id="deprecated-mdacwdac-components"></a>

### Deprecated MDAC and WDAC components

These components are still supported in the current release of MDAC and WDAC, but they might be removed in future releases. Use current alternatives for new applications. When you upgrade or modify existing applications, remove any dependency on these components.

- **SQLOLEDB:** The Microsoft OLE DB Provider for SQL Server (SQLOLEDB), which supports access to Microsoft SQL Server, is deprecated. Its connectivity to future versions of SQL Server might not be supported. New applications should use the Microsoft OLE DB Driver for SQL Server (MSOLEDBSQL), which supports new SQL Server features. Existing applications should migrate to the Microsoft OLE DB Driver for SQL Server as well for better performance, reliability, and supportability. For more information, see [Updating an Application to OLE DB Driver for SQL Server from MDAC](oledb/applications/updating-an-application-to-oledb-driver-for-sql-server-from-mdac.md).
- **SQLODBC:** The Microsoft SQL Server ODBC Driver (SQLODBC), which supports access to Microsoft SQL Server, is deprecated. Its connectivity to future versions of SQL Server might not be supported. New applications should use the Microsoft ODBC Driver for SQL Server on Windows, which supports new SQL Server features. Existing applications should migrate to the Microsoft ODBC Driver for SQL Server as well for better performance, reliability, and supportability. For relevant information, see [Updating an Application to SQL Server Native Client from MDAC](../relational-databases/native-client/applications/updating-an-application-to-sql-server-native-client-from-mdac.md).
- **Microsoft Jet Database Engine 4.0:** Starting with version 2.6, MDAC no longer contains Jet components. In other words, MDAC 2.6, 2.7, and 2.8 don't contain Microsoft Jet, the Microsoft Jet OLE DB Provider, the ODBC Desktop Database Drivers, or Jet Data Access Objects (DAO).

  There's no 64-bit version of the Jet Database Engine, the Jet OLEDB Driver, the Jet ODBC Drivers, or Jet DAO available. For more information, see [Microsoft OLE DB Provider for Jet and Jet ODBC driver are available in 32-bit versions only](/troubleshoot/microsoft-365-apps/access/jet-odbc-driver-available-32-bit-version). On 64-bit versions of Windows, 32-bit Jet runs under the Windows WOW64 subsystem. For more information on WOW64, see [WOW64 implementation details](/windows/desktop/WinProg64/wow64-implementation-details). Native 64-bit applications can't communicate with the 32-bit Jet drivers running in WOW64.

  Instead of Microsoft Jet, Microsoft recommends using [Microsoft SQL Server Express Edition](https://www.microsoft.com/sql-server/sql-server-editions-express) when developing new, non-Microsoft Access applications requiring a relational data store. These new or converted Jet applications can continue to use Jet with the intention of using Microsoft Office 2003 and earlier files (.mdb and .xls) for non-primary data storage. However, for these applications, you should plan to migrate from Jet to the Microsoft Access Database Engine. You can [download the Microsoft Access Database Engine](https://www.microsoft.com/download/details.aspx?id=54920), which allows you to read from and write to pre-existing files in either Office 2003 (.mdb and .xls) or the Office 2007 (`*.accdb`, `*.xlsm`, `*.xlsx` and `*.xlsb`) file formats.

  > [!IMPORTANT]  
  > Read the 2007 Office System End User License Agreement for specific usage limitations.

  > [!NOTE]  
  > SQL Server applications can also access the 2007 Office System, and earlier, files from SQL Server heterogeneous data connectivity and Integrations Services capabilities as well, via the 2007 Office System Driver. Additionally, 64-bit SQL Server applications can access to 32-bit Jet and 2007 Office System files by using 32-bit SQL Server Integration Services (SSIS) on 64-bit Windows.

- **Microsoft OLE DB Provider for Data Shaping (MSDADS):** With MSDADS, you can create hierarchical relationships between keys, fields, or rowsets in an application. No major feature enhancements have been made since MDAC 2.1. This Provider has been deprecated. Microsoft recommends that you use XML, instead of MSDADS.
- **Oracle ODBC and Oracle OLE DB:** The Microsoft Oracle ODBC Driver (Oracle ODBC) and Microsoft OLE DB Provider for Oracle (Oracle OLE DB) provide access to Oracle database servers. They're built by using Oracle Call Interface (OCI) version 7 and provide full support for Oracle 7. Also, it uses Oracle 7 emulation to provide limited support for Oracle 8 databases. Oracle no longer supports applications that use OCI version 7 calls. These technologies are deprecated. If you're using Oracle data sources, you should migrate to Oracle-supplied driver and provider.
- **Remote Data Services (RDS):** RDS is a proprietary Microsoft mechanism for accessing remote ADO Recordset objects across the Internet or an Intranet. RDS is deprecated, and no major feature enhancements have been made to RDS since MDAC 2.1. .NET Framework, with its SOAP capabilities, replaces RDS components. [Windows 8 removed the RDS server components](/windows/win32/w8cookbook/remote-data-service-server-components-are-removed-in-windows-8).
- **Jet Replication Objects (JRO):** JRO is deprecated. JRO is used within ADO with Jet (\*.mdb) databases to create and compress Jet Databases (.mdb's) and perform Jet Replication Management. MDAC 2.7 was its last release. JRO isn't available on 64-bit Windows. JRO isn't supported in the Microsoft Access 2007 file format (\*.accdb).
- **16-bit ODBC Support:** If you're using 16-bit applications, you should migrate to a 32-bit application. 16-bit functionality is deprecated and is being removed from 64-bit operating systems. For more information, see [64-bit versions of Windows don't support 16-bit components, 16-bit processes, or 16-bit applications](/troubleshoot/windows-client/application-management/x64-windows-not-support-16-bit-programs).
- **OLEDB Simple Provider (MSDAOSP):** OLEDB Simple Provider offers a framework for quickly building OLE DB providers over simple data. MSDAOSP is deprecated.
- **ODBC Cursor Library:** ODBC Cursor Library (ODBCCR32.dll) provides limited client-side data cursors. ODBC Cursor Library has been deprecated; your application can use server-side cursor implementations as a replacement.
- **OLE DB Out-of-Process Interface Remoting:** OLEDB Interface remoting (msdaps.dll) was an attempt to allow OLE DB providers to run out of process. OLEDB Out-of-Process Interface remoting is deprecated.
- **AppleTalk and Banyan Vines SQL Network Libraries:** The Banyan Vines, AppleTalk, ServerNet, IPX/SPX, Giganet, and RPC SQL network libraries are deprecated. If you're using any of these technologies, you should modify your applications to use one of the other network libraries, such as TCP/IP and Named Pipe.

<a id="mdacwdac-releases"></a>

### MDAC and WDAC releases

The following list describes the supportability of past MDAC and WDAC releases, starting with the earliest.

- **MDAC 1.5, MDAC 2.0, and MDAC 2.1:** These versions of MDAC were independent releases that were released through the Microsoft Windows NT Option Pack, the Microsoft Windows Platform SDK, or the MDAC Web site. These versions of MDAC are no longer supported.
- **MDAC 2.5:** This version of MDAC was included with the Windows 2000 operating system. Service packs of MDAC 2.5 were included with corresponding Windows 2000 service packs.
- **MDAC 2.6:** MDAC 2.6 RTM, SP1, and SP2 were included with Microsoft SQL Server 2000 RTM, SP1, and SP2, respectively. Additionally, these MDAC service packs were released to the MDAC Web site following the Microsoft SQL Server 2000 service-pack release schedule. You can install this version of MDAC and its service packs on Windows 2000, Windows Millennium Edition, Windows NT, Windows 95, and Windows 98 platforms. This version of MDAC no longer is supported.
- **MDAC 2.7:** This version of MDAC was included with the Microsoft Windows XP RTM and SP1 operating systems. You can install this version of MDAC and its service packs on Windows 2000, Windows Millennium, Windows NT, and Windows 98 platforms. You can install this version on the Windows XP platform only through the operating system or its services packs. This version of MDAC no longer is supported.
- **MDAC 2.8:** This version of MDAC was included with Windows Server 2003 and Windows XP SP2 and later. You also can install this version of MDAC and its service packs on Windows 2000.

  - The 32-bit version of MDAC 2.8 also was released to the MDAC Web site at the same time that Windows Server 2003 was released to the customer.
  - The 64-bit version of MDAC 2.8 was released with the 64-bit version of Windows Server 2003 and Windows XP.

- **Windows Data Access Components (WDAC):** MDAC changed its name to WDAC - "Windows Data Access Components" starting with Windows Vista and Windows Server 2008. WDAC is included as part of the operating system and isn't available separately for redistribution. Serviceability for WDAC is subject to the life cycle of the operating system.

  32-bit and 64-bit versions of WDAC are released with the 32-bit and 64-bit versions of the Windows operating systems, respectively.

## SQL Server versions and ODBC and OLE DB drivers

The following table shows SQL Server versions over time and the corresponding ODBC and OLE DB drivers that shipped with each SQL Server version.

| SQL Server version | ODBC driver | OLE DB provider | Notes |
| --- | --- | --- | --- |
| SQL Server 2000 | SQL Server ODBC Driver (legacy) | SQL Server OLE DB Provider (legacy) | Deprecated |
| SQL Server 2005 | SQL Native Client (SNAC 2005) | SQL Native Client (SNAC 2005) | Introduced SNAC |
| SQL Server 2008 / R2 | SQL Native Client (SNAC 2008) | SQL Native Client (SNAC 2008) | Updated SNAC |
| SQL Server 2012 | SQL Native Client 11.0 | SQL Native Client 11.0 | Last version of SNAC |
| SQL Server 2014 | Microsoft ODBC Driver 11 for SQL Server | SQL Native Client 11.0 (deprecated) | SNAC/OLE DB deprecated |
| SQL Server 2016 | Microsoft ODBC Driver 13 | SQL Native Client 11.0 (deprecated) | ODBC maintained, OLE DB deprecated |
| SQL Server 2017 | Microsoft ODBC Driver 13 | SQL Native Client 11.0 (deprecated) | OLE DB deprecated |
| SQL Server 2019 | Microsoft ODBC Driver 17 | Microsoft OLE DB Driver 18 (MSOLEDBSQL) | OLE DB undeprecated/reintroduced<br />Actively maintained |
| SQL Server 2022 | Microsoft ODBC Driver 17 | Microsoft OLE DB Driver 18 (MSOLEDBSQL) | Actively maintained |
| SQL Server 2025 | Microsoft ODBC Driver 18 | Microsoft OLE DB Driver 19 (MSOLEDBSQL19) | Actively maintained |

Keep the drivers that ship with SQL Server installed. Various SQL Server components use them for connectivity. Examples of such components include Linked Servers, Replication, SQL Server Agent, Database Mail, Polybase, and others.

## Obsolete data access technologies

Obsolete technologies are technologies that haven't been enhanced or updated in several product releases and that will be excluded from future product releases. Don't use these technologies when you write new applications. When you modify existing applications that are written by using these technologies, consider migrating those applications to ADO.NET or another current technology.

The following components are considered obsolete:

- **DB-Library:** DB-Library is a SQL Server-specific programming model that includes C APIs. There have been no feature enhancements to the DB-Library since SQL Server 6.5. Its final release was with SQL Server 2000, and it won't be ported to the 64-bit Windows operating system.
- **Embedded SQL (E-SQL):** E-SQL is a SQL Server-specific programming model that enables Transact-SQL statements to be embedded in Visual C code. No feature enhancements have been made to the E-SQL since SQL Server 6.5. Its final release was with SQL Server 2000, and it won't be ported to the 64-bit Windows operating system.
- **Data Access Objects (DAO):** DAO provides access to JET (Access) databases. This API can be used from Microsoft Visual Basic, Microsoft Visual C++, and scripting languages. It was included with Microsoft Office 2000 and Office XP. DAO 3.6 is the final version of this technology. It won't be available on the 64-bit Windows operating system.
- **Remote Data Objects (RDO):** RDO was designed specifically to access remote ODBC relational data sources, and made it easier to use ODBC without complex application code. It was included with Microsoft Visual Basic versions 4, 5, and 6. RDO version 2.0 was the final version of this technology.
- **System.Data.OracleClient:** System.Data.OracleClient provides access to Oracle database servers. It was built by using Oracle Call Interface (OCI) version 7 and originally provided full support for Oracle 7. It uses Oracle 7 emulation to provide limited support for Oracle 8i databases. Oracle no longer supports applications that use OCI version 7 calls. As a result, System.Data.OracleClient isn't officially supported for use against Oracle 9i or later. These technologies are deprecated. If you're using Oracle data sources, you should migrate to the Oracle Data Provider for .NET (ODP.NET) that is supported with the version of Oracle Server being used. The System.Data.OracleClient namespace was officially deprecated in .NET Framework 4.0 and is no longer maintained.

[!INCLUDE [get-help-options](../includes/paragraph-content/get-help-options.md)]
