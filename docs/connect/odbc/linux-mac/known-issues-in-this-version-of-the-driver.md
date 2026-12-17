---
title: Known Issues for the ODBC Driver on Linux and macOS
description: "Learn about known issues with the Microsoft ODBC Driver for SQL Server on Linux and macOS and steps for troubleshooting connectivity issues."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, mcimfl, tkotian
ms.date: 12/17/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: troubleshooting-general
ms.custom:
  - linux-related-content
ai-usage: ai-assisted
helpviewer_keywords:
  - "known issues"
---

# Known issues for the ODBC driver on Linux and macOS

[!INCLUDE [Driver_ODBC_Download](../../../includes/driver_odbc_download.md)]

This article contains a list of known issues with the Microsoft ODBC Driver 13, 13.1, 17, and 18 for SQL Server on Linux and macOS. It also contains steps for troubleshooting connectivity issues.

## Known issues

For additional issues, see the [SQL Server Drivers blog](https://techcommunity.microsoft.com/category/sql-server/blog/sqlserver).

- Due to system library limitations, Alpine Linux supports fewer character encodings and locales. For example, `en_US.UTF-8` isn't available. For more information, see [`musl libc` - functional differences from `glibc`](https://wiki.musl-libc.org/functional-differences-from-glibc.html).

- Windows, Linux, and macOS convert characters from the Private Use Area (PUA) or End User-Defined Characters (EUDC) differently. Conversions performed on the server within [!INCLUDE [tsql](../../../includes/tsql-md.md)] use the Windows conversion library. Conversions in the driver use the Windows, Linux, or macOS conversion libraries. Each library can produce different results when performing these conversions. For more information, see [End-User-Defined and Private Use Area Characters](/windows/desktop/Intl/end-user-defined-characters).

- If the client encoding is UTF-8, the driver manager doesn't always correctly convert from UTF-8 to UTF-16. Currently, data corruption occurs when one or more characters in the string aren't valid UTF-8 characters. ASCII characters are mapped correctly. The driver manager attempts this conversion when calling the SQLCHAR versions of the ODBC API (for example, SQLDriverConnectA). The driver manager doesn't attempt this conversion when calling the SQLWCHAR versions of the ODBC API (for example, SQLDriverConnectW).

- The *ColumnSize* parameter of `SQLBindParameter` refers to the number of characters in the SQL type, while *BufferLength* is the number of bytes in the application's buffer. However, if the SQL data type is **varchar(*n*)** or **char(*n*)**, the application binds the parameter as `SQL_C_CHAR` for the C type, and `SQL_CHAR` or `SQL_VARCHAR` for the SQL type, and the character encoding of the client is UTF-8, you might get a `String data, right truncation` error from the driver even if the value of *ColumnSize* is aligned with the size of the data type on the server. This error occurs since conversions between character encodings can change the length of the data. For example, a right apostrophe character (`U+2019`) is encoded in CP-1252 as the single-byte `0x92`, but in UTF-8 as the 3-byte sequence `0xE2 0x80 0x99`.

For example, if your encoding is UTF-8 and you specify 1 for both *BufferLength* and *ColumnSize* in `SQLBindParameter` for an out-parameter, and then attempt to retrieve the preceding character stored in a `char(1)` column on the server (using CP-1252), the driver attempts to convert it to the 3-byte UTF-8 encoding, but can't fit the result into a 1-byte buffer. In the other direction, it compares *ColumnSize* with the *BufferLength* in `SQLBindParameter` before doing the conversion between the different code pages on the client and server. Because a *ColumnSize* of 1 is less than a *BufferLength* of (for example) 3, the driver generates an error. To avoid this error, ensure that the length of the data after conversion fits into the specified buffer or column. *ColumnSize* can't be greater than 8000 for the `varchar(n)` type.

<a id="connectivity"></a>

## Troubleshoot connection problems

If you're unable to make a connection to [!INCLUDE [ssNoVersion](../../../includes/ssnoversion-md.md)] using the ODBC driver, use the following information to identify the problem.

The most common connection problem is to have two copies of the UnixODBC driver manager installed. Search /usr for libodbc\*.so\*. If you see more than one version of the file, you (possibly) have more than one driver manager installed. Your application might use the wrong version.

Enable the connection log by editing your `/etc/odbcinst.ini` file, to contain the following section with these items:

```ini
[ODBC]
Trace = Yes
TraceFile = (path to log file, or /dev/stdout to output directly to the terminal)
```

If you get another connection failure and don't see a log file, there (possibly) are two copies of the driver manager on your computer. Otherwise, the log output should be similar to:

```output
[ODBC][28783][1321576347.077780][SQLDriverConnectW.c][290]
        Entry:
            Connection = 0x17c858e0
            Window Hdl = (nil)
            Str In = [DRIVER={ODBC Driver 18 for SQL Server};SERVER={contoso.com};Trusted_Connection={YES};WSID={mydb.contoso.com};AP...][length = 139 (SQL_NTS)]
            Str Out = (nil)
            Str Out Max = 0
            Str Out Ptr = (nil)
            Completion = 0
        UNICODE Using encoding ASCII 'UTF8' and UNICODE 'UTF16LE'
```

If the ASCII character encoding isn't UTF-8, for example:

```output
UNICODE Using encoding ASCII 'ISO8859-1' and UNICODE 'UCS-2LE'
```

There's more than one driver manager installed, and your application is using the wrong one, or the driver manager wasn't built correctly.

If you get an OpenSSL load error after you install OpenSSL 4, upgrade to Driver 18.7.2 and later versions or Driver 17.12 and later versions. These versions support OpenSSL 4. For more information, see [OpenSSL](programming-guidelines.md#bkmk-openssl).

Driver 18.0 through 18.7.1 and Driver 17.9 through 17.11 don't support OpenSSL 4. With these versions, you might see the following error on Linux when OpenSSL 4 is the only OpenSSL version installed, for example on Fedora 45. On macOS, you might see the same error when the Homebrew `openssl` link points to `openssl@4`, even if you also installed `openssl@3`.

```output
SSL Provider: [OpenSSL library could not be loaded, make sure OpenSSL 1.0, 1.1, or 3.0 is installed]
```

Driver 17.8 and earlier versions support only OpenSSL 1.0 and 1.1. If Driver 17.8 can't load either version, you might see the following error:

```output
SSL Provider: [OpenSSL library could not be loaded, make sure OpenSSL 1.0 or 1.1 is installed]
```

## Related tasks

For more information about resolving connection failures, see:

- [Steps to troubleshoot SQL connectivity issues](/archive/blogs/sql_protocols/steps-to-troubleshoot-sql-connectivity-issues)
- [SQL Server 2005 Connectivity Issue Troubleshoot - Part I](https://techcommunity.microsoft.com/blog/sqlserver/sql-server-2005-connectivity-issue-troubleshoot---part-i/383034)
- [Connectivity troubleshooting in SQL Server 2008 with the Connectivity Ring Buffer](https://techcommunity.microsoft.com/blog/sqlserver/connectivity-troubleshooting-in-sql-server-2008-with-the-connectivity-ring-buffe/383393)
- [SQL Server Authentication Troubleshooter](/archive/blogs/sqlsecurity/sql-server-authentication-troubleshooter)

## Related content

- [Install the Microsoft ODBC driver for SQL Server (Linux)](installing-the-microsoft-odbc-driver-for-sql-server.md)
- [Install the Microsoft ODBC driver for SQL Server (macOS)](install-microsoft-odbc-driver-sql-server-macos.md)
- [Programming Guidelines](programming-guidelines.md)
- [Release notes for the Microsoft ODBC Driver for SQL Server on Linux and macOS](release-notes-odbc-sql-server-linux-mac.md)
