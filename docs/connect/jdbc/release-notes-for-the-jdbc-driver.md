---
title: Release Notes
description: This article lists the releases of the Microsoft JDBC Driver for SQL Server. For each release version, the changes are named and described.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, machavan, sunilbs
ms.date: 11/30/2026
ai-usage: ai-assisted
ms.service: sql
ms.subservice: connectivity
ms.topic: release-notes
ms.custom:
  - sfi-ropc-nochange
  - references_regions
---
# Release notes for the Microsoft JDBC Driver for SQL Server

This article lists the releases of the *Microsoft JDBC Driver for SQL Server*. For each release version, the changes are named and described.

<a id="136"></a>

## 13.6

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2390401)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2390232)**

Release number: 13.6.3  
Released: November 27, 2026

If you need to download the driver in a language other than the one detected for you, use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x40a)

### 13.6 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 13.6. | &bull; &nbsp; [GitHub, 13.6.3](https://github.com/microsoft/mssql-jdbc/releases/tag/v13.6.3)<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| JDBC API support depends on the selected artifact. | The `mssql-jdbc-13.6.3.jre8.jar` artifact supports JDBC 4.2 on Java 8. The `mssql-jdbc-13.6.3.jre11.jar` artifact provides JDBC 4.3 partial compatibility on Java 11 and later supported runtimes. |
| Compatible with Java Development Kit (JDK) versions 26.0, 25.0, 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 13.6 for SQL Server is now compatible with Java Development Kit (JDK) version 26.0 in addition to JDK 25.0, 21.0, 17.0, 11.0, and 1.8. |

### 13.6 releases

Release number: 13.6.3  
Released: November 27, 2026

Fixed issues in 13.6.3:

- Fixed an internal prepared statement leak in `DatabaseMetaData.getIndexInfo()`. The method now closes the statement it uses to query index metadata, preventing unclosed statements and their server resources from accumulating when you repeatedly call `getIndexInfo()` on long-lived connections. [GitHub PR #3097](https://github.com/microsoft/mssql-jdbc/pull/3097).
- Fixed update counts and exception types for `executeBatch()` and `executeLargeBatch()` with `prepareMethod=none` and the direct execution path of `scopeTempTablesToConnection`. For entries containing a single data manipulation language (DML) statement, successful execution returns the server's update count, including zero and multi-row counts, instead of always returning `1`. Recoverable batch errors throw `BatchUpdateException` with the collected counts. For conditional or multi-statement entries, counts follow the order of server results rather than batch entries. Don't use these count positions to choose parameter sets to retry. Use `prepareMethod=prepexec` when you need per-entry counts. [GitHub PR #3102](https://github.com/microsoft/mssql-jdbc/pull/3102).
- Fixed missed SQL errors and premature result processing in direct prepared-statement batches. The driver continues reading after conditional statement completions and after the count array is full, so later recoverable database errors surface through `BatchUpdateException`. Entries that return result sets are rejected, and errors encountered while consuming those rows are reported. The connection remains usable after recoverable errors. Session loss, transaction rollback, timeout, and cancellation can interrupt response processing and propagate `SQLServerException` instead. A `BatchUpdateException` doesn't mean earlier database changes were rolled back. [GitHub PR #3114](https://github.com/microsoft/mssql-jdbc/pull/3114).

For more information about execution differences from `prepareMethod=prepexec`, see [Direct execution and parity limitations](setting-the-connection-properties.md#direct-execution-and-parity-limitations) and [Direct batch update counts and errors](setting-the-connection-properties.md#direct-batch-update-counts-and-errors).

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2390401)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2390232)**

If you need to download the driver in a language other than the one detected for you, use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2390401&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2390232&clcid=0x40a)

Release number: 13.6.2  
Released: November 2, 2026

Fixed issues in 13.6.2:

- Fixed non-Unicode string literals in direct SQL execution when `sendStringParametersAsUnicode=false`. Character values remain character literals instead of being formatted as binary literals, preserving **varchar** semantics and conversion behavior for applications using `prepareMethod=none` without changing normal prepared execution. [GitHub PR #3076](https://github.com/microsoft/mssql-jdbc/pull/3076).
- Added remote procedure call (RPC) execution support for direct stored procedure calls with `prepareMethod=none`, including safe handling of temporal and decimal arguments. This prevents invalid `EXECUTE` argument formatting and improves compatibility for direct stored procedure execution. [GitHub PR #3085](https://github.com/microsoft/mssql-jdbc/pull/3085).
- Fixed direct SQL execution with parameters that can't be safely inlined, such as streams, readers, SQLXML, output parameters, table-valued parameters, and subnormal `Double` values. Before submitting the statement, the driver switches to an unprepared `sp_executesql` RPC without creating or caching a prepared handle. For batches, the driver switches the whole batch before any entries execute. Statements whose parameters can be inlined are unchanged. [GitHub PR #3086](https://github.com/microsoft/mssql-jdbc/pull/3086).

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2387620)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2387415)**

If you need to download the driver in a language other than the one detected for you, use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2387620&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2387415&clcid=0x40a)

Release number: 13.6.1  
Released: October 14, 2026

Fixed issues in 13.6.1:

- Fixed callable statement execution with `prepareMethod=none` by rendering stored procedure arguments as literals valid in `EXECUTE` argument lists. Ordinary statements without a detected procedure call retain typed expression formatting for temporal, decimal, and other parameter types. In scripts beginning with `EXEC` or `EXECUTE`, procedure-argument formatting also applies to parameters in later statements. [GitHub PR #3070](https://github.com/microsoft/mssql-jdbc/pull/3070).

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2384388)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2384261)**

If you need to download the driver in a language other than the one detected for you, use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2384388&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2384261&clcid=0x40a)

Release number: 13.6.0  
Released: September 10, 2026

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2378970)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.6.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2379145)**

If you need to download the driver in a language other than the one detected for you, use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2378970&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2379145&clcid=0x40a)

### New features in 13.6

| Feature | Details |
| --- | --- |
| Enhanced routing for Azure SQL Hyperscale reader endpoints | Added TDS feature negotiation and environment-change handling to route connections across named replicas while preserving the routed database name. [GitHub PR #2935](https://github.com/microsoft/mssql-jdbc/pull/2935). |
| Java 26 support | Added support for building and testing the driver on JDK 26. [GitHub PR #2939](https://github.com/microsoft/mssql-jdbc/pull/2939). |
| Default transaction isolation connection property | Added `defaultTransactionIsolation` to set `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`, or `SNAPSHOT` when a connection is established. [GitHub PR #2918](https://github.com/microsoft/mssql-jdbc/pull/2918). |
| Cross-driver connection string aliases | Added case-insensitive aliases for six common connection properties: `uid`, `trusted_connection`, `app`, `connectTimeout`, `columnEncryption`, and `quotedId`. Existing JDBC property names continue to work unchanged. [GitHub PR #3011](https://github.com/microsoft/mssql-jdbc/pull/3011). |
| Parameter length hints | Added `ISQLServerPreparedStatement.defineParameterType` and length handling in the four-argument `setObject` overload for character and binary parameters. Tighter parameter declarations can reduce SQL Server memory grants. [GitHub PR #2960](https://github.com/microsoft/mssql-jdbc/pull/2960). |
| Nanosecond performance callback timing | Added an option for `PerformanceLogCallback` to report timing with nanosecond granularity. Millisecond timing remains the default. [GitHub PR #2944](https://github.com/microsoft/mssql-jdbc/pull/2944). |
| SQL context in performance callbacks | Added `getCurrentUserSql()` and `getCurrentStatementType()` to `PerformanceLogCallback`. [GitHub PR #2965](https://github.com/microsoft/mssql-jdbc/pull/2965). |
| Application name in performance callbacks | Added `getCurrentApplicationName()` to `PerformanceLogCallback` so applications can identify the connection or pool that produced an event by its `applicationName` property. [GitHub PR #3018](https://github.com/microsoft/mssql-jdbc/pull/3018). |

### Changes in 13.6

| Change | Details |
| --- | --- |
| `setObject` parameter length hints | For supported character and binary target types, the four-argument `setObject` overload treats a positive `scaleOrLength` value as an advisory hint. The driver widens an undersized hint to the actual value length and ignores nonpositive hints. `defineParameterType()` remains an enforced declaration. Length validation now measures `varchar` and `char` values in bytes, preventing silent truncation of multibyte values when `sendStringParametersAsUnicode=false`. [GitHub PR #2960](https://github.com/microsoft/mssql-jdbc/pull/2960), [GitHub PR #3026](https://github.com/microsoft/mssql-jdbc/pull/3026). |
| Vector TVP capability validation | The driver now validates negotiated vector support before writing table-valued parameter column metadata. It rejects FLOAT16 vectors on vector version 1 connections and native vector values when `vectorTypeSupport=off`. [GitHub PR #2997](https://github.com/microsoft/mssql-jdbc/pull/2997). |
| Always Encrypted enclave attestation validation | Strengthened VSM/HGS enclave attestation validation. [GitHub PR #2993](https://github.com/microsoft/mssql-jdbc/pull/2993). |
| JNDI references omit sensitive properties | `SQLServerDataSource.getReference()` no longer includes sensitive connection properties in emitted JNDI references. [GitHub PR #2992](https://github.com/microsoft/mssql-jdbc/pull/2992). |
| SQLXML secure processing | Enabled secure-processing and DTD/external-entity protections for the `SAXSource` and `StAXSource` paths in `SQLServerSQLXML`, matching the existing `DOMSource` protections. [GitHub PR #2915](https://github.com/microsoft/mssql-jdbc/pull/2915). |
| Active Directory Interactive callback hardening | Changed the interactive authentication callback to use the `form_post` response mode. [GitHub PR #2956](https://github.com/microsoft/mssql-jdbc/pull/2956). |
| Kerberos JAAS configuration handling | The `java.security.auth.login.config` system property must resolve to a local file path or `file:` URI. Remote configuration sources are rejected before Kerberos authentication begins. [GitHub PR #2961](https://github.com/microsoft/mssql-jdbc/pull/2961). |
| Deferred initialization of configurable classes | User-supplied classes are validated before static initialization for properties such as `trustManagerClass`, `socketFactoryClass`, and `accessTokenCallbackClass`. [GitHub PR #2914](https://github.com/microsoft/mssql-jdbc/pull/2914). |
| Reflective class-name validation | Values for properties that load custom classes, including `trustManagerClass`, `socketFactoryClass`, and `accessTokenCallbackClass`, must be valid Java binary class names. Invalid values now fail before the driver attempts to load the class. [GitHub PR #3004](https://github.com/microsoft/mssql-jdbc/pull/3004). |
| Result set read-path optimization | Reduced allocations while reading result sets and added fast paths for common string, `DECIMAL`, `NUMERIC`, `MONEY`, and `SMALLMONEY` values. [GitHub PR #2974](https://github.com/microsoft/mssql-jdbc/pull/2974), [GitHub PR #2975](https://github.com/microsoft/mssql-jdbc/pull/2975), [GitHub PR #2991](https://github.com/microsoft/mssql-jdbc/pull/2991). |
| Reduced disabled-logging overhead | Guarded external entry and exit logging across the driver to avoid unnecessary work when `FINER` logging is disabled. [GitHub PR #2955](https://github.com/microsoft/mssql-jdbc/pull/2955). |
| Bulk copy table-name validation | Destination table names in `SQLServerBulkCopy` and prepared-statement batch inserts that use bulk copy are now safely escaped as multipart identifiers. Existing valid unquoted, bracketed, schema-qualified, and database-qualified names continue to work. [GitHub PR #3020](https://github.com/microsoft/mssql-jdbc/pull/3020). |
| XA component packaging | The legacy `sqljdbc_xa.dll` is no longer included in the driver package. XA distributed transactions use the built-in extended stored procedures available in SQL Server 2017 CU16 and later, enabled by running `EXEC sp_sqljdbc_xa_install`. [GitHub PR #3017](https://github.com/microsoft/mssql-jdbc/pull/3017). |
| JDBC 4.3 support wording | Clarified that the JRE 11 and later artifacts are built against the JDBC 4.3 API with partial support. [GitHub PR #2967](https://github.com/microsoft/mssql-jdbc/pull/2967). |
| Dependency updates | Updated optional `azure-identity` and `azure-security-keyvault-keys` dependencies. Updated Bouncy Castle to 1.84 and `azure-core-http-netty` to 1.16.6, which resolves Netty 4.1.137.Final, to address security vulnerabilities. [GitHub PR #2984](https://github.com/microsoft/mssql-jdbc/pull/2984), [GitHub PR #3021](https://github.com/microsoft/mssql-jdbc/pull/3021). |

### Fixes in 13.6

| Fix | Details |
| --- | --- |
| PLP chunk-size overflow | Prevented integer overflow when reading unsigned 32-bit PLP chunk sizes. [GitHub PR #2916](https://github.com/microsoft/mssql-jdbc/pull/2916). |
| Federated authentication login timeout | Ensured `loginTimeout` bounds socket I/O during federated authentication when `socketTimeout` is unset. [GitHub PR #2927](https://github.com/microsoft/mssql-jdbc/pull/2927). |
| User-agent construction | Populated unavailable user-agent fields with `Unknown` so runtime exceptions during environment-data collection don't produce malformed telemetry. [GitHub PR #2926](https://github.com/microsoft/mssql-jdbc/pull/2926). |
| Index metadata ordinal positions | Corrected `getIndexInfo()` ordinal positions for included and columnstore index columns. [GitHub PR #2943](https://github.com/microsoft/mssql-jdbc/pull/2943). |
| Multi-statement prepared update counts | Restored intermediate update counts from multi-statement prepared-statement execution. [GitHub PR #2941](https://github.com/microsoft/mssql-jdbc/pull/2941). |
| Prepared-statement parameter markers | Removed extra whitespace around generated parameter markers. [GitHub PR #2958](https://github.com/microsoft/mssql-jdbc/pull/2958). |
| Always Encrypted enclave CEK caching | Routed enclave column encryption key lookups through `SQLServerSymmetricKeyCache` to avoid repeated key-store requests. [GitHub PR #2964](https://github.com/microsoft/mssql-jdbc/pull/2964). |
| Socket and I/O exception chains | Preserved the original exception cause in socket and I/O error paths. [GitHub PR #2970](https://github.com/microsoft/mssql-jdbc/pull/2970). |
| `SQLServerError` serialization | Prevented infinite recursion and `StackOverflowError` when frameworks serialize `SQLServerError` as a bean. [GitHub PR #2971](https://github.com/microsoft/mssql-jdbc/pull/2971). |
| Android TLS handshake | Prevented login TLS handshake hangs with the Conscrypt security provider on Android. [GitHub PR #2980](https://github.com/microsoft/mssql-jdbc/pull/2980). |
| Custom access-token callback errors | Preserved the original exception when a custom `accessTokenCallbackClass` fails, improving diagnostic details. [GitHub PR #2990](https://github.com/microsoft/mssql-jdbc/pull/2990). |
| Named callable-statement parameter scale and length | Preserved the scale or length supplied to named `SQLServerCallableStatement.setObject` overloads for temporal values, streams, and vectors, including when Always Encrypted is enabled. [GitHub PR #2998](https://github.com/microsoft/mssql-jdbc/pull/2998). |
| Generated keys for tables without identity columns | `getGeneratedKeys()` now returns an empty result set when a statement doesn't generate an identity value, instead of returning a row containing `null`. [GitHub PR #3002](https://github.com/microsoft/mssql-jdbc/pull/3002). |
| Managed identity credential recovery | Failed cached credentials are evicted for `ActiveDirectoryManagedIdentity` and `ActiveDirectoryDefault` authentication, allowing a later token request to recover without restarting the JVM. [GitHub PR #3003](https://github.com/microsoft/mssql-jdbc/pull/3003). |
| `getColumns()` metadata requests | Cached `sp_columns_170` availability per connection so servers earlier than SQL Server 2025 are probed at most once, avoiding a failed server request for every call before falling back to `sp_columns_100`. [GitHub PR #3019](https://github.com/microsoft/mssql-jdbc/pull/3019). |
| Closed prepared and callable statements | Parameter-related calls on a closed prepared or callable statement now throw the standard closed-statement `SQLServerException` instead of a `NullPointerException`. [GitHub PR #2995](https://github.com/microsoft/mssql-jdbc/pull/2995). |

## Previous releases

<a id="134"></a>

## 13.4

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.4.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2356503)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.4.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2356504)**

Release number: 13.4.0  
Released: March 13, 2026

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x40a)

### 13.4 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 13.4. | &bull; &nbsp; [GitHub, 13.4.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v13.4.0)&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 13.4 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-13.4.0.jre11.jar file from the 13.4 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 25.0, 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 13.4 for SQL Server is now compatible with Java Development Kit (JDK) version 25.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |

### 13.4 Releases

Release number: 13.4.0  
Released: March 13, 2026

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.4.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2356503)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.4.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2356504)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2356503&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2356504&clcid=0x40a)

### New features in 13.4

| Feature | Details |
| --- | --- |
| VECTOR(FLOAT16) Subtype Support | Introduced support for the VECTOR(FLOAT16) subtype, including feature negotiation and IEEE-754 compliant serialization/deserialization between Java Float[] and half-precision wire format. For more information, see [Use vector FLOAT16 data type with the JDBC driver](use-vector-data-type.md#use-vector-float16-data-type). |
| Introduce `prepareMethod`=`scopeTempTablesToConnection` for PreparedStatements with temp tables | New prepareMethod option that scopes temporary tables created in prepared statements to the connection by using literal parameter substitution instead of server-side prepared handles. |
| Add `prepareMethod`=none Execution Path | New `prepareMethod`=none option that forces literal parameter substitution with SQL batch execution, bypassing server-side prepared statement handles (sp_prepexec / sp_prepare). |
| Performance logger and callback | Introduced performance logging framework to track critical driver operations such as connection time, prelogin, login, and token acquisition. |
| Statement-Level Performance Logger Metrics | Extended Performance Logger to capture detailed execution metrics for `Statement` and `PreparedStatement` (REQUEST_BUILD, FIRST_SERVER_RESPONSE, PREPARE, PREPEXEC, EXECUTE). |
| Remove ADAL Dependency – Migrate Entra ID (Active Directory) Integrated authentication to `mssql-auth.dll` APIs | Replaced deprecated `adal.dll` flow with `mssql-auth.dll`. |
| Send User Agent Information via TDS Feature Extension | User agent information is sent to the server using a new LOGIN7 TDS Feature Extension (USERAGENT). |
| Java 25 support | The driver officially supports Java Development Kit (JDK) version 25.0. |

### Changes in 13.4

| Change | Details |
| --- | --- |
| Refactor `DatabaseMetaData.getColumns()` to use `sp_columns_170` with fallback | getColumns() now prefers sp_columns_170 (SQL Server 2025) for accurate metadata on newer types such as VECTOR and enhanced JSON, with automatic fallback to sp_columns_100. |
| Version Bumps to Address CVEs in Transitive Dependencies | Upgraded `azure-identity` to 1.18.2 and `msal4j` to 1.23.1, which in turn update transitive dependencies including Netty (`4.1.130.Final`), Reactor Netty (1.2.13), and Nimbus JOSE JWT (10.0.1). |
| Update bundle-version in Manifest to Include JRE Suffix | Bundle-Version in the manifest now includes the jre8 / jre11 suffix to match the JAR file name. |

### Fixes in 13.4

| Fix | Details |
| --- | --- |
| Fix Cross-Database Stored Procedure Execution with Named Parameters | Ensured sp_sproc_columns is fully qualified with database.sys to avoid context errors. [GitHub Issue #2895](https://github.com/microsoft/mssql-jdbc/issues/2895). |
| Exception Chaining for Nested Stored Procedure Errors | Multiple nested RAISERROR calls now surface correctly via SQLException.getNextException. [GitHub Issue #2886](https://github.com/microsoft/mssql-jdbc/issues/2886). |
| Remove Outdated Regex Delimiter Comment (Bulk CSV) | Updated API documentation comment to clarify that delimiters are treated as literal text in SQLServerBulkCSVFileRecord. [GitHub Issue #2880](https://github.com/microsoft/mssql-jdbc/issues/2880). |
| SQL Server Integrity Enhancement Support in supportsIntegrityEnhancementFacility | Corrected metadata to reflect SQL Server’s support for integrity constraints. [GitHub Issue #2745](https://github.com/microsoft/mssql-jdbc/issues/2745). |
| Fix Geography Coordinate Parsing with Scientific Notation | Prevented NumberFormatException when parsing Geography coordinates expressed in scientific notation. [GitHub Issue #2837](https://github.com/microsoft/mssql-jdbc/issues/2837). |
| Bulk Copy Batch Insert: Proper Fallback for SQL Functions | Automatic fallback to standard batch execution when SQL functions are used in bulk copy batch inserts. [GitHub Issue #2845](https://github.com/microsoft/mssql-jdbc/issues/2845). |
| Fix Bulk Copy Batch Insert with Persisted Computed Columns | Corrected destination column validation logic to ignore computed persisted columns in bulk copy batch insert. [GitHub Issue #2855](https://github.com/microsoft/mssql-jdbc/issues/2855). |
| Fix DatabaseMetaData.getIndexInfo() Collation Conflict in UNION ALL | Resolved collation conflicts when server and database collations differ in the query executed by getIndexInfo call. [GitHub Issue #2867](https://github.com/microsoft/mssql-jdbc/issues/2867). |
| Fix getSchemas() Returning NULL TABLE_CATALOG for Built-in Schemas | Corrected catalog resolution logic for built-in schemas like `dbo`, `sys`, etc. [GitHub Issue #2872](https://github.com/microsoft/mssql-jdbc/issues/2872). |
| Fix Statement.execute() Skipping Update Count After Batch Error | Prevented loss of valid update counts following an error in mixed batch execution. [GitHub Issue #2866](https://github.com/microsoft/mssql-jdbc/issues/2866). |
| Support IP Address Validation in Certificate SAN | Added RFC 5280–compliant IP address validation in TLS/SSL certificate SAN checks. [GitHub Issue #2873](https://github.com/microsoft/mssql-jdbc/issues/2873). |
| Bulk insert parsing of isolated quotes in tab-delimited data | Resolved IndexOutOfBoundsException caused by incorrect quote state handling during tab-delimited bulk copy operations. [GitHub Issue #2795](https://github.com/microsoft/mssql-jdbc/issues/2795). |
| PreparedStatement INSERT update Count with triggers and multi-Value inserts | Corrected inaccurate update counts returned by PreparedStatement for multi-value INSERT statements with triggers. [GitHub Issue #2817](https://github.com/microsoft/mssql-jdbc/issues/2817). |
| Fix for fatal error handling in DONE tokens | Corrected TDS message handling to properly detect and propagate fatal severity (25+) errors. [GitHub Issue #2741](https://github.com/microsoft/mssql-jdbc/issues/2741). |
| Fix for getParameterMetaData() crash with table-valued parameters | Prevented SQLServerException when calling getParameterMetaData() on statements using Table-Valued Parameters (TVPs). [GitHub Issue #2746](https://github.com/microsoft/mssql-jdbc/issues/2746). |
| supportsIntegrityEnhancementFacility() returns accurate value | Corrected DatabaseMetaData.supportsIntegrityEnhancementFacility() to return true for SQL Server. [GitHub Issue #2828](https://github.com/microsoft/mssql-jdbc/issues/2828). |
| Fix bulk copy for batch insert to support InputStream data | Enabled setBinaryStream() to work correctly with Bulk Copy for Batch Insert into VARBINARY(MAX) columns. [GitHub Issue #2826](https://github.com/microsoft/mssql-jdbc/issues/2826). |
| Addressed failure on Azure Synapse serverless SQL pool caused by the unsupported sp_statistics procedure | Added a try–catch fallback in getIndexInfoAzureDW() to query sys.indexes, sys.index_columns, sys.columns, and sys.tables when sp_statistics is unavailable. [GitHub Issue #2839](https://github.com/microsoft/mssql-jdbc/issues/2839). |

<a id="132"></a>

## 13.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338346)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338543)**

Release number: 13.2.1  
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x40a)

### 13.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 13.2. | &bull; &nbsp; [GitHub, 13.2.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v13.2.0)&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 13.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-13.2.0.jre11.jar file from the 13.2 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 22.0, 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 13.2 for SQL Server is now compatible with Java Development Kit (JDK) version 22.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |

### 13.2 Releases

Release number: 13.2.1  
Released: October 13, 2025

Fixed issues in 13.2.1:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.
- JDK 8 compatibility for vector data type handling
- Addressed `PreparedStatement` `getGeneratedKeys()` failure with triggers
- Fixed `DatabaseMetaData.getIndexInfo()` `NON_UNIQUE` value inconsistency
- Addressed `DatabaseMetaData.getIndexInfo()` invalid cursor position exception
- Fixed session recovery for Azure SQL Database in redirect mode connected

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338346)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338543)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338346&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338543&clcid=0x40a)

Release number: 13.2.0  
Released: August 15, 2025

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2330663)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 13.2.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2330477)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2330663&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2330477&clcid=0x40a)

### New features in 13.2

| Feature | Details |
| --- | --- |
| JSON data type support | Native support for SQL Server's new JSON data type with APIs for inserts, selects, stored procedures, and bulk copy. For more information, see [Use JSON data type with the JDBC driver](use-json-data-type.md). |
| Order hints for bulk copy operations | Support for specifying order hints when using `SQLServerBulkCopy` to improve bulk copy performance. |
| Add new trusted AKV URLs for FR and DE | Registered four new Azure Key Vault and Managed HSM endpoints for France and Germany. |
| Vector data type support | **BREAKING CHANGE** Native support for SQL Server's new VECTOR data type with APIs for inserts, selects, stored procedures, and bulk copy. For more information, see [Use vector data type with the JDBC driver](use-vector-data-type.md).<br /><br />This feature is a breaking change. Previous driver versions receive vector data types from the server as JSON strings. Version 13.2 recognizes the new SQL vector type natively, exposing it to applications as a vector type, by default. To maintain the previous behavior of vector types exposed as JSON strings, set the connection option `vectorTypeSupport` to `off`. For more information, see [Setting the connection properties](setting-the-connection-properties.md). |
| New connection options, `quotedIdentifier`, and `concatNullYieldsNull` | New connection options, `quotedIdentifier` and `concatNullYieldsNull`, to control QUOTED_IDENTIFIER and CONCAT_NULL_YIELDS_NULL session settings for both new and pooled connections. |
| Support for temporal and money data types when using bulk copy for batch insert operations | Support for batch inserts of DATETIME, DATE, MONEY, etc., when using the `useBulkCopyForBatchInsert` option. |

### Changes in 13.2

| Change | Details |
| --- | --- |
| Use `sys.all_objects` for accurate function and procedure filtering. | Updated `getFunctions()` and `getProcedures()` to use `sys.all_objects` to give correct results post filtering. |

### Fixes in 13.2

| Fix | Details |
| --- | --- |
| Remove static JAAS configuration setting in `KerbAuthentication` | **BREAKING CHANGE** Removed the driver's JVM-wide JAAS configuration override during Kerberos authentication initialization. This change preserves application-managed JAAS settings, avoids interference with other JAAS-based libraries or application servers, and reduces unnecessary configuration-processing and memory overhead. Applications that relied on the implicit fallback can fail with `LoginException: No LoginModules configured for SQLJDBCDriver`. Configure an application-managed JAAS login entry or set `useDefaultJaasConfig=true`. For more information, see [Kerberos JAAS configuration change in 13.2](using-kerberos-integrated-authentication-to-connect-to-sql-server.md#kerberos-jaas-configuration-change-in-132). [GitHub PR #2590](https://github.com/microsoft/mssql-jdbc/pull/2590). |
| Fix for null handling in temporal types with bulk copy | Properly handle null values for temporal types when `sendTemporalDataTypesAsStringForBulkCopy` is `false`. [GitHub Issue #2702](https://github.com/microsoft/mssql-jdbc/issues/2702). |
| Fix string insertion with bulk copy API when `sendStringParametersAsUnicode` is `false` | Resolved issue where strings were inserted as byte arrays in batch bulk copy mode when `sendStringParametersAsUnicode` is set to `false`. [GitHub Issue #2704](https://github.com/microsoft/mssql-jdbc/issues/2704). |
| Session recovery with Microsoft Entra ID authentication and redirect mode | Redirect information is now followed during session recovery when using Microsoft Entra ID authentication. [GitHub Issue #2668](https://github.com/microsoft/mssql-jdbc/issues/2668). |
| Javadoc build warnings | Cleaned up invalid Javadoc syntax. [GitHub Issue #2640](https://github.com/microsoft/mssql-jdbc/issues/2640). |
| `OffsetDateTime` formatting in `SQLServerDataTable` | The `OffsetDateTime` `toString()` method was omitting seconds when seconds are zero, which resulted in the server rejecting those records. Used `DateTimeFormatter` to avoid this invalid format. [GitHub Issue #2652](https://github.com/microsoft/mssql-jdbc/issues/2652). |
| String comparison in `SQLServerDataTable.equals()` | Replaced `==` with `.equals()` for strings. [GitHub Issue #2653](https://github.com/microsoft/mssql-jdbc/issues/2653). |
| `PreparedStatement` metadata caching for encrypted columns | Fixed loss of type metadata across `PreparedStatement` reuse. [GitHub Issue #2663](https://github.com/microsoft/mssql-jdbc/issues/2663). |
| Make IBM security module optional | IBM security dependency is now optional. [GitHub Issue #2636](https://github.com/microsoft/mssql-jdbc/issues/2636). |
| Invalidate enclave session on reconnect | Enclave session cache no longer reused across reconnects to avoid invalid session cache after a failover. [GitHub Issue #2638](https://github.com/microsoft/mssql-jdbc/issues/2638). |
| File path error handling in `ConfigurableRetryLogic` | Robust error handling for missing/unreadable retry config files. [GitHub Issue #2650](https://github.com/microsoft/mssql-jdbc/issues/2650). |
| Batch insert fix for case-sensitive column name mismatch | `executeBatch()` now respects case sensitivity of collations when matching column names. [GitHub Issue #2695](https://github.com/microsoft/mssql-jdbc/issues/2695). |
| `releaseSavepoint` exception type standardized to SQLFeatureNotSupported | SQLServerException replaced with SQLFeatureNotSupportedException to comply with JDBC specification. [GitHub Issue #2583](https://github.com/microsoft/mssql-jdbc/issues/2583). |
| `ActiveDirectoryPassword` authentication deprecated | Added deprecation warning for Microsoft Entra ID password authentication method. [GitHub Issue #2624](https://github.com/microsoft/mssql-jdbc/issues/2624). |
| Include Columnstore indexes in `getIndexInfo()` | Replaced `sp_statistics` with a custom query to support all index types. [GitHub Issue #2598](https://github.com/microsoft/mssql-jdbc/issues/2598). |
| Corrected schema filtering in `getSchemas()` | What changed: Ensured schemas are properly filtered when a catalog name is provided. [GitHub Issue #2643](https://github.com/microsoft/mssql-jdbc/issues/2643). |
| Increased redirection limit | Raised maximum redirection hops from 1 to 10. [GitHub Issue #2659](https://github.com/microsoft/mssql-jdbc/issues/2659). |
| Fix `trustStoreType` JVM property consultation in TLS/SSL connections. | Added comprehensive JVM system property consultation logic that follows the standard Java property resolution hierarchy. [GitHub Issue #2724](https://github.com/microsoft/mssql-jdbc/issues/2724). |
| Properly Insert Accented Characters When Using Bulk Copy and Non-Unicode Strings | Updated `executeBatch()` to pass the correct `databaseCollation` down to the conversion logic. Ensured that byte arrays are converted back to strings using the actual database collation, preventing encoding mismatches. [GitHub Issue #2727](https://github.com/microsoft/mssql-jdbc/issues/2727). |
| Handle SQL Comments at Start of Query in `getGenerateKeys()` Method | Replaced the naive INSERT check with the `isInsert` function to ensure generated keys are fetched even when queries start with comments. [GitHub Issue #2731](https://github.com/microsoft/mssql-jdbc/issues/2731). |

<a id="1210"></a>

## 12.10

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338341)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338342)**

Release number: 12.10.2
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x40a)

### 12.10 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 12.10. | &bull; &nbsp; [GitHub, 12.10.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v12.10.0)<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 12.10 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-12.10.0.jre11.jar file from the 12.10 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 22.0, 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 12.10 for SQL Server is now compatible with Java Development Kit (JDK) version 22.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |

### 12.10 Releases

Release number: 12.10.2  
Released: October 13, 2025

Fixed issues in 12.10.2:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338341)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338342)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338341&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338342&clcid=0x40a)

Release number: 12.10.1  
Released: June 18, 2025

Fixed issues in 12.10.1:

- Updated OSGi packaging to make com.ibm.security.auth.module and com.sun.security.auth.module optional imports, preventing deployment failures
- Invalidate existing enclave session during connection (re)connect
- Updated `readFromFile()` in `ConfigurableRetryLogic` to handle `filePath` related issues
- Increased the max `noOfRedirections` per connection to 10
- Fixed New Type Param Definitions logic in `doExecutePreparedStatement`
- Fixed session recovery for Azure SQL Database in redirect mode connected

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2325115)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2324918)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2325115&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2324918&clcid=0x40a)

Release number: 12.10.0  
Released: March 07, 2025

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2310306)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.10.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2310307)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2310306&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2310307&clcid=0x40a)

### New features in 12.10

| Feature | Details |
| --- | --- |
| Java 23 support | The driver is now compatible with Java Development Kit (JDK) version 23.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |
| Added a provision to set `SQLServerBulkCopy` options in `PreparedStatement` | In order to set `SQLServerBulkCopyOptions` in `PreparedStatement` when using `useBulkCopyForBatchInsert=true`, new connection string options and a `setBulkCopyOptions` API method were introduced. |
| Added configurable retry logic feature, supporting both statement and connection retry | Added configurable retry logic for SQL statements, allowing rules to be defined either in the connection string or the `mssql-jdbc.properties` file. The rules specify the errors to retry, the number of retries, and the timing between retries. The retry logic ensures retries only occur when specified conditions are met, such as matching error codes and queries. |

### Changes in 12.10

| Change | Details |
| --- | --- |
| Check for null when getting DTV values | Added a check for a null value of a `DTVImpl` before calling `DTVImpl::getValue`. This check shows performance gains in internal benchmarks. This fix changes the behavior of `getBinaryStream` and `getAsciiStream` in `ResultSet` to be compliant with JDBC API specifications. Returns: a Java input stream that delivers the database column value as a stream of one-byte ASCII characters; if the value is SQL NULL, the value returned is null. |
| Added com.ibm.security.auth.module and com.sun.security.auth.module as option import | Set resolution=optional for these OSGi imports to prevent deployment failures caused by mandatory imports. |
| Reverted "Execute Stored Procedures Directly" feature, and subsequent changes related to the feature | Reverted the feature due to issues and regressions introduced by these changes. |
| Changed MSAL logging from FINEST to FINER | This change is made to reduce the verbosity of the logs while still providing sufficient detail for troubleshooting authentication issues. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `bouncycastle`, and `juint`. |

### Fixes in 12.10

| Fix | Details |
| --- | --- |
| Fixed a `NullPointerException` when a bulk copy operation is performed on a computed column | Fixed a `NullPointerException` when a bulk copy operation is performed on a computed column by iterating over the keyset in a map. [GitHub Issue #2606](https://github.com/microsoft/mssql-jdbc/issues/2606). |
| Fixed the resolution of login module to optional | Fixed the issue where the JAR's manifest contained a non-optional import declaration on com.ibm.security.auth.module and com.sun.security.auth.module, which should be declared with resolution:=optional. [GitHub Issue #2608](https://github.com/microsoft/mssql-jdbc/issues/2608). |
| Fixed the scope of `BULK_COPY_OPERATION_CACHE` | Fixed an issue where `BULK_COPY_OPERATION_CACHE` was defined at a global scope instead of the connection scope, which caused incorrect cache hits across connections and potential out of memory issues. [GitHub Issue #2585](https://github.com/microsoft/mssql-jdbc/issues/2585). |
| Fixed issue with isIBM check method to use correct login module | Fixed the `generateDefaultConfiguration` method to dynamically check for the presence of `com.sun.security.auth.module.Krb5LoginModule` and use it if available, otherwise fall back to `com.ibm.security.auth.module.Krb5LoginModule`. [GitHub Issue #2576](https://github.com/microsoft/mssql-jdbc/issues/2576). |
| Fixed issue with `SQLServerBulkCopy` from CSV with `setEscapeColumnDelimerts` set to true | Fixed a regression from 12.8.1 where the method `readLineEscapeDelimiters` in `SQLServerBulkCSVFileRecord` missed handling the case of a CSV file not having a newline character at the end of the last row. [GitHub Issue #2573](https://github.com/microsoft/mssql-jdbc/issues/2573). |
| Fixed `OffsetDateTime` conversion for pre-Gregorian dates | Fixed conversion of `DateTimeOffset` to `OffsetDateTime` to use the `Calendar` class, to handle pre-Gregorian dates. [GitHub Issue #2565](https://github.com/microsoft/mssql-jdbc/issues/2565). |
| Fixed `getGeneratedKeys` functionality for execute API | Fixed `getGeneratedKeys` functionality for the execute API to correctly report the update count and subsequent result sets. [GitHub Issue #2550](https://github.com/microsoft/mssql-jdbc/issues/2550). |
| Fixed an issue where `SQLServerConnection` could enter an infinite loop | Fixed an infinite loop in `SQLServerConnection` by ensuring all statements in `openStatements` are closed and removed explicitly, and made `bIsClosed` and `openStatements` volatile. [GitHub Issue #2537](https://github.com/microsoft/mssql-jdbc/issues/2537). |
| Fixed removal of question marks from columns labels (aliases) | Fix to enhance error handling in the `buildExecuteMetaData` method to better manage `SQLServerException`, ensuring that column labels (aliases) with question marks are correctly processed. [GitHub Issue #2535](https://github.com/microsoft/mssql-jdbc/issues/2535). |
| Fixed the Kerberos authentication mechanism to provide compatibility with Java 17 and above | Fix addresses the deprecation of the `Subject.getSubject()` method by falling back to the replacement API when a deprecation exception is thrown. [GitHub Issue #2524](https://github.com/microsoft/mssql-jdbc/issues/2524). |

<a id="128"></a>

## 12.8

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338344)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338343)**

Release number: 12.8.2
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x40a)

### 12.8 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 12.8. | &bull; &nbsp; [GitHub, 12.8.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v12.8.0)<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 12.8 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-12.8.0.jre11.jar file from the 12.8 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 22.0, 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 12.8 for SQL Server is now compatible with Java Development Kit (JDK) version 22.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |

### 12.8 Releases

Release number: 12.8.2
Released: October 13, 2025

Fixed issues in 12.8.2:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338344)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338343)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338344&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338343&clcid=0x40a)

Release number: 12.8.1
Released: August 22, 2024

Changes in 12.8.1:

- Changed MSAL logging from FINER to FINEST

Fixed issues in 12.8.1:

- Adjusted DESTINATION_COL_METADATA_LOCK, in SQLServerBulkCopy, so that is properly released in all cases
- Changed driver behavior to allow prepared statement objects to be reused, preventing a "multiple queries aren't allowed" error
- Reverted "Execute Stored Procedures Directly" feature, and subsequent changes related to the feature.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2283744)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2283563)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2283744&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2283563&clcid=0x40a)

Release number: 12.8.0  
Released: July 31, 2024

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2281375)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.8.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2281376)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2281375&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2281376&clcid=0x40a)

### New features in 12.8

| Feature | Details |
| --- | --- |
| Java 22 support | The driver is now compatible with Java Development Kit (JDK) version 22.0 in addition to JDK 21.0, 17.0, 11.0 and 1.8. |
| Added credential caching when using Managed Identity Credential or Default Azure Credential | In order to improve performance and driver reliability, the driver now allows caching of the previously mentioned credentials. |
| Allow caching of the `SQLServerBulkCopy` object when using bulk copy for batch insert | Replaces previous behavior, where each call of `executeBatch()` generated a new `SQLServerBulkCopy` object, by caching the object instead. |
| Added connection level caching for destination column metadate in bulk copy | Improves performance by adding caching at the connection level for destination column metadata in bulk copy scenarios. This feature is enabled by setting the newly added connection string property `cacheBulkCopyMetadata` to `true` (default value is `false`). |
| Added a SQL Server message handler and support for SQLException chaining | Added a SQL Server message handler allowing for several features including extra feedback for long running queries, universal error logging, and automatic downgrade of error-message severity from SQLException to SQLWarning. Additionally, this feature allows for chaining of SQLExceptions together so that all error messages are available to the user. See [Handling errors](handling-errors.md). |
| Provided full support for RFC4180 for CSV bulk insert operations | Support for quoted fields containing newlines were missing in order to ensure full support with RFC4180; this support is now added. |
| Allow constructing a `microsoft.sql.DateTimeOffset` instance from a `java.time.OffsetDateTime` value | Conversion between the two data types already existed in the driver using a `Timestamp` intermediary. This addition removes that intermediary, improving performance and reducing the potential for timezone-related errors. |

### Changes in 12.8

| Change | Details |
| --- | --- |
| Enum `SQLServerSortOrder` is now public | Changed visibility of the enum `SQLServerSortOrder` to public, which allows users greater flexibility in queries that use this enum. |
| Remove `synchronized` from Socket overrides | Incorrectly added in prior changes to confirm with code check standards, the select methods changed don't, in fact, need to be synchronized, and are changed to reflect this fact. |
| Revised previous RMERR/RMFAIL changes by making the default `RMFAIL` | Prior changes changed the value of `XAER_RMFAIL` to `XAER_RMERR` for select cases, however these cases quickly became most of all cases covered. The solution is to change the default to `RMFAIL` and convert to `RMERR` for inverse of previously stated cases. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `bouncycastle`, and `msal`. |
| Revised support for `TDSType.GUID` | Enhances the original addition of support for `TDSType.GUID` by allowing direct passage of the UUID to the `setObject` method. |
| Added logging to token caching | Added more logging for token caching scenarios to help in debug scenarios. |

### Fixes in 12.8

| Fix | Details |
| --- | --- |
| Fixed regression with specifying argument names in callable statement syntax | Fixed a regression from 12.6.2 --> 12.6.3 where `CallableStatements` of a certain format returned incorrect values. [GitHub Issue #2477](https://github.com/microsoft/mssql-jdbc/issues/2477). |
| Fixed parsing for parentheses in stored procedures and functions | Fix for an issue where calling a function with parentheses at the end in a callable statement, for example, `function()` vs `function`, resulting in the return value always being 0. This change was a regression from 12.6.2 --> 12.6.3. [GitHub Issue #2463](https://github.com/microsoft/mssql-jdbc/issues/2463). |
| Fixed an error where the driver wasn't respecting `CallableStatement` with default arguments. | Fixed an error that was a regression from 12.5.0 --> 12.6.0, where default arguments in callable statements were being ignored. [GitHub Issue #2446](https://github.com/microsoft/mssql-jdbc/issues/2446). |
| Fix to remove `TokenCredential` class where the driver doesn't require it | `TokenCredentialClass` isn't needed in `SQLServerSecurityUtility` and can cause an incorrectly thrown `NoClassDefFoundError`. This fix removes the import, replacing it with a generic `Object`. [GitHub Issue #2439](https://github.com/microsoft/mssql-jdbc/issues/2439). |
| Fixed timestamp string conversion error for `CallableStatements` | Fixed a conversion exception that occurred when calling a `DateTime` in/out parameter while setting a `String` value. [GitHub Issue #2436](https://github.com/microsoft/mssql-jdbc/issues/2436). |
| Fixed `SqlAuthenticationToken` constructor to accept correct parameter | The constructor for SQLAuthenticationToken was incorrect, working with an input parameter in seconds, when it should be milliseconds. [GitHub Issue #2424](https://github.com/microsoft/mssql-jdbc/issues/2424). |
| Fix to clear prepared statement handle before reconnection | This fixes an issue where the wrong handles were used in a `SQLServerPreparedStatement` after reconnection by properly clearing `SQLServerPreparedStatement.prepStmtHandle` before reconnecting. [GitHub Issue #2364](https://github.com/microsoft/mssql-jdbc/issues/2364). |
| Fix to clear prepared statement cache when resetting statement pool connection | This fixes an issue where, with statement pooling enabled, reusing a connection from a `ConnectionPool` resulted in missing, or incorrectly inserted, entries. [GitHub Issue #2356](https://github.com/microsoft/mssql-jdbc/issues/2356). |
| Fix to unbind `socketTimeout` from `loginTimeout` | `socketTimeout` should have an upper-bound of `loginTimeout` for connection establishment, but should have no upper-bound after the driver is connected. This change fixes that behavior. [GitHub Issue #2354](https://github.com/microsoft/mssql-jdbc/issues/2354). |
| Fix to properly check if `TDSCommand` counter is null before attempting to increment | Adds a missing `null` check for the `TDSCommand` counter, preventing a `NullPointerException` that could otherwise arise. [GitHub Issue #2353](https://github.com/microsoft/mssql-jdbc/issues/2353). |
| Fix calling procedures with output parameters by their four-part syntax | Fixes an issue where calling stored procedures with a four-part syntax (that is, with a linked server) resulted in an error stating the TDS protocol stream isn't valid. [GitHub Issue #2344](https://github.com/microsoft/mssql-jdbc/issues/2344). |
| Fix to properly escape `schema` parameters for `getProcedures` and `getProcedureColumns` | The `SQLServerDatabaseMetadata` methods `getProcedures` and `getProcedureColumns` weren't properly escaping certain characters (for example, `\`) for the `schema` parameter. This change fixes that issue. [GitHub Issue #2336](https://github.com/microsoft/mssql-jdbc/issues/2336). |
| Added token cache map to fix use of unintended auth token for subsequent connections | This fixes an issue where client credentials could be inadvertently reused. While the auth token was correctly cached, the driver was reusing the token with only the client secret changed. [GitHub Issue #2334](https://github.com/microsoft/mssql-jdbc/issues/2334). |
| Fixed support for `exec` escape syntax in `CallableStatements` | This fixes an issue where, after removing the wrapped `sp_executesql`/`sp_prepexec` calls in order to execute `CallableStatements` quickly, `EXEC` calls were no longer working. [GitHub Issue #2325](https://github.com/microsoft/mssql-jdbc/issues/2325). |
| Fix to ensure `Money` and `SmallMoney` are within the correct ranges for bulk copy | This fixes an issue where, when using bulk copy with `Money` or `SmallMoney` values, conversion to/from the values can cause an `ArithmeticOverflowException`. [GitHub Issue #2309](https://github.com/microsoft/mssql-jdbc/issues/2309). |
| Fix to ensure `ResultSetMetadata` for `DatabaseMetadata.getColumns()` is correct for all columns | The returned metadata was incorrect for some columns, this change fixes that problem. [GitHub Issue #2232](https://github.com/microsoft/mssql-jdbc/issues/2232). |
| Fix to properly turn off connection retries when `connectRetryCount` is set to `0` | This fixes the behavior where, even with `connectRetryCount` set to 0, the driver attempted to retry until `loginTimeout` was reached. [GitHub Issue #2232](https://github.com/microsoft/mssql-jdbc/issues/2232). [GitHub Issue #2188](https://github.com/microsoft/mssql-jdbc/issues/2188). |
| Fix to address a `ClassLoader` leak of `ActivityCorrelator` `ThreadLocal` | Fixes an issue where, after previous driver changes to `ActivityId`, `ThreadLocal` in `ActivityCorrelator` is never being removed from the thread. |
| Fix to execute stored procedures directly for RPC calls | RPC calls were using prior logic by being wrapped in `sp_executesql` calls; this change fixes that behavior. |

<a id="126"></a>

## 12.6

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.5 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338540)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.5 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338461)**

Release number: 12.6.5
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x40a)

### 12.6 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 12.6. | &bull; &nbsp; [GitHub, 12.6.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v12.6.0)<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver) |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 12.6 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-12.6.0.jre11.jar file from the 12.6 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 21.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 12.6 for SQL Server is now compatible with Java Development Kit (JDK) version 21.0 in addition to JDK 17.0, 11.0 and 1.8. |

### 12.6 Releases

Release number: 12.6.5  
Released: October 13, 2025

Fixed issues in 12.6.5:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.5 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338540)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.5 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338461)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338540&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338461&clcid=0x40a)

Release number: 12.6.4  
Released: August 29, 2024

Fixed issues in 12.6.4:

- Reverted "Execute Stored Procedures Directly" feature, and subsequent changes related to the feature.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.4 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2284500)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2284501)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2284500&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2284501&clcid=0x40a)

Release number: 12.6.3  
Released: June 20, 2024

Fixed issues in 12.6.3:

- Fixed issue where `TokenCredential` class was required to be imported
- Fixed timestamp string conversion regression
- Fixed `SQLServerCallableStatement` default value regression

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2276808)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2276509)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2276808&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2276509&clcid=0x40a)

Release number: 12.6.2  
Released: May 23, 2024

Added features in 12.6.2:

- Added credential caching for Managed Identity Credential and Default Azure Credential

Fixed issues in 12.6.2:

- Check that money and small money are within correct range for bulk copy
- Check if TDSCommand counter is null before incrementing
- Clear prepared statement cache when resetting statement pool connection
- Clear prepared statement handle before reconnect
- RPC calls for `CallableStatements` are executed directly
- Corrected authentication token object to accept expiration in milliseconds
- `SocketTimeout` should be unbounded by `loginTimeout` after a successful connection open

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2272555)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2272720)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2272555&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2272720&clcid=0x40a)

Release number: 12.6.1  
Released: February 20, 2024

Fixed issues in 12.6.1:

- Fixed 'EXEC' escape syntax for `CallableStatements`

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2262747)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2262683)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2262747&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2262683&clcid=0x40a)

Release number: 12.6.0  
Released: January 31, 2024

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2259203)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.6.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2259112)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2259203&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2259112&clcid=0x40a)

### New features in 12.6

| Feature | Details |
| --- | --- |
| Java 21 support | The driver is now compatible with Java Development Kit (JDK) version 21.0 in addition to JDK 17.0, 11.0 and 1.8. |
| Allow calling of stored procedures directly through use of new connection property `useFlexibleCallableStatements` | The driver now calls store procedures directly, as opposed to wrapping the procedure around `exec sp_executesql`, simplifying the procedure, and improving performance. |
| Added `useDefaultJaasConfig` connection string property | When set to true, allows Kerberos authentication without extra external configuration. |
| Added `useDefaultGSSCredential` connection string property | When set to true, allows the driver to create GSSCredential on behalf of the user, when using Native GSS-API for Kerberos authentication. |
| Added `calcBigDecimalPrecision` connection string property | When set to true, allows the driver to calculate precision for `BigDecimal` inputs. |
| Added new named loggers for connection open retries and idle connection resiliency reconnects | Connection open retries use the Redirection logging category, and can be used at the FINE logging level. Idle connection resiliency reconnects use the Resiliency logging category, and can be used at the FINE or FINER logging levels. |

### Changes in 12.6

| Change | Details |
| --- | --- |
| Changed how IBM JDK is checked for prevent issues with OSGi environments | Changed from only checking vendor name, to checking both vendor and vm name. |
| Properly synchronized all calls to MSAL | Prevents the driver from making extra calls and proving unnecessary dialogues. |
| Added more errors that should translate to RMFAIL | Added more cases, "connection reset by peer" and "connection timed out," that should equate to RMFAIL |
| Changed how Timestamps are used in bulk copy | Change bulk copy behavior from serializing and deserializing Timestamp objects, to using the objects directly, leading to a performance improvement when a user is using many Timestamps. |
| Changed `socketTimeout` to ensure it's properly less than `loginTimeout` | Previously `socketTimeout` acted independently from `loginTimeout` leading to potentially confusing behavior where the driver would take longer to time out than expected. This issue is fixed so `socketTimeout` always has an upper bound equal to `loginTimeout`. |
| Adjusted the `PreparedStatement` cache so it clears itself before every execute | The `PreparedStatement` cache wasn't being cleared correctly, which, in addition to its infrequency, could lead to memory issues over time. This change ensures the cache is cleaned before each execute, preventing object build-up. |
| Upgraded to newer BouncyCastle dependencies | Upgrade from `bcprov-jdk15on` and `bcpkix-jdk15on` to `bcprov-jdk18on` and `bcpkix-jdk18on` as the former is no longer being updated. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `azure-security-keyvault-keys`, `bouncycastle`, `h2`, and `msal`. |

### Fixes in 12.6

| Fix | Details |
| --- | --- |
| Fixed a missing null check for `e.getCause()` | Fix for an issue where, when an exception has no cause, the exception itself is passed along instead, preventing it from being lost. [GitHub Issue #2299](https://github.com/microsoft/mssql-jdbc/issues/2299). |
| Fixed locks in IOBuffer to prevent deadlock issues that could arise | Fixed implementation of locks in IOBuffer, specifically around disableSSL, to prevent deadlocks that could arise in certain situations. [GitHub Issue #2288](https://github.com/microsoft/mssql-jdbc/issues/2288). [GitHub Issue #2265](https://github.com/microsoft/mssql-jdbc/issues/2265). |
| Fix for an issue with Timestamps and bulk copy for batch insert | Fixed timezone not being properly applied to Timestamps when inserted using batch insert with bulk copy. [GitHub Issue #2271](https://github.com/microsoft/mssql-jdbc/issues/2271). |
| Fixed missing getters and setters for `useBulkCopyForBatchInsert` | Fix for an issue where behavior wasn't the same between `SQLServerConnection` and `SQLServerConnectionPoolProxy`, when it should be, as `useBulkCopyForBatchInsert` was missing a getter and setter in the latter. [GitHub Issue #2245](https://github.com/microsoft/mssql-jdbc/issues/2245). |
| Fixed bulk copy metadata query to make use of cached data, if available | Fix for an issue where, despite the data being cached, calls for column metadata were being called each time. [GitHub Issue #2224](https://github.com/microsoft/mssql-jdbc/issues/2224). |
| Fixed a missing `BigDecimal` scale check for TVP values | Fix for an issue where, when writing TVP row values, input values weren't properly filtered for `BigDecimal` scale. [GitHub Issue #2222](https://github.com/microsoft/mssql-jdbc/issues/2222). |
| Fixed `schemaPattern` in SQLServerDatabaseMetadata to ensure methods that use the parameter properly escape it. | Fix for an issue where `schemaPattern` was the only pattern not properly being escaped in SQLServerDatabaseMetadata. [GitHub Issue #2186](https://github.com/microsoft/mssql-jdbc/issues/2186). |
| Fix for an issue where a null SQLState was returned when trying to convert a date to a long | Fix for an issue where, when `xopenStates` is set to true, the driver doesn't return the expected SQL-99 state code in a particular instance. [GitHub Issue #2167](https://github.com/microsoft/mssql-jdbc/issues/2167). |
| Fixed `getMetaData` error for queries containing TOP | Fix for an issue where, when using the TOP qualifier in a query, the driver returns an error concerning `ParameterMetadata`. [GitHub Issue #1776](https://github.com/microsoft/mssql-jdbc/issues/1776). |
| Fixed a table name parsing issue when using batch inserts | Fix for an issue where insert statements with missing whitespace worked correctly in regular cases, but not when using batch inserts. [GitHub Issue #1534](https://github.com/microsoft/mssql-jdbc/issues/1534). |
| Fix for an issue with `ParameterMetadata` and invalid indexes | Fix for an issue with `ParameterMetadata` not properly checking, and throwing exceptions for, an invalid index 0. [GitHub Issue #1490](https://github.com/microsoft/mssql-jdbc/issues/1490). |
| Fixed behavior of ActivityID in `ActivityCorrelator` | Fixed the way ActivityID was defined and used to be more in line with the behavior of other Microsoft drivers. |
| Fix to ignore computed columns when using bulk copy for batch insert | Fixed bulk copy behavior to ignore computed columns, and allow batch inserts, when previously the insert would fail and return an error citing those computed columns. |
| Fixed driver behavior concerning signatures when using Java Key Store and Azure Key Vault | Fix for an issue where the driver wasn't properly verifying the signature, when using Java Key Store, and adding a new API to sign column master key metadata (and return generated signature) for use with Java Key Store and Azure Key Vault |
| Fixes `getObject()`'s erroneous conversion of `DateTimeOffset` | Fix for an issue when calling `ResultSet.getObject()` on a `DateTimeOffset` column, with `LocalDate`/`LocalTime`/`LocalDateTime` as the class argument, the value in the column would be converted to the local time zone. |

<a id="124"></a>

## 12.4

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338462)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338541)**

Release number: 12.4.3  
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x40a)

### 12.4 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 12.4. | &bull; &nbsp; [GitHub, 12.4.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v12.4.0).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 12.4 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-12.4.0.jre11.jar file from the 12.4 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 20.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 12.4 for SQL Server is now compatible with Java Development Kit (JDK) version 20.0 in addition to JDK 17.0, 11.0 and 1.8. |

### 12.4 Releases

Release number: 12.4.3
Released: October 13, 2025

Fixed issues in 12.4.3:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338462)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338541)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338462&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338541&clcid=0x40a)

Release number: 12.4.2
Released: September 21, 2023

Fixed issues in 12.4.2:

- Reverted the IBM check to vendor check and added an extra virtual machine name check to remove false positives

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2245438)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2245530)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2247576&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2247860&clcid=0x40a)

Release number: 12.4.1  
Released: August 24, 2023

Changes in 12.4.1:

- Prepared SQL parameter names now have automatic spacing applied

Fixed issues in 12.4.1:

- Fixed metadata query `getUserName` in impersonated security context in Azure SQL Database
- Fixed IBM JDK detection
- Fixed bug where signature isn't verified for Java Key Store and add `signColumnMasterkeyMetadata` API to JKS and AKV
- Added localization of error strings that was missing in original release

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2245438)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2245530)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2245438&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2245530&clcid=0x40a)

Release number: 12.4.0  
Released: July 31, 2023

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2243135)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.4.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2243136)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2243135&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2243136&clcid=0x40a)

### New features in 12.4

| Feature | Details |
| --- | --- |
| Java 20 support | The driver is now compatible with Java Development Kit (JDK) version 20.0 in addition to JDK 17.0, 11.0 and 1.8. |
| Added access token callback connection string property | Supplements the previously implemented access token callback by allowing passing in the name of the callback-implementing class in the connection string. |
| Added support for `ActiveDirectoryServicePrincipalCertificate` | Improvement to the user experience by supporting `ActiveDirectoryServicePrincipalCertificate` from the Azure Identity Library via the connection option `authentication=ActiveDirectoryServicePrincipalCertificate`. |
| Added another case for XAER_RMFAIL | The driver was still returning XAException with error XAER_RMERR in some cases. An extra case was added to XA error handling to address this issue. |

### Changes in 12.4

| Change | Details |
| --- | --- |
| Updated federated authentication logic to use persistent token cache when fetching token | This update both improves performance in token fetch scenarios and more easily allows compatibility with future MSAL versions. |
| Allow failover partner to be tried if there's a socket timeout | Allows a reconnection attempt with a supplied failover partner following a socket timeout. |
| Improved performance when building parameter type definitions | By precomputing sizes of arrays and string builders used in `buildParamTypeDefinitions`, and by removing unneeded string allocations, improve performance where this method is used. |
| Changed `serverName` sent in `LOGIN` packet to include `instanceName` | `serverName` is now appended to the end of `instanceName` in `LOGIN` packets. |
| Updated `supportTransaction` method to reflect whether server supports transactions | Addresses an issue where `connection.rollback` didn't work for Azure Synapse database, as Azure Synapse doesn't support the syntax used in `supportTransaction`. |
| Update `sp_cursor` calls so that table names are passed in instead of an empty string | Addresses an issue where inconsistent updates of `ResultSet` rows were received when updating one-to-many tables. |
| Updated `supportsLikeEscapeClause()` to check for Azure Data Warehouse | Addresses an issue where `supportsLikeEscapeClause` was returning true for AzureDW despite it explicitly not being supported. |
| Upgraded to latest OSGi JDBC specification | Upgrade from `osgi.compendium` 5.0.0 to `osgi.service.jdbc` 1.1.0 to maintain compliance with OSGi JDBC specification 8.1.0. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `azure-security-keyvault-keys`, `gson`, `h2`, and `msal`. |

### Fixes in 12.4

| Fix | Details |
| --- | --- |
| Fixed performance and memory issues present with `BigDecimal` | Reverts all changes, since the 12.2 release, regarding `BigDecimal`. This fix addresses the performance issues that were observed. Users need to take care when using `BigDecimal` to avoid the truncation issues that were previously addressed. [GitHub Issue #2176](https://github.com/microsoft/mssql-jdbc/issues/2176). |
| Fixed server certificate validation for encrypt=strict | Fix to ensure the server certificate is properly validated in cases where `encrypt` is set to `strict`. [GitHub Issue #2174](https://github.com/microsoft/mssql-jdbc/issues/2174). |
| Fixed `lockTimeout` not taking effect when redirect mode is set in Azure DB | Fixed when `lockTimeout` is set, as it should only apply to connections from outside Azure, and not from within Azure, as was previously. [GitHub Issue #2110](https://github.com/microsoft/mssql-jdbc/issues/2110). |
| Fixed high thread count when using `findSocketUsingThreading` | Fixes an issue where an uncaught exception led to interruption in sleep calls upstream, causing retries to happen too quickly. [GitHub Issue #2104](https://github.com/microsoft/mssql-jdbc/issues/2104). |
| Fixed shared timer race condition | Fixed a potential race condition in the `SharedTimer` class. [GitHub Issue #2085](https://github.com/microsoft/mssql-jdbc/issues/2085). |
| Fixed an error with stored procedures and zero result `metaQuery` return | Fix for an issue where, if `metaQuery` returned no result after execution of a stored procedure, this issue would return a parameter undefined error. [GitHub Issue #2063](https://github.com/microsoft/mssql-jdbc/issues/2063). |
| Fixed invalid batch inserts when columns provided in insert differs in order from table schema | Fix for an issue where usage of `useBulkCopyForBatchInsert=true` can lead to column mix-up and invalid data. [GitHub Issue #1992](https://github.com/microsoft/mssql-jdbc/issues/1992). |
| Fixed XA error handling to rethrow XAER_RMFAIL instead of XAER_RMERR | Fix for an issue where, the driver would return XAException with error code XAER_RMERR if there was failover of SQL Server from primary node to standby node while committing an XA Transaction. [GitHub Issue #1432](https://github.com/microsoft/mssql-jdbc/issues/1432). |
| Fixes to Activity ID and Client ID behavior to maintain consistency with JDBC specification | Fixed Activity ID behavior to stay the same for the life of the process, always send Activity ID in `PRELOGIN`, and increment sequence for each new connection. Also fixed client ID to persist for the life of the process. |

<a id="122"></a>

## 12.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338464)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338463)**

Release number: 12.2.1  
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x40a)

### 12.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 12.2. | &bull; &nbsp; [GitHub, 12.2.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v12.2.0).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 12.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-12.2.0.jre11.jar file from the 12.2 package should be used with Java 11 (or higher). |
| Compatible with Java Development Kit (JDK) version 19.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 12.2 for SQL Server is now compatible with Java Development Kit (JDK) version 19.0 in addition to JDK 17.0, 11.0 and 1.8. |

### 12.2 Releases

Release number: 12.2.1
Released: October 13, 2025

Fixed issues in 12.2.1:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338464)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338463)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338464&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338463&clcid=0x40a)

Release number: 12.2.0  
Released: January 31, 2023

### New features in 12.2

| Feature | Details |
| --- | --- |
| Java 19 support | The driver is now compatible with Java Development Kit (JDK) version 19.0 in addition to JDK 17.0, 11.0 and 1.8. |
| Added support for access token callback | Allows client code to register a callback on a `DataSource` that returns an access token. |
| Added support for `DefaultAzureCredential` | Improvement to the user experience by supporting both `DefaultAzureCredential` and `IntelliJCredential` from the Azure Identity Library via the connection option `authentication=ActiveDirectoryDefault`. |
| Added a new connection property `datetimeParameterType` to specify data type to use for date/timestamp parameters | Added a connection property `datetimeParameterType`, which allows users to explicitly specify conversions to `datetime` or `datetime2`, providing greater compatibility in older databases. |

### Changes in 12.2

| Change | Details |
| --- | --- |
| Made driver Loom-friendly | Replaces `synchronized(foo)` with reentrant locks, improving performance when using Loom. |
| Managed Identity authentication uses Azure Identity library | Replaces the driver's built-in code to obtain and cache Managed Identity tokens with the Azure Identity library. This change adds Managed Identity support for more Azure services over what the driver previously supported. |
| Made MSAL an optional dependency | Made msal4j an optional dependency again. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `azure-security-keyvault-keys`, `antlr4-runtime`, `bcprov-jdk15on`, `bcpkix-jdk15on`, and `msal`. |
| Update to dynamically check for `ExtendedSocketOption` class | Addresses an error where missing `ExtendedSocketOptions` was returning a `NoClassDefFoundError`. |

### Fixes in 12.2

| Fix | Details |
| --- | --- |
| Fixed null SQL state and zero error code when database exception is thrown | Fix for an issue where, after SQL Error, the SQL State and error code showed incorrect information. [GitHub Issue #2015](https://github.com/microsoft/mssql-jdbc/issues/2015). |
| Fixed Idle Connection recovery so that `unprocessedResponseCount` isn't over-decremented | `unprocessedResponseCount` needs to only be decremented when `doneToken.isFinal` is true, it was being decremented regardless. [GitHub Issue #1971](https://github.com/microsoft/mssql-jdbc/issues/1971). |
| Fixed connecting to the wrong SQLServer host | Fixes a concurrency issue where, when a driver is connecting to multiple SQLServer hosts, a connection could be established to the wrong host. [GitHub Issue #1964](https://github.com/microsoft/mssql-jdbc/issues/1964). |
| Fixed incorrect `updateCount` | The incorrect update count can happen in both true/false cases for `enablePrepareOnFirstPreparedStatementCall` and for both prepexec/prepare. [GitHub Issue #1961](https://github.com/microsoft/mssql-jdbc/issues/1961). |
| Fixed concurrency issues in encrypt/decrypt obfuscation methods for truststore password | Added locks to encrypt/decrypt in truststore password obfuscation. [GitHub Issue #1939](https://github.com/microsoft/mssql-jdbc/issues/1939). |
| Fixed cache account name casing issue | Fixes an issue where account names were sent to the Microsoft Authentication Library with case-sensitivity, leading to repeated login requests. [GitHub Issue #1923](https://github.com/microsoft/mssql-jdbc/issues/1923). |
| Fixed query cancellation bug | Fixed query cancellation bug that intermittently occurs in batch queries. [GitHub Issue #1896](https://github.com/microsoft/mssql-jdbc/issues/1896). |
| Fixed callable statement errors | Fixes callable statement "index out of bounds" and "parameter not defined" errors. [GitHub Issue #1871](https://github.com/microsoft/mssql-jdbc/issues/1871). |
| Fixed check for DONE token when fetching result sets | Adds a missed case to previous DONE_ERROR fix, where the driver ignored DONE_ERROR status from the server resulting from a killed session. [GitHub Issue #1846](https://github.com/microsoft/mssql-jdbc/issues/1846). [GitHub Issue #1505](https://github.com/microsoft/mssql-jdbc/issues/1505). |
| Ensure that `batchParamValues` is cleared in all cases when executing a batch | Addresses an issue where batches weren't properly cleared on failure when using bulk update. [GitHub Issue #1767](https://github.com/microsoft/mssql-jdbc/issues/1767). |
| Fixed precision sent when using `BigDecimal` | Fixes an issue where, by default, `BigDecimal` values were sent with maximum precision, which could result in undesired decimal rounding. [GitHub Issue #1489](https://github.com/microsoft/mssql-jdbc/issues/1489). [GitHub Issue #942](https://github.com/microsoft/mssql-jdbc/issues/942) |
| Fixed attestation protocol `NONE` to work in all cases | Fixed logic behind `NONE` attestation protocol to work in all cases, not just specific ones. |
| Fixed race condition in `SecureStringUtil` | Fixed a race condition in `SecureStringUtil` during creation of `SecureStringUtil`. |

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2223050)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 12.2.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2222954)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2223050&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2222954&clcid=0x40a)

<a id="112"></a>

## 11.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.4 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338465)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338345)**

Release number: 11.2.4  
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x40a)

### 11.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 11.2. | &bull; &nbsp; [GitHub, 11.2.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v11.2.0).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 11.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-11.20.jre17.jar file from the 11.2 package should be used with Java 17. |
| Compatible with Java Development Kit (JDK) version 18.0, 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 11.2 for SQL Server is now compatible with Java Development Kit (JDK) version 18.0 in addition to JDK 17.0, 11.0 and 1.8. |

### 11.2 Releases

Release number: 11.2.4  
Released: October 13, 2025

Fixed issues in 11.2.4:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.4 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338465)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338345)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338465&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338345&clcid=0x40a)

Release number: 11.2.3  
Released: January 12, 2023

Fixed issues in 11.2.3:

- Fixed null SQL state and zero error code when database exception is thrown
- Fixed incorrect update counts when timeout occurs in batch queries
- Fixed incorrect token expiration date when using Azure Functions
- Fixed connecting to the wrong SQLServer host

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2221563)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2222207)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2221563&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2222207&clcid=0x40a)

Release number: 11.2.2  
Released: December 15, 2022

Fixed issues in 11.2.2:

- Fixed Idle Connection Resiliency bug
- Clear prepared statement handle cache on idle reconnect
- Fixed callable statement index out of bounds error
- Fixed check for DONE token when fetching result sets
- Fixed intermittent error: "Internal error during decryption: Tag mismatch!"

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2220143)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2220142)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2220143&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2220142&clcid=0x40a)

Release number: 11.2.1  
Released: September 8, 2022

Fixed issues in 11.2.1:

- Made `com.microsoft.azure:msal4j` an optional dependency
- Fixed a query cancellation bug that intermittently occurred in batch queries

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2217800)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2217551)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2217800&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2217551&clcid=0x40a)

Release number: 11.2.0  
Released: August 4, 2022

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2202911)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 11.2.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2203102)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2202911&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2203102&clcid=0x40a)

### New features in 11.2

| Feature | Details |
| --- | --- |
| Java 18 support | The driver is now compatible with Java Development Kit (JDK) version 18.0 in addition to JDK 17.0, 11.0 and 1.8. |
| Added Configurable IPv6 Support | The IP address preference for the client application can now be set between IPv4 and IPv6. Use the new `ipaddresspreference` connection setting to control the behavior. For more information, see [Setting the connection properties](setting-the-connection-properties.md). |
| Added support for prepare method selection | Added new connection string property `prepareMethod` to toggle between use of `sp_prepare` and `sp_prepexec`. Use the new `prepareMethod` connection setting to control the behavior. For more information, see [Setting the connection properties](setting-the-connection-properties.md). |
| Added `serverCertificate` connection property for encrypt=strict | Added a `serverCertificate` property that's the path to the server certificate file (in PEM format). Used for validation when using encrypt set to strict. For more information, see [Setting the connection properties](setting-the-connection-properties.md). |
| Cache parameter metadata calls | Encryption-related information for parameterized queries can now be cached. See [Use Always Encrypted with the JDBC driver](using-always-encrypted-with-the-jdbc-driver.md). |
| Added support for bulk insert of null GUID values | Resolves an issue where insertion of null values wasn't possible in bulk insert mode. |
| Added support for caching managed identity tokens | Allow for caching of tokens obtained from managed identity endpoints. |

### Changes in 11.2

| Change | Details |
| --- | --- |
| TDS 8.0 support by adding "strict" option to encrypt connection property | **BREAKING CHANGE** Encrypt connection property is now of type string. |
| Added check for negotiated ALPN | Checks to make sure to Application-Layer Protocol is successfully negotiated. |
| Added an option for `enclaveAttestationProtocol` | Added option for `NONE` protocol so that secure enclaves can be used without attestation. |
| Allow `serverName` to be reordered in connection string | Validate that the `serverName` field of the connection string doesn't have an equal sign. |
| Added better error logging for missing MSAL library | Added an error message when MSAL is missing when using `ActiveDirectoryServicePrincipal`. |
| Refactored Idle Connection Resiliency timeout to use existing `SharedTimer` | Improved efficiency with Idle Connection Resiliency by using the existing `SharedTimer`. |
| Send TDS version 8 in Login7 when in strict mode | Added additional information to Login7 packet by including TDS version 8 when encrypt=strict. |
| Changed default `loginTimeout` value to 30s | Changed the default `loginTimeout` value from 15 seconds to 30 seconds to allow more time for initial connections to be resolved before timing out. |
| `msal4j` dependency is now explicit | Added an explicit dependency for `msal4j` (was a transitive dependency in previous releases). |
| Updated dependencies | Updated dependency versions for `azure-identity` and `azure-security-keyvault-keys`. |

### Fixes in 11.2

| Fix | Details |
| --- | --- |
| Fixed error caused by `preparedMethod=prepare` | Fixed intermittent null prepared statement handle error caused by `sp_prepare` when used with batch queries [GitHub Issue #1880](https://github.com/microsoft/mssql-jdbc/issues/1880). |
| Fixed an error where establishing multiple connections in parallel can throw an `IndexOutOfBoundsException` | Fixed race condition with `addressList`, which might result in `IndexOutOfBoundsException` when establishing multiple connections [GitHub Issue #1852](https://github.com/microsoft/mssql-jdbc/issues/1852). |
| Fixed assertion fails that happens when canceling "insert into" statement | Fix for an issue where the driver might assert when canceling a statement [GitHub Issue #1849](https://github.com/microsoft/mssql-jdbc/issues/1849). |
| Fixed an exception not being thrown as expected when the session is killed in SQL database | Added check for DONE_ERROR status token, which might occur from a killed session on the server [GitHub Issue #1846](https://github.com/microsoft/mssql-jdbc/issues/1846). |
| Managed Identity Retry interval | Fixed Managed Identity retry interval to properly back off exponentially [GitHub Issue #1765](https://github.com/microsoft/mssql-jdbc/issues/1765). |
| Removed an extra call to `executeCommand()` within `connectionCommand()` | Removed an extra call to `executeCommand` that was causing performance issues for some users [GitHub Issue #1669](https://github.com/microsoft/mssql-jdbc/issues/1669). |
| Fixed unknown token error with `selectMethod` | Fixed unknown token error `0xA3` when `selectMethod` cursor is used with data classification. |

<a id="102"></a>

## 10.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.4 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2338542)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2338466)**

Release number: 10.2.4
Released: October 13, 2025

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338542&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2338466&clcid=0x40a)

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.3 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2222206)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.3 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2221562)**

Release number: 10.2.3  
Released: January 12, 2023

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2222206&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2221562&clcid=0x40a)

Release number: 10.2.2  
Released: December 13, 2022

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2220052)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2220051)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2220052&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2220051&clcid=0x40a)

Release number: 10.2.1  
Released: May 12, 2022

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2195718)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2195832)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2195718&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2195832&clcid=0x40a)

### 10.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 10.2. | &bull; &nbsp; [GitHub, 10.2.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v10.2.0).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 10.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-10.20.jre17.jar file from the 10.2 package should be used with Java 17. |
| Compatible with Java Development Kit (JDK) version 17.0, 11.0, and 1.8. | Microsoft JDBC Driver 10.2 for SQL Server is now compatible with Java Development Kit (JDK) version 17.0 in addition to JDK 11.0 and 1.8. |

### 10.2 Releases

Release number: 10.2.4  
Released: October 13, 2025

Fixed issues in 10.2.4:

- Addressed CVE-2025-59250: JDBC Driver for SQL Server Spoofing Vulnerability: Improper input validation in JDBC Driver for SQL Server allows an unauthorized attacker to perform spoofing over a network.

Release number: 10.2.3  
Released: January 12, 2023

Fixed issues in 10.2.3:

- Fixed incorrect update counts when timeout occurs in batch queries
- Fixed incorrect token expiration date when using Azure Functions
- Fixed null SQL state and zero error code when database exception is thrown

Release number: 10.2.2  
Released: December 13, 2022

Fixed issues in 10.2.2:

- Clear prepared statement cache on idle connection resiliency reconnects
- Fix for setting `KeepAlive` extended options
- Fixed issue where the driver might assert when canceling a statement
- Fixed callable statement index out of bounds error
- Fixed issue not checking for DONE token errors so exceptions are ignored
- Fixed query cancellation bug

Release number: 10.2.1  
Released: May 12, 2022

Fixed issues in 10.2.1:

- Changed Idle Connection Resiliency timeout to use existing `SharedTimer`
- Fixed Managed Identity authentication retry interval to exponentially back off properly
- Removed extraneous call to `executeCommand()` within `connectionCommand()`

Release number: 10.2.0  
Released: January 31, 2022

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2186163)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 10.2.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2186164)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2186163&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2186164&clcid=0x40a)

### New features in 10.2

| Feature | Details |
| --- | --- |
| Java 17 support | The driver is now compatible with Java Development Kit (JDK) version 17.0 in addition to JDK 11.0 and 1.8. |
| Idle Connection Resiliency support | Idle Connection Resiliency is now supported. See [Connection resiliency (JDBC)](connection-resiliency.md). |
| Multi-user Key Store Providers | The driver now supports Key Store providers at the connection and statement level to support multi-user scenarios. See [Use Always Encrypted with the JDBC driver](using-always-encrypted-with-the-jdbc-driver.md). |

### Changes in 10.2

| Change | Details |
| --- | --- |
| Default encrypt to true | **BREAKING CHANGE** TLS encryption is enabled by default. |
| Certificate validation when encrypt = false | **BREAKING CHANGE** When encrypt = false but the server requires encryption, the certificate is validated based on the `trustServerCertificate` connection setting. |
| `aadSecurePrincipalId` and `aadSecurePrincipalSecret` deprecated | The `aadSecurePrincipalId` and `aadSecurePrincipalSecret` connection properties are deprecated. Use username and password instead. |
| getAADSecretPrincipalId API removed | **BREAKING CHANGE** The getAADSecretPrincipalId API is removed for security reasons. |
| `SQL_variant` support | Added support for `SQL_variant` data type when retrieving `DateTimeOffset`. |
| Nonblocking random in Linux | Updated to use a nonblocking random call when generating a GUID for enclave packages. |
| CNAME resolution for realm | Added CNAME resolution when realm is specified. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `azure-security-keyvault-keys`, `gson`, and `bouncycastle`. |

### Fixes in 10.2

| Fix | Details |
| --- | --- |
| TDSParser stuck on TDS_COLMETADATA | Fixed: TDSParser stuck on TDS_COLMETADATA, which could result in certain queries not responding. [GitHub Issue #1661](https://github.com/microsoft/mssql-jdbc/issues/1661) |

<a id="94"></a>

## 9.4

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.4.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2183120)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.4.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2183223)**

Release number: 9.4.1  
Released: December 7, 2021

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2183120&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2183223&clcid=0x40a)

### 9.4 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 9.4. | &bull; &nbsp; [GitHub, 9.4.0](https://github.com/Microsoft/mssql-jdbc/releases/tag/v9.4.0).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 9.4 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-9.4.0.jre16.jar file from the 9.4 package should be used with Java 16. |
| Compatible with Java Development Kit (JDK) version 16.0, 11.0, and 1.8. | Microsoft JDBC Driver 9.4 for SQL Server is now compatible with Java Development Kit (JDK) version 16.0 in addition to JDK 11.0 and 1.8. |

### 9.4 Releases

Version number: 9.4.1  
Released: December 07, 2021

Fixed issues in 9.4.1:

- Fixed a potential issue where the driver stops responding when it encounters unsupported TDS_COLMETADATA
- Fixed conversion of `LocalDateTime` and `LocalTime` to `String` in Bulk Copy

Version number: 9.4.0  
Released: July 30, 2021

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.4.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2168495)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.4.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2168494)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2168495&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2168494&clcid=0x40a)

### New features in 9.4

| Feature | Details |
| --- | --- |
| Java 16 support | The driver is now compatible with Java Development Kit (JDK) version 16.0 in addition to JDK 11.0 and 1.8. |
| Replication connection support | Replication connections are now supported. See [Setting the connection properties](setting-the-connection-properties.md). |
| Custom Kerberos authentication realm | The driver now supports specifying a custom authentication realm when using Kerberos authentication. See [Setting the connection properties](setting-the-connection-properties.md). |
| Open Connection Retry | The `connectRetryCount` and `connectRetryInterval` connection properties are added to configure automatic retries when opening connections. See [Setting the connection properties](setting-the-connection-properties.md) for details on these new properties. |

### Changes in 9.4

| Change | Details |
| --- | --- |
| Azure Key Vault Provider | Multiple, successive connections can be opened that specify different Azure Key Vault provider information. |
| Updated error messages | Error messages related to Enclave exceptions now include a link to a troubleshooting guide.<br />Error messages related to Active Directory authentication failures now include the error string from the underlying library. |
| Driver version sent to server | The driver version is now correctly sent to the database during `PRELOGIN`. |
| Client process ID | The client process ID is now sent to the server when running on Java 9+. Java 8 keeps the previous functionality of sending `0` for the client process ID. |
| Updated dependencies | Updated dependency versions for `azure-identity`, `azure-security-keyvault-keys`, `gson`, `antlr`, and `bouncycastle`. |
| Removed unnecessary references | Removed unused Java 9 specific class references from the Java 8 jar |

### Fixes in 9.4

| Fix | Details |
| --- | --- |
| [GitHub Issue #1499](https://github.com/microsoft/mssql-jdbc/issues/1499) | Fixed: Batch fails when always encrypted is enabled in the connection string and `clearParameters` is called. |
| [GitHub Issue #1632](https://github.com/microsoft/mssql-jdbc/issues/1632) | Fixed: Small memory leak on new connection. |
| [GitHub Issue #1565](https://github.com/microsoft/mssql-jdbc/issues/1565) | Fix for an issue where `trustStorePassword` is null when using `applicationIntent=ReadOnly` |
| [GitHub Issue #1568](https://github.com/microsoft/mssql-jdbc/issues/1568) | Fix for an issue where redirected token contains named instance in servername |
| [GitHub Issue #1531](https://github.com/microsoft/mssql-jdbc/issues/1531) | Fixed potential integer overflow in `TDSWriter.writeString()` |

<a id="92"></a>

## 9.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.2.1 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2155948)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.2.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2155949)**

Version number: 9.2.1  
Released: March 02, 2021

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2155948&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2155949&clcid=0x40a)

### 9.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 9.2. | &bull; &nbsp; [GitHub, 9.2.1](https://github.com/Microsoft/mssql-jdbc/releases/tag/v9.2.1).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 9.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-9.2.1.jre15.jar file from the 9.2 package should be used with Java 15. |
| Compatible with Java Development Kit (JDK) version 15.0, 11.0, and 1.8. | Microsoft JDBC Driver 9.2 for SQL Server is now compatible with Java Development Kit (JDK) version 15.0 in addition to JDK 11.0 and 1.8. |

### 9.2 Releases

Version number: 9.2.1  
Released: March 02, 2021

Fixed issues in 9.2.1:

- Fix for an issue with client secret being empty during `ActiveDirectoryServicePrincipal` authentication in Azure environment.

Version number: 9.2.0  
Released: January 29, 2021

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.2.0 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2153622)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 9.2.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2153521)**

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2153622&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2153521&clcid=0x40a)

### Support for JDK 15

Microsoft JDBC Driver 9.2 for SQL Server is now compatible with Java Development Kit (JDK) version 15.0 in addition to JDK 11.0 and 1.8.

### Added support for Azure Active Directory Interactive Authentication

| Authentication type addition | Details |
| --- | --- |
| Microsoft JDBC Driver 9.2 for SQL Server now supports authentication to Azure Key Vault via interactive authentication. | See [Connect using Microsoft Entra authentication](connecting-using-azure-active-directory-authentication.md). |

### Added support for Azure Active Directory Service Principal Authentication

| Authentication type addition | Details |
| --- | --- |
| Microsoft JDBC Driver 9.2 for SQL Server now supports authentication to Azure Key Vault using the client ID and secret of a service principal identity. | See [Connect using Microsoft Entra authentication](connecting-using-azure-active-directory-authentication.md). |

### Updated Azure Key Vault library to use modern Azure Key Vault library

| Library changes for Azure Key Vault | Details |
| --- | --- |
| Microsoft JDBC Driver 9.2 migrated from the previous-generation Azure Key Vault library and `ADAL` libraries to the more modern Azure Key Vault and Azure Identity equivalents. | **DEPENDENCY CHANGE** Make sure you update your application dependencies if you take advantage of Azure Active Directory authentication or Azure Key Vault. See the dependency requirements when [work with the Azure Key Vault provider](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md#work-with-the-azure-key-vault-provider) or [Azure Active Directory authentication](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md#work-with-azure-active-directory-authentication) |

### Enabled useBulkCopyForBatchInsert for non-Azure Synapse Analytics servers

| `useBulkCopyForBatchInsert` changes for non Azure Synapse Analytics servers | Details |
| --- | --- |
| Microsoft JDBC Driver 9.2 now allows bulk copy API for batch insert operation against non-Azure Synapse Analytics servers. | See [Using bulk copy API for batch insert operation](use-bulk-copy-api-batch-insert-operation.md). |

<a id="84"></a>

## 8.4

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 8.4 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2137600)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 8.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2137502)**

Version number: 8.4.1  
Released: August 27, 2020

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2137600&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2137502&clcid=0x40a)

### 8.4 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 8.4. | &bull; &nbsp; [GitHub, 8.4.1](https://github.com/Microsoft/mssql-jdbc/releases/tag/v8.4.1).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 8.4 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-8.4.1.jre14.jar file from the 8.4 package should be used with Java 14. |
| Compatible with Java Development Kit (JDK) version 14.0, 11.0, and 1.8. | Microsoft JDBC Driver 8.4 for SQL Server is now compatible with Java Development Kit (JDK) version 14.0 in addition to JDK 11.0 and 1.8. |

### 8.4 Releases

Version number: 8.4.1  
Released: August 27, 2020  
Fixed issues:

- Fix for an issue with `SQLServerConnectionPoolProxy` not being compatible with `delayLoadingLobs`
- Fixed a potential `NullPointerException` issue with `delayLoadingLobs`
- Fix for an issue with decrypting column encryption keys when using the Windows Certificate Store

Version number: 8.4.0  
Released: July 31, 2020

### Support for JDK 14

Microsoft JDBC Driver 8.4 for SQL Server is now compatible with Java Development Kit (JDK) version 14.0 in addition to JDK 11.0 and 1.8.

### Added support for authentication to Azure Key Vault using Managed Identity

| Authentication type addition | Details |
| --- | --- |
| Microsoft JDBC Driver 8.4 for SQL Server now supports authentication to Azure Key Vault using Managed Identity. | See [Use Always Encrypted with the JDBC driver](using-always-encrypted-with-the-jdbc-driver.md). |

### Extended support for bulk copy for Azure Data Warehouse

| Bulk copy changes for Azure Data Warehouse | Details |
| --- | --- |
| Microsoft JDBC Driver 8.4 adds a new connection property, `sendTemporalDataTypesAsStringForBulkCopy`. This boolean property is TRUE by default. | See [Using bulk copy with the JDBC driver](using-bulk-copy-with-the-jdbc-driver.md). |

### Added support for Azure SQL DNS caching

| DNS Caching | Details |
| --- | --- |
| Microsoft JDBC Driver 8.4 for SQL Server now supports DNS caching against SQL Server on Azure VMs. | &nbsp; |

### Added backward compatibility for streaming LOB objects

| LOB Streaming | Details |
| --- | --- |
| Microsoft JDBC Driver 8.4 for SQL Server added a new connection property `delayLoadingLobs`. | Setting `delayLoadingLobs` to FALSE causes all LOB objects retrieved from the `ResultSet` to not be streamed. This setting means that the driver loads the entire LOB object into memory at once, similar to how the driver was functioning before version 6.4 release. |

### Added support for client certificate authentication for loopback scenarios

| Client certificate authentication | Details |
| --- | --- |
| Microsoft JDBC Driver 8.4 for SQL Server added a new authentication method called client certificate authentication for loopback scenarios. | See [Client Certificate Authentication for Loopback Scenarios](client-certification-authentication-for-loopback-scenarios.md). |

<a id="82"></a>

## 8.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 8.2 for SQL Server (zip)](https://go.microsoft.com/fwlink/?linkid=2122433)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 8.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122536)**

Version number: 8.2.2
Released: March 24, 2020

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a zip file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122433&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122536&clcid=0x40a)

### 8.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 8.2. | &bull; &nbsp; [GitHub, 8.2.2](https://github.com/Microsoft/mssql-jdbc/releases/tag/v8.2.2).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 8.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-8.2.2.jre11.jar file from the 8.2 package should be used with Java 11. |
| Compatible with Java Development Kit (JDK) version 13.0, 11.0, and 1.8. | Microsoft JDBC Driver 8.2 for SQL Server is now compatible with Java Development Kit (JDK) version 13.0 in addition to JDK 11.0 and 1.8. |

### 8.2 Releases

Version number: 8.2.2  
Released: March 24, 2020  
Fixed issues:

- Added an option to configure the list of trusted Azure Key Vault endpoints

Version number: 8.2.1  
Released: February 26, 2020  
Fixed issues:

- Fixed a potential `NullPointerException` issue when retrieving data as `java.time.LocalTime` or `java.time.LocalDate` type with `SQLServerResultSet.getObject()`.

Version number: 8.2.0  
Released: January 31, 2020

### Support for JDK 13

Microsoft JDBC Driver 8.2 for SQL Server is now compatible with Java Development Kit (JDK) version 13.0 in addition to JDK 11.0 and 1.8.

### Always Encrypted with secure enclaves

Microsoft JDBC Driver 8.2 for SQL Server now supports Always Encrypted with secure enclaves. For more details and sample code, see [Using Always Encrypted with secure enclaves with the JDBC driver](using-always-encrypted-with-secure-enclaves-with-the-jdbc-driver.md).

### Performance Improvement when Retrieving Temporal Datatypes from SQL Server <sup>1</sup>

| Temporal Datatypes change | Details |
| --- | --- |
| Microsoft JDBC Driver 8.2 for SQL Server has improved performance when retrieving temporal data types from SQL Server. | This change eliminates unnecessary temporal data type conversions by eliminating the use of java.util.Calendar wherever possible. |
| This performance improvement affects the following list of temporal data types; in the format "SQL Server data type" (Java mapping). | **date** (`java.sql.Date`), **datetime** (`java.sql.Timestamp`), **datetime2** (`java.sql.Timestamp`), **smalldatetime** (`java.sql.Timestamp`), and **time** (`java.sql.Time`). |

<sup>1</sup> Due to the differences in how time zones are handled between `java.util.Calendar` and `java.time.LocalDateTime` API, temporal data types with a user provided `java.util.Calendar` object associated with it or `microsoft.sql.DateTimeOffset` data types don't benefit from this improvement.

### Deployment of mssql-jdbc_auth-\<version>-\<arch>.dll (previously sqljdbc_auth.dll) to Maven Repository

| `sqljdbc_auth.dll` change | Details |
| --- | --- |
| Starting with Microsoft JDBC Driver 8.2 for SQL Server, the driver relies on `mssql-jdbc_auth-<version>.<arch>.dll` instead of `sqljdbc_auth.dll` to use Azure Active Directory Authentication feature. | |
| The DLL is uploaded to Maven repository for easier access. | See [mssql-jdbc_auth](https://search.maven.org/artifact/com.microsoft.sqlserver/mssql-jdbc_auth). |

### 8.2 Known issues

| Known issues | Details |
| --- | --- |
| When using Always Encrypted with secure enclaves with Java 8. | Users must include BouncyCastle Provider as a dependency OR map/load a security provider, which supports the RSASSA-PSS signature algorithm. |

<a id="74"></a>

## 7.4.1

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.4.1 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122712)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.4.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122613)**

Version number: 7.4.1  
Released: August 2, 2019

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122712&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122613&clcid=0x40a)

### 7.4 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 7.4. | &bull; &nbsp; [GitHub, 7.4.1](https://github.com/Microsoft/mssql-jdbc/releases/tag/v7.4.1).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 7.4 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-7.4.1.jre11.jar file from the 7.4 package should be used with Java 11. |
| Compatible with Java Development Kit (JDK) version 12.0, 11.0, and 1.8. | Microsoft JDBC Driver 7.4 for SQL Server is now compatible with Java Development Kit (JDK) version 12.0 in addition to JDK 11.0 and 1.8. |

### 7.4 Releases

Version number: 7.4.1  
Released: August 2, 2019  
Fixed issues:

- Reverted new `hashCode()` and `equals()` API implementations from `SQLServerDataTable` and `SQLServerDataColumn` as the API change broke backward compatibility

Version number: 7.4.0  
Released: July 31, 2019

### Support for JDK 12

Microsoft JDBC Driver 7.4 for SQL Server is now compatible with Java Development Kit (JDK) version 12.0 in addition to JDK 11.0 and 1.8.

### Introduces NTLM authentication

| NTLM change | Details |
| --- | --- |
| Supports NTLM authentication mode. | This mode of authentication allows both Windows and non-Windows clients to authenticate themselves against SQL Server using Windows domain users. |
| More details and a sample application to use this authentication mode. | See [Using NTLM Authentication to connect to SQL Server](using-ntlm-authentication-to-connect-to-sql-server.md). |

### Introduces querying ParameterMetaData via *useFmtOnly*

| `useFmtOnly` change | Details |
| --- | --- |
| `useFmtOnly` connection property added. | This feature allows users to optionally query `ParameterMetaData` via the `SET FMTONLY ON` legacy API. This setting is useful for scenarios where `sp_describe_undeclared_parameters` doesn't perform as expected. |
| More details and limitations. | See [Retrieving ParameterMetaData via useFmtOnly](using-usefmtonly.md) |

### Updated *Microsoft Azure Key Vault SDK for Java*, version 1.2.1

| Key Vault SDK change | Details |
| --- | --- |
| Updated its Maven dependency on *Microsoft Azure Key Vault SDK for Java* to version 1.2.1. | &nbsp; |
| Removes *Microsoft Azure SDK for Key Vault WebKey* as a Maven dependency. | &nbsp; |
| More details. | See [Feature dependencies of the Microsoft JDBC Driver for SQL Server](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md). |

### 7.4 Known issues

| Known issues | Details |
| --- | --- |
| When using NTLM Authentication. | Enabling Extended Protection and encrypted connections at the same time is currently not supported. |
| When using `useFmtOnly`. | Deficiencies in SQL parsing logic can cause some issues with the feature. For more information and workaround suggestions, see [Retrieving ParameterMetaData via useFmtOnly](using-usefmtonly.md). |

<a id="72"></a>

## 7.2.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.2.2 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122435)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.2.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122434)**

Version number: 7.2.2  
Released: April 16, 2019

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122435&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122434&clcid=0x40a)

### 7.2 Compliance

| Compliance change | Details |
| --- | --- |
| Download the latest updates for JDBC Driver 7.2. | &bull; &nbsp; [GitHub, 7.2.2](https://github.com/Microsoft/mssql-jdbc/releases/tag/v7.2.2).<br />&bull; &nbsp; [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). |
| Fully compliant with JDBC API Specification 4.2. | The jars in the 7.2 package are named according to Java version compatibility.<br /><br />For example, the mssql-jdbc-7.2.2.jre11.jar file from the 7.2 package should be used with Java 11. |
| Compatible with Java Development Kit (JDK) version 11.0 in addition to JDK 1.8. | Microsoft JDBC Driver 7.2 for SQL Server is now compatible with Java Development Kit (JDK) version 11.0 in addition to JDK 1.8. |

### 7.2 Releases

Version number: 7.2.2  
Released: April 16, 2019  
Fixed issues:

- Fixed issues with ActivityIDs not getting cleaned up properly

Version number: 7.2.1  
Released: February 11, 2019  
Fixed issues:

- Fixed parsing issues with certain parameterized queries

Version number: 7.2.0  
Released: January 31, 2019

### Active Directory *Managed Identity* (MSI) authentication

| MSI change | Details |
| --- | --- |
| Supports Active Directory Managed Identity (MSI) authentication mode. | This mode of authentication is applicable on Azure Resources with support for the "Identity" feature enabled.<br /><br />Both types of Managed Identities (MSI) are supported by the driver to acquire `accessToken` for establishing secure connection. |
| More details and a sample application to use this authentication mode. | See [Connect using Microsoft Entra authentication](connecting-using-azure-active-directory-authentication.md). |

### Introduces *Open Service Gateway Initiative* (OSGi) support

| OSGi change | Details |
| --- | --- |
| `DataSourceFactory` implementation added. | &bull; &nbsp; `org.osgi.service.jdbc.DataSourceFactory`<br />&bull; &nbsp; `com.microsoft.sqlserver.jdbc.osgi.SQLServerDataSourceFactory` |
| `Activator` implementation added. | &bull; &nbsp; `org.osgi.framework.BundleActivator`<br />&bull; &nbsp; `com.microsoft.sqlserver.jdbc.osgi.Activator` |

### Introduces *SQLServerError* APIs

| Error API change | Details |
| --- | --- |
| SQLServerError API introduced. | Getter APIs to retrieve more details about the error generated from the server.<br /><br />&bull; &nbsp; `SQLServerException.getSQLServerError()`<br />&bull; &nbsp; `SQLServerError` |
| More details. | See [Handling errors](handling-errors.md). |

### Updated *Microsoft Azure Active Directory Authentication Library (ADAL4J) for Java*, version 1.6.3

| ADAL4J change | Details |
| --- | --- |
| Updated its Maven dependency on ADAL4J to version 1.6.3. | &nbsp; |
| Introduces *Java Client Runtime for AutoRest* as a Maven dependency, version 1.6.5. | &nbsp; |
| More details. | See [Feature dependencies of the Microsoft JDBC Driver for SQL Server](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md). |

### Updated *Microsoft Azure Key Vault SDK for Java*, version 1.2.0

| Key Vault SDK change | Details |
| --- | --- |
| Updated its Maven dependency on *Microsoft Azure Key Vault SDK for Java* to version 1.2.0. | &nbsp; |
| Introduces *Microsoft Azure SDK for Key Vault WebKey* as a Maven dependency, version 1.2.0. | &nbsp; |
| More details. | See [Feature dependencies of the Microsoft JDBC Driver for SQL Server](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md). |

### 7.2 Known issues

| Known issues | Details |
| --- | --- |
| Parameterized queries, in certain cases. | An update of the 7.2.0 version, v7.2.1, was released in February 2019 to address this issue. |
| Cleaning up of `ActivityId`s. | An update of the 7.2.1 version, v7.2.2, was released in April 2019 to address this issue. |

## 7.0

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.0 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122713)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 7.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122614)**

Version number: 7.0.0  
Released: July 31, 2018

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122713&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122614&clcid=0x40a)

Microsoft JDBC Driver 7.0 for SQL Server is fully compliant with JDBC API Specification 4.2. The jars in the 7.0 package are named according to Java version compatibility. For example, the mssql-jdbc-7.0.0.jre10.jar file from the 7.0 package should be used with Java 10.

### Support for JDK 10

Microsoft JDBC Driver 7.0 for SQL Server is now compatible with Java Development Kit (JDK) version 10.0 in addition to JDK 1.8. This update also exposes the driver's `Automatic-Module-Name` as `com.microsoft.sqlserver.jdbc` through its MANIFEST file.

### Support for spatial data types

Microsoft JDBC Driver 7.0 for SQL Server now provides support for SQL Server spatial data types Geography and Geometry. For more information about spatial data type APIs and how to use them, see [Using spatial data types](use-spatial-datatypes.md).

### Implementation for JDBC 4.3 introduced java.sql.Connection APIs beginRequest() and endRequest()

Microsoft JDBC Driver 7.0 for SQL Server now implements `beginRequest()` and `endRequest()` APIs from the `java.sql.Connection` class. These APIs were introduced with JDBC 4.3 specifications and JDK 9. For more information about the driver's implementation of these APIs, see [JDBC 4.3 compliance for the JDBC driver](jdbc-4-3-compliance-for-the-jdbc-driver.md).

### Support for SQL Data Discovery and Classification

Microsoft JDBC Driver 7.0 for SQL Server provides support for SQL Data Discovery and Classification with any target database that supports this feature. The driver now exposes `SQLServerResultSet.getSensitivityClassification()` APIs to extract this information from the fetched `ResultSet`.

For more information about how to use this feature with the JDBC Driver, see [SQL Data Discovery and Classification JDBC Sample](data-discovery-classification-sample.md).

### Added connection property: useBulkCopyForBatchInsert

Microsoft JDBC Driver 7.0 for SQL Server introduces a new connection property, `useBulkCopyForBatchInsert`. This property is supported only for Azure Synapse Analytics.

This property is disabled by default. You can enable it to increase performance of user applications when you're pushing large amounts data to Azure Synapse Analytics. Enabling this property changes the behavior of batch insert operations to switch to bulk copy operations with user-provided data. For more information about this property and its limitations, see [Using bulk copy API for batch insert operation](use-bulk-copy-api-batch-insert-operation.md).

### Added connection property: cancelQueryTimeout

Microsoft JDBC Driver 7.0 for SQL Server introduces a new connection property, `cancelQueryTimeout`, to cancel `queryTimeout` on `java.sql.Connection` and `java.sql.Statement` objects.

### Added Azure Key Vault Provider constructors

Microsoft JDBC Driver 7.0 for SQL Server reintroduces a previously removed constructor, for `SQLServerColumnEncryptionAzureKeyVaultProvider`. It allowed authentication through a custom method implemented over `SQLServerKeyVaultAuthenticationCallback` to fetch an access token.

The new constructors have the following definition:

```java
/* This constructor is added to provide backward compatibility with 6.0
* version of the driver. It is marked deprecated for removal in the next
* stable release.
*/
@Deprecated
public SQLServerColumnEncryptionAzureKeyVaultProvider(
        SQLServerKeyVaultAuthenticationCallback authenticationCallback,
        ExecutorService executorService) throws SQLServerException;

/*New constructor to replace the above constructor*/
public SQLServerColumnEncryptionAzureKeyVaultProvider(
            SQLServerKeyVaultAuthenticationCallback authenticationCallback) throws SQLServerException;
```

### Updated "Microsoft Azure Active Directory Authentication Library (ADAL4J) for Java" version: 1.6.0

Microsoft JDBC Driver 7.0 for SQL Server updated its Maven dependency on "Microsoft Azure Active Directory Authentication Library (ADAL4J) for Java" to version 1.6.0. For more information about dependencies, see [Feature dependencies of the Microsoft JDBC Driver for SQL Server](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md).

## 6.4

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.4 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122436)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.4 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122537)**

Version number: 6.4.0  
Released: February 27, 2018

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122436&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122537&clcid=0x40a)

Microsoft JDBC Driver 6.4 for SQL Server is fully compliant with JDBC specifications 4.1 and 4.2. The jars in the 6.4 package are named according to Java version compatibility. For example, the mssql-jdbc-6.4.0.jre8.jar file from the 6.4 package must be used with Java 8.

### Support for JDK 9

The driver supports JDK version 9.0 in addition to JDK 8.0 and 7.0.

### JDBC 4.3 compliance

The driver supports the Java Database Connectivity API 4.3 specification, in addition to 4.1 and 4.2. The JDBC 4.3 API methods are added but not implemented yet. For details, see [JDBC 4.3 compliance for the JDBC driver](jdbc-4-3-compliance-for-the-jdbc-driver.md).

### Added connection property: sslProtocol

A new connection property lets users specify the TLS protocol keyword. Possible values are: "TLS," "TLSv1," "TLSv1.1," and "TLSv1.2." For details, see [SSLProtocol](https://github.com/Microsoft/mssql-jdbc/wiki/SSLProtocol).

### Deprecated connection property: fipsProvider

The connection property `fipsProvider` is removed from the list of accepted connection properties. For details, see the related [GitHub pull request](https://github.com/Microsoft/mssql-jdbc/pull/460).

### Added connection properties for specifying a custom TrustManager

The driver now supports specifying a custom `TrustManager` with added `trustManagerClass` and `trustManagerConstructorArg` connection properties. You can dynamically specify a set of certificates that are trusted on a per-connection basis without modifying the global settings for the Java virtual machine (JVM) environment.

### Added support for datetime/smallDatetime in table-valued parameters

The driver now supports the data types `datetime` and `smallDatetime` when you're using table-valued parameters (TVPs).

### Added support for the sql_variant data type

The JDBC Driver now supports **sql_variant** data types to be used with SQL Server. The **sql_variant** data type is also supported with features such as TVPs and bulk copy with the following limitations:

- **For date values**:

  When you're using a TVP to populate a table that contains `datetime`, `smalldatetime`, or `date` values stored in a **sql_variant** column, calling the `getDateTime()`, `getSmallDateTime()`, or `getDate()` method on the result set doesn't work and throws the following exception:

  `java java.lang.String cannot be cast to java.sql.Timestamp`

  As a workaround, use the `getString()` or `getObject()` method instead.

- **Using a TVP with sql_variant for null values**:

  If you're using a TVP to populate a table and send a NULL value to the **sql_variant** column type, you encounter an exception. Inserting a NULL value with the column type **sql_variant** in a TVP is currently not supported.

### Implemented prepared statement metadata caching

The JDBC Driver has implemented prepared statement metadata caching for performance improvement. The driver now supports caching prepared statement metadata in the driver with `disableStatementPooling` and `statementPoolingCacheSize` connection properties. This feature is disabled by default. For more information, see [Prepared statement metadata caching for the JDBC driver](prepared-statement-metadata-caching-for-the-jdbc-driver.md).

### Added support for Azure AD Integrated Authentication on Linux/macOS

The JDBC Driver now supports Azure Active Directory (Azure AD) Integrated Authentication on all supported operating systems (Windows, Linux, and macOS) with Kerberos. Alternatively, on Windows operating systems, users can authenticate with mssql-jdbc_auth-\<version>-\<arch>.dll.

### Updated "Microsoft Azure Active Directory Authentication Library (ADAL4J) for Java" version: 1.4.0

The JDBC Driver has updated its Maven dependency on "Microsoft Azure Active Directory Authentication Library (ADAL4J) for Java" to version 1.4.0. For more information about dependencies, see [Feature dependencies of the Microsoft JDBC Driver for SQL Server](feature-dependencies-of-microsoft-jdbc-driver-for-sql-server.md).

## 6.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.2 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122616)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122615)**

Version number: 6.2.2  
Released: September 29, 2017

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122616&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122615&clcid=0x40a)

Microsoft JDBC Driver 6.2 for SQL Server is fully compliant with JDBC specifications 4.1 and 4.2. The jars in the 6.2 package are named according to Java version compatibility. For example, the mssql-jdbc-6.2.2.jre8.jar file from the 6.2 package is recommended for use with Java 8.

### 6.2 Releases

Version number: 6.2.2  
Released: October 3, 2017  
Fixed issues:

- Updated ADAL4J dependency to version 1.2.0 and Azure Key Vault dependency to version 1.0.0

Version number: 6.2.1  
Released: July 14, 2017  
Fixed issues:

- Fix for an issue when running queries without parameters using `preparedStatement`

Version number: 6.2.0  
Released: June 30, 2017

> [!NOTE]  
> An issue with the metadata caching improvement was found in the JDBC 6.2 RTW released on June 29, 2017. The improvement was rolled back and new jars (version 6.2.1) were released on July 17, 2017.
>
> Another improvement upgraded the Azure Key Vault dependent library version to 1.0.0, and new jars (version 6.2.2) were released on October 19, 2017.
>
> Download the latest updates for JDBC Driver 6.2 via the above links, [GitHub](https://github.com/Microsoft/mssql-jdbc/releases/tag/v6.2.2), or [Maven Central](https://search.maven.org/search?q=g:com.microsoft.sqlserver). Please update your projects to use the 6.2.2 release jars. For more information, view release notes for [6.2.1](https://github.com/Microsoft/mssql-jdbc/releases/tag/v6.2.1) and [6.2.2](https://github.com/Microsoft/mssql-jdbc/releases/tag/v6.2.2).

### Azure AD support for Linux

Connect your Linux applications to Azure SQL Database by using Azure AD authentication via username/password and access token methods.

### FIPS-enabled JVMs

The JDBC Driver can now be used on JVMs that run in Federal Information Processing Standard (FIPS) 140 compliance mode to meet federal standards on compliance.

### Kerberos authentication improvements

The JDBC Driver now has support for:

- Principal/password method for applications where the Kerberos configuration can't be modified or can't retrieve a new token or keytab. This method can be used for authenticating to a SQL Server instance that allows only Kerberos authentication.
- Cross-realm authentication that uses Kerberos Integrated Authentication without explicitly setting the server SPN. The driver now automatically computes the realm even when it isn't provided.
- Kerberos Constrained Delegation by accepting impersonated user credentials as a GSS credential object via data source. This impersonated credential is then used to establish a Kerberos connection.

### Added timeouts

The JDBC Driver now supports the following configurable timeouts. You can change them based on your application's needs.

- `Query timeout` to control the number of seconds to wait before a timeout occurs when you're running a query.
- `Socket timeout` to specify the number of milliseconds to wait before a timeout occurs on a socket read or accept.

## 6.1

Version number: 6.1.0  
Released: November 17, 2016

Microsoft JDBC Driver 6.1 for SQL Server is fully compliant with JDBC specifications 4.1 and 4.2. This release is the initial open-source release of the JDBC Driver. The source code can be found at the [GitHub v6.1.0 tag](https://github.com/microsoft/mssql-jdbc/releases/tag/v6.1.0). It builds the mssql-jdbc-6.1.0.jre8.jar and mssql-jdbc-6.1.0.jre7.jar files, which correspond to Java version compatibility.

## 6.0

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.0 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122617)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 6.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122714)**

Version number: 6.0.8112  
Released: January 17, 2017

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122617&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122714&clcid=0x40a)

Microsoft JDBC Driver 6.0 for SQL Server is fully compliant with JDBC specifications 4.1 and 4.2. The jars in the 6.0 package are named according to their compliance with the JDBC API version. For example, the sqljdbc42.jar file from the 6.0 package is JDBC API 4.2 compliant. Similarly, the sqljdbc41.jar file is compliant with JDBC API 4.1.

To ensure that you have the right sqljdbc42.jar or sqljdbc41.jar file, run the following lines of code. If the output is "Driver version: 6.0.7507.100," you have the JDBC Driver 6.0 package.

```java
Connection conn = DriverManager.getConnection("jdbc:sqlserver://<server>;encrypt=true;user=<user>;password=<password>;");
System.out.println("Driver version: " + conn.getMetaData().getDriverVersion());
```

### Always Encrypted

The driver supports the Always Encrypted feature in SQL Server 2016. This feature ensures that sensitive data is never seen in plaintext in a SQL Server instance. Always Encrypted works by transparently encrypting the data in the application, so that SQL Server handles only the encrypted data and not plaintext values. Even if the SQL Server instance or the host machine is compromised, all an attacker can get is ciphertext of sensitive data. For details, see [Use Always Encrypted with the JDBC driver](using-always-encrypted-with-the-jdbc-driver.md).

### Internationalized domain names

The driver supports internationalized domain names (IDNs) for server names. For details, see "Using International Domain Names" in the [International features of the JDBC driver](international-features-of-the-jdbc-driver.md) article.

### Parameterized queries

The driver now supports retrieving parameter metadata with prepared statements for complex queries, such as subqueries and/or joins. This improvement is available only when you're using SQL Server 2012 and newer versions.

### Azure Active Directory

Azure AD authentication is a mechanism of connecting to Azure SQL Database using identities in Azure AD. Use Azure AD authentication to centrally manage identities of database users and as an alternative to SQL Server authentication.

You can use JDBC Driver 6.0 to specify your Azure AD credentials in the JDBC connection string to connect to Azure SQL Database. For details, see the authentication property in the [Setting the connection properties](setting-the-connection-properties.md) article.

### Table-valued parameters

TVPs provide an easy way to marshal multiple rows of data from a client application to SQL Server without requiring multiple round trips or special server-side logic for processing the data. You can use TVPs to encapsulate rows of data in a client application and send the data to the server in a single parameterized command. The incoming data rows are stored in a table variable that you can then operate on by using Transact-SQL. For details, see [Using table-valued parameters](using-table-valued-parameters.md).

### Always On Availability Groups

The driver now supports transparent connections to Always On Availability Groups. The driver quickly discovers the current Always On topology of your server infrastructure and connects to the current active server transparently.

## 4.2

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.2 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2122538)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.2 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2122437)**

Version number: 4.2.8112  
Released: August 24, 2015

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122538&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2122437&clcid=0x40a)

Microsoft JDBC Driver 4.2 for SQL Server is fully compliant with JDBC specifications 4.1 and 4.2. The jars in the 4.2 package are named according to their compliance with the JDBC API version. For example, the sqljdbc42.jar file from the 4.2 package is JDBC API 4.2 compliant. Similarly, the sqljdbc41.jar file is compliant with JDBC API 4.1.

To ensure you have the right sqljdbc42.jar or sqljdbc41.jar file, run the following lines of code. If the output is "Driver version: 4.2.6420.100," you have the JDBC Driver 4.2 package.

```java
Connection conn = DriverManager.getConnection("jdbc:sqlserver://<server>;encrypt=true;user=<user>;password=<password>;");
System.out.println("Driver version: " + conn.getMetaData().getDriverVersion());
```

### Support for JDK 8

The driver supports JDK version 8.0 in addition to JDK 7.0, 6.0, and 5.0.

### JDBC 4.1 and 4.2 compliance

The driver supports Java Database Connectivity API 4.1 and 4.2 specifications, in addition to 4.0. For details, see [JDBC 4.1 compliance for the JDBC driver](jdbc-4-1-compliance-for-the-jdbc-driver.md) and [JDBC 4.2 compliance for the JDBC driver](jdbc-4-2-compliance-for-the-jdbc-driver.md).

### Bulk copy

You use the bulk copy feature to quickly copy large amounts of data into tables or views in SQL Server databases. For details, see [Using bulk copy with the JDBC driver](using-bulk-copy-with-the-jdbc-driver.md).

### XA transaction rollback option

The driver has new timeout options for existing automatic rollback of unprepared transactions. For details, see [Understanding XA transactions](understanding-xa-transactions.md).

### New Kerberos principal connection property

The driver uses a new connection property to facilitate flexibility with Kerberos connections. For details, see [Using Kerberos integrated authentication to connect to SQL Server](using-kerberos-integrated-authentication-to-connect-to-sql-server.md).

## 4.1

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.1 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2299365)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.1 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2299693)**

Version number: 4.1.8112  
Released: December 12, 2014

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2299365&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2299693&clcid=0x40a)

### Support for JDK 7

The driver supports JDK version 7.0 in addition to JDK 6.0 and 5.0.

## 4.0

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.0 for SQL Server (self-extracting exe)](https://go.microsoft.com/fwlink/?linkid=2299366)**  
:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Microsoft JDBC Driver 4.0 for SQL Server (tar.gz)](https://go.microsoft.com/fwlink/?linkid=2299694)**

Version number: 4.0.2206  
Released: March 6, 2012

If you need to download the driver in a language other than the one detected for you, you can use these direct links.  
For the driver in a self-extracting exe file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2299366&clcid=0x40a)  
For the driver in a tar.gz file: [Chinese (Simplified)](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x804) | [Chinese (Traditional)](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x404) | [English (United States)](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x409) | [French](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x40c) | [German](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x407) | [Italian](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x410) | [Japanese](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x411) | [Korean](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x412) | [Portuguese (Brazil)](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x416) | [Russian](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x419) | [Spanish](https://go.microsoft.com/fwlink/?linkid=2299694&clcid=0x40a)

## Itanium not supported for JDBC Driver applications

Microsoft JDBC Driver for SQL Server isn't supported on Itanium computers.

## Related content

- [Overview of the JDBC driver](overview-of-the-jdbc-driver.md)
