---
title: "Ruby Driver for SQL Server"
description: "Learn how to connect to SQL Server and Azure SQL Database from Ruby on Windows, Linux, or macOS by using TinyTDS."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.custom: linux-related-content
ms.topic: overview
ai-usage: ai-assisted
---
# Ruby driver for SQL Server

:::image type="icon" source="../../includes/media/download.svg" border="false"::: **[Download Ruby driver for SQL](../sql-connection-libraries.md#anchor-20-drivers-relational-access)**

Use [TinyTDS](https://github.com/rails-sqlserver/tiny_tds) to connect to SQL Server and Azure SQL Database from Ruby on Windows, Linux, or macOS. TinyTDS is a Ruby gem built on [FreeTDS](https://www.freetds.org/). For Ruby on Rails applications, use the [activerecord-sqlserver-adapter](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter), which uses TinyTDS for its connection.

TinyTDS connects to SQL Server 2017 and later versions, Azure SQL Database, and Azure SQL Managed Instance by using SQL authentication. For the versions of SQL Server that Microsoft supports, see [SQL Server end of support options](../../sql-server/end-of-support/sql-server-end-of-support-overview.md).

## Choose your starting point

- To install Ruby and TinyTDS on Windows, Ubuntu, or macOS, start with [Step 1: Configure development environment for Ruby development](step-1-configure-development-environment-for-ruby-development.md).
- To create the sample database that the code samples use, go to [Step 2: Create a SQL database for Ruby development](step-2-create-a-sql-database-for-ruby-development.md).
- To require encryption and validate the server certificate, go to [Encrypt the connection](step-3-proof-of-concept-connecting-to-sql-using-ruby.md#encrypt-the-connection).
- To connect to Azure SQL Database, go to [Connect](step-3-proof-of-concept-connecting-to-sql-using-ruby.md#connect).
- To pass values to a statement as parameters, go to [Insert a row](step-3-proof-of-concept-connecting-to-sql-using-ruby.md#insert-a-row).
- To build a Ruby on Rails application, start with the [activerecord-sqlserver-adapter README](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter#readme).
- To connect without installing native FreeTDS libraries or to authenticate with Microsoft Entra ID access tokens, see [Pure-Ruby alternative: PureTds](#pure-ruby-alternative-puretds).

## Production baseline

Use this sample as a starting point for a production-oriented connection. It reads its settings from environment variables, sets login and query timeouts, retries transient errors with jittered exponential backoff, reconnects when the connection drops, and closes the connection when it finishes.

```ruby
require 'tiny_tds'

# SQL Server and Azure SQL errors that a retry can fix, plus the FreeTDS errors for a
# query timeout (20003), a failed connection (20009), and a dropped connection (20047).
TRANSIENT_ERRORS = [
  1205, 1222, 4060, 4221, 10053, 10054, 10928, 10929,
  40143, 40197, 40501, 40540, 40613, 42108, 42109,
  49918, 49919, 49920, 20003, 20009, 20047
].freeze
MAX_ATTEMPTS = 4
BASE_DELAY = 0.2
MAX_DELAY = 3.0

def with_retry
  attempt = 0
  begin
    attempt += 1
    yield
  rescue TinyTds::Error => e
    raise unless TRANSIENT_ERRORS.include?(e.db_error_number) && attempt < MAX_ATTEMPTS

    delay = (BASE_DELAY * 2**(attempt - 1) * rand(0.8..1.2)).clamp(BASE_DELAY, MAX_DELAY)
    warn "Transient error #{e.db_error_number} on attempt #{attempt}. Retrying in #{delay.round(2)} seconds."
    sleep delay
    retry
  end
end

def connect
  TinyTds::Client.new(
    host: ENV.fetch('SQL_SERVER'),
    port: Integer(ENV.fetch('SQL_PORT', '1433')),
    database: ENV.fetch('SQL_DATABASE'),
    username: ENV.fetch('SQL_USER'),
    password: ENV.fetch('SQL_PASSWORD'),
    appname: ENV.fetch('SQL_APP_NAME', 'tiny-tds-example'),
    azure: ENV['SQL_AZURE'] == 'true',
    login_timeout: 30,
    timeout: 15
  )
end

client = with_retry { connect }
begin
  row = with_retry do
    if client.dead? || client.closed?
      client.close unless client.closed?
      client = connect
    end
    client.execute('SELECT DB_NAME() AS database_name, SYSDATETIMEOFFSET() AS server_time').each.first
  end
  puts "Connected to #{row['database_name']} at #{row['server_time']}"
ensure
  client.close
end
```

This sample expects the `SQL_SERVER`, `SQL_DATABASE`, `SQL_USER`, and `SQL_PASSWORD` environment variables.

Optional environment variables:

- `SQL_PORT` (default: `1433`)
- `SQL_APP_NAME` (default: `tiny-tds-example`)
- `SQL_AZURE` (set to `true` for Azure SQL Database)

The sample takes its encryption settings from `freetds.conf`. To require encryption and validate the server certificate, set `FREETDSCONF` as described in [Encrypt the connection](step-3-proof-of-concept-connecting-to-sql-using-ruby.md#encrypt-the-connection).

`TinyTds::Error#db_error_number` holds the SQL Server error number, or the FreeTDS error number for client-side failures. Error 20009 means FreeTDS couldn't reach the server, error 20003 means a query exceeded `timeout`, and error 20047 means the server closed the connection. After a 20003 timeout, TinyTDS cancels the query, and the connection usually stays open. A timeout caused by a network failure can leave the connection dead, so the sample checks `dead?` before it reuses the connection. After a 20047 error, `dead?` returns `true`, so the next attempt opens a new connection. The sample raises any other error, such as 18456 (login failed), on the first attempt.

The sample retries a read-only query. Retry a write only when running it twice is safe.

A 20003 timeout cancels the running query but doesn't end an open transaction, so the transaction keeps its locks. If a query inside an explicit transaction times out, run `IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION` before you retry.

Azure SQL Database returns errors 40613 and 40197 during a reconfiguration, and most reconfigurations finish in less than 60 seconds. For Azure SQL Database, set `BASE_DELAY` to `5.0` and `MAX_DELAY` to `60.0`, and raise `MAX_ATTEMPTS` to fit how long your application can wait. For more information, see [Troubleshoot transient connection errors](/azure/azure-sql/database/troubleshoot-common-connectivity-issues).

## Key features

- **Built on FreeTDS**: TinyTDS uses the FreeTDS DB-Library to speak the Tabular Data Stream (TDS) protocol.
- **Precompiled gems**: The gems for Windows x64, Linux x64, and Linux ARM64 include FreeTDS and OpenSSL. On macOS, the gem compiles against FreeTDS from Homebrew.
- **Encryption**: Require encryption and validate certificates through `freetds.conf`, including TDS 8.0 strict encryption.
- **SQL authentication**: Sign in with a SQL Server login and password.
- **Detailed errors**: `TinyTds::Error` exposes the error number, severity, and source of each failure.
- **Ruby on Rails**: The activerecord-sqlserver-adapter uses TinyTDS to connect Active Record to SQL Server.

## Get started

| Article | Description |
| --- | --- |
| [Step 1: Configure development environment for Ruby development](step-1-configure-development-environment-for-ruby-development.md) | Install Ruby and TinyTDS on Windows, Ubuntu, or macOS. |
| [Step 2: Create a SQL database for Ruby development](step-2-create-a-sql-database-for-ruby-development.md) | Create the sample database that the code samples use. |
| [Step 3: Proof of concept connecting to SQL using Ruby](step-3-proof-of-concept-connecting-to-sql-using-ruby.md) | Encrypt the connection, connect, run a query, and insert a row with parameters. |

## Pure-Ruby alternative: PureTds

[PureTds](https://github.com/seamusabshere/pure_tds) ([`pure_tds` on RubyGems](https://rubygems.org/gems/pure_tds)) is a community-supported, pure-Ruby implementation of the `[MS-TDS]` 7.3, 7.4, and 8.0 protocol for SQL Server and Azure SQL. Because it contains no native C extensions, it doesn't require installing FreeTDS or configuring a `freetds.conf` file.

Install the gem (Ruby 3.1 or later):

```bash
gem install pure_tds
```

Key capabilities include:

- **No native dependencies**: PureTds uses Ruby's standard socket and OpenSSL libraries on Windows, Linux, and macOS without FreeTDS.
- **Encryption and TDS 8.0 strict TLS**: PureTds enables TLS encryption by default (`encrypt: true`), validates server certificates (`verify_certificate: true`), and supports TDS 8.0 strict TLS (`tds_version: '8.0'`).
- **SQL authentication and Microsoft Entra ID**: Sign in with a SQL Server login or a Microsoft Entra ID (`FEDAUTH`) access token (`access_token:`), including Azure SQL routing (`azure: true`).
- **TinyTDS compatibility**: PureTds provides a `TinyTds::Client`-compatible query interface and an optional `require 'pure_tds/tiny_tds'` compatibility shim.

## Documentation

| Resource | Description |
| --- | --- |
| [TinyTDS README](https://github.com/rails-sqlserver/tiny_tds#readme) | Client options, query methods, result options, and error handling. |
| [activerecord-sqlserver-adapter README](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter#readme) | Configure Active Record and Ruby on Rails for SQL Server. |
| [FreeTDS user guide](https://www.freetds.org/userguide/) | `freetds.conf` settings, including encryption. |
| [Ruby documentation](https://www.ruby-lang.org/en/documentation/) | Ruby language and standard library reference. |

## Support

Ruby, TinyTDS, PureTds, and activerecord-sqlserver-adapter are community-supported software. This software doesn't come with Microsoft support. To get help, open an issue in the project's GitHub repository.

## Request a feature

To request a feature, open an issue in the [TinyTDS GitHub repository](https://github.com/rails-sqlserver/tiny_tds/issues) or the [activerecord-sqlserver-adapter GitHub repository](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter/issues).

## Related content

- [tiny_tds on RubyGems](https://rubygems.org/gems/tiny_tds)
- [activerecord-sqlserver-adapter on RubyGems](https://rubygems.org/gems/activerecord-sqlserver-adapter)
- [Microsoft SQL drivers and frameworks](../sql-connection-libraries.md)
- [SQL Server end of support options](../../sql-server/end-of-support/sql-server-end-of-support-overview.md)