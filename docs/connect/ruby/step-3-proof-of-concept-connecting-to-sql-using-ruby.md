---
title: "Step 3: Proof of Concept Connecting to SQL Using Ruby"
description: "Step 3 is a proof of concept that shows how to connect to SQL Server and Azure SQL Database by using Ruby and TinyTDS. The examples select and insert data."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel
ms.date: 12/06/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---
# Step 3: Proof of concept connecting to SQL using Ruby

This example is a proof of concept. The sample code is simplified for clarity, and doesn't necessarily represent best practices recommended by Microsoft.

The samples use the [!INCLUDE [sssampledbobject-md](../../includes/sssampledbobject-md.md)] sample database. On SQL Server 2017, 2019, or 2022, use the full AdventureWorks backup for your version. To create it, see [Step 2: Create a SQL database for Ruby development](step-2-create-a-sql-database-for-ruby-development.md).

## Encrypt the connection

TinyTDS uses FreeTDS for the network connection, and FreeTDS reads its encryption settings from a `freetds.conf` file. To require encryption and validate the server certificate for every connection, create a file named `freetds.conf` with the following content:

```ini
[global]
    encryption = require
    ca file = /path/to/ca.pem
```

Set `ca file` to a PEM file that contains the certificate authority that issued your server's certificate. FreeTDS validates the server certificate and checks that the host name you connect to matches it only when `ca file` is set. If the server's certificate comes from a certificate authority that your operating system trusts, use the system bundle, for example `/etc/ssl/certs/ca-certificates.crt` on Ubuntu. If the server uses a self-signed certificate, get that certificate in PEM format from your database administrator and use its path.

For SQL Server 2022 and later versions, and Azure SQL Database, you can set `encryption = strict` instead. Strict encryption uses TDS 8.0 and always validates the server certificate, using the system certificates when `ca file` isn't set.

Set the `FREETDSCONF` environment variable to the path of the file before you run the samples. For example, on Linux or macOS:

```bash
export FREETDSCONF=/path/to/freetds.conf
```

On Windows, in PowerShell:

```powershell
$env:FREETDSCONF = 'C:\path\to\freetds.conf'
```

Azure SQL Database always encrypts connections. Set `ca file` or use `encryption = strict` to validate its certificate.

<a id="step-1--connect"></a>

## Connect

Use [TinyTds::Client](https://github.com/rails-sqlserver/tiny_tds#tinytdsclient-usage) to connect to SQL Server. Replace `<server>`, `<database>`, and `<user_id>` with your values. The sample reads the password from the `SQL_PASSWORD` environment variable.

```ruby
require 'tiny_tds'

client = TinyTds::Client.new(
  host: '<server>',
  port: 1433,
  database: '<database>',
  username: '<user_id>',
  password: ENV['SQL_PASSWORD']
)

puts "Connected: #{client.active?}"
client.close
```

To connect to Azure SQL Database, set `host` to `<server>.database.windows.net` and add `azure: true`. The `azure` option sends the database name in the login request, which Azure SQL Database requires.

```ruby
client = TinyTds::Client.new(
  host: '<server>.database.windows.net',
  port: 1433,
  database: '<database>',
  username: '<user_id>',
  password: ENV['SQL_PASSWORD'],
  azure: true
)
```

TinyTDS signs in with SQL authentication. To connect to Azure SQL Database, the logical server must allow SQL authentication.

<a id="step-2--execute-a-query"></a>

## Run a query

`client.execute` sends a Transact-SQL (T-SQL) batch and returns a `TinyTds::Result`. Call `each` on the result to iterate over the rows. Each row is a hash keyed by column name. Save the following code in a file named `query.rb`.

```ruby
require 'tiny_tds'

client = TinyTds::Client.new(
  host: '<server>',
  port: 1433,
  database: '<database>',
  username: '<user_id>',
  password: ENV['SQL_PASSWORD']
)

sql = <<~SQL
  SELECT TOP (5) c.CustomerID, s.Name AS StoreName, COUNT(*) AS OrderCount
  FROM Sales.Customer AS c
  INNER JOIN Sales.Store AS s ON c.StoreID = s.BusinessEntityID
  INNER JOIN Sales.SalesOrderHeader AS soh ON c.CustomerID = soh.CustomerID
  GROUP BY c.CustomerID, s.Name
  ORDER BY OrderCount DESC, s.Name;
SQL

client.execute(sql).each do |row|
  puts "#{row['CustomerID']}  #{row['StoreName']}  #{row['OrderCount']}"
end

client.close
```

Run the sample:

```bash
ruby query.rb
```

The output looks like the following example:

```output
29637  Advanced Bike Components  12
29489  Area Bike Accessories  12
29757  Basic Sports Equipment  12
29825  Better Bike Shop  12
29992  Bike Dealers Association  12
```

<a id="step-3--insert-a-row"></a>

## Insert a row

TinyTDS sends each batch as text. To keep user input out of the T-SQL text, pass values as parameters to [sp_executesql](../../relational-databases/system-stored-procedures/sp-executesql-transact-sql.md), and escape each string value with `client.escape`. `client.escape` doubles single quotation marks, so a value can't end its string literal. This approach protects your application from [SQL injection](../../relational-databases/security/sql-injection.md).

The sample formats the current time as an ISO 8601 string, which SQL Server converts to **datetime** regardless of the session's language and date format settings.

```ruby
require 'tiny_tds'

client = TinyTds::Client.new(
  host: '<server>',
  port: 1433,
  database: '<database>',
  username: '<user_id>',
  password: ENV['SQL_PASSWORD']
)

name = 'SQL Server Express New'
product_number = 'SQLEXPRESS New'
sell_start_date = Time.now.strftime('%Y-%m-%dT%H:%M:%S.%L')

sql = <<~SQL
  EXECUTE sp_executesql
    N'INSERT INTO Production.Product
        (Name, ProductNumber, SafetyStockLevel, ReorderPoint, StandardCost, ListPrice, DaysToManufacture, SellStartDate)
      OUTPUT INSERTED.ProductID
      VALUES (@Name, @ProductNumber, @SafetyStockLevel, @ReorderPoint, @StandardCost, @ListPrice, @DaysToManufacture, @SellStartDate);',
    N'@Name nvarchar(50), @ProductNumber nvarchar(25), @SafetyStockLevel smallint, @ReorderPoint smallint,
      @StandardCost money, @ListPrice money, @DaysToManufacture int, @SellStartDate datetime',
    @Name = N'#{client.escape(name)}',
    @ProductNumber = N'#{client.escape(product_number)}',
    @SafetyStockLevel = 1,
    @ReorderPoint = 1,
    @DaysToManufacture = 0,
    @StandardCost = 0,
    @ListPrice = 0,
    @SellStartDate = '#{sell_start_date}';
SQL

client.execute(sql).each do |row|
  puts "Inserted ProductID #{row['ProductID']}"
end

client.close
```

`Name` and `ProductNumber` are unique in `Production.Product`. To run the sample again, delete the row first or change both values.

## Read large values

TinyTDS sessions start with a `TEXTSIZE` of 4,096 bytes, so SQL Server truncates **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **text**, **ntext**, and **image** values longer than that. To read the full value, run [SET TEXTSIZE](../../t-sql/statements/set-textsize-transact-sql.md) after you connect:

```ruby
client.execute('SET TEXTSIZE 2147483647').do
```

## Related content

- [Ruby driver for SQL Server](ruby-driver-for-sql-server.md)
- [TinyTDS on GitHub](https://github.com/rails-sqlserver/tiny_tds)
