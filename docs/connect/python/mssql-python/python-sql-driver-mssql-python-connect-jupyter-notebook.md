---
title: "Quickstart: Python SQL Driver - mssql-python Connect to a SQL Database from a Jupyter Notebook in Visual Studio Code"
description: Connect to a SQL database from a Jupyter Notebook in Visual Studio Code by using the mssql-python driver.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: sumitsar, spaitandi
ms.date: 12/22/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: quickstart-sdk
ms.custom:
  - sfi-ropc-nochange
  - ignite-2025
ai-usage: ai-assisted
---

# Quickstart: Connect to a SQL database from a Jupyter Notebook

In this quickstart, use Jupyter Notebook in Visual Studio Code to quickly derive business insights. Use the `mssql-python` driver for Python to connect to your **SQL database**, read the data, and then format it for use in emails, reports, and presentations.

The `mssql-python` driver doesn't require any external dependencies on Windows machines. The driver installs everything that it needs with a single `pip` install, allowing you to use the latest version of the driver for new scripts without breaking other scripts that you don't have time to upgrade and test.

[mssql-python documentation](python-sql-driver-mssql-python.md) | [mssql-python source code](https://github.com/microsoft/mssql-python) | [Package (PyPI)](https://pypi.org/project/mssql-python/) | [Visual Studio Code](https://code.visualstudio.com/download)

## Prerequisites

- Python 3.11 or later.

- If you don't already have Python, install the **Python runtime** and **pip package manager** from [python.org](https://www.python.org/downloads/).

- Don't want to use your own environment? Follow [Container and local development](container-local-development.md) to create a reproducible devcontainer or GitHub Codespaces environment.

- [Visual Studio Code](https://code.visualstudio.com/download) with the following extensions:

  - [Python extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

  - [Jupyter Extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

- [Azure Command-Line Interface (CLI)](/cli/azure/install-azure-cli) for passwordless authentication on macOS and Linux.

- If you don't already have `uv`, follow the [installation instructions](https://docs.astral.sh/uv/getting-started/installation/).

- A database on SQL Server, Azure SQL Database, or SQL database in Fabric with the [!INCLUDE [sssampledbobject-md](../../../includes/sssampledbobject-md.md)] sample schema and a valid connection string.

### Install operating system prerequisites

[!INCLUDE [prereq-linux-macos](includes/prereq-linux-macos.md)]

[!INCLUDE [prereq-create-sql-database](../../../includes/paragraph-content/prereq-create-sql-database.md)]

## Create the project and run the code

- [Create a new project](#create-a-new-project)
- [Add dependencies](#add-dependencies)
- [Launch Visual Studio Code](#launch-visual-studio-code)
- [Update pyproject.toml](#update-pyprojecttoml)
- [Save the connection string](#save-the-connection-string)
- [Create a Jupyter Notebook](#create-a-jupyter-notebook)
- [Display results in a table](#display-results-in-a-table)
- [Display results in a chart](#display-results-in-a-chart)

### Create a new project

1. Open a command prompt in your development directory. If you don't have one, create a new directory, such as `python` or `scripts`. Avoid folders on your OneDrive, as synchronization can interfere with managing your virtual environment.

1. Create a new [project](https://docs.astral.sh/uv/guides/projects/#project-structure) with `uv`.

   ```console
   uv init jupyter-notebook-qs
   cd jupyter-notebook-qs
   ```

### Add dependencies

In the same directory, install the `mssql-python` package with its `pyarrow` extra, along with the `python-dotenv`, `rich`, `pandas`, and `matplotlib` packages. Then add `ipykernel` and `uv` as dev dependencies. VS Code requires `ipykernel` to run notebook cells and `uv` to manage packages from within your notebook cells.

```console
uv add "mssql-python[pyarrow]" python-dotenv rich pandas matplotlib
uv add --dev ipykernel
uv add --dev uv
```

### Launch Visual Studio Code

In the same directory, run the following command.

```console
code .
```

### Update pyproject.toml

1. Open the [`pyproject.toml`](https://docs.astral.sh/uv/concepts/projects/layout/#the-pyprojecttoml) file in your editor. This file contains the metadata for your project.

1. Update the `description` value.

   ```toml
   description = "A quick example using the mssql-python driver and Jupyter Notebooks."
   ```

1. Save and close the file.

### Save the connection string

1. Open the `.gitignore` file and add an exclusion for `.env` files. Your file should be similar to the following example.

   ```text
   # Python-generated files
   __pycache__/
   *.py[oc]
   build/
   dist/
   wheels/
   *.egg-info

   # Virtual environments
   .venv

   # Connection strings and secrets
   .env
   ```

1. Save and close `.gitignore`.

1. In the current directory, create a new file named `.env`.

1. Within the `.env` file, add an entry for your connection string named `SQL_CONNECTION_STRING`. Replace the placeholders with your actual values.

   ```text
   SQL_CONNECTION_STRING="Server=<server>;Database=<database>;Encrypt=yes;TrustServerCertificate=no;Authentication=ActiveDirectoryInteractive"
   ```

   The connection string depends on the type of SQL database you're connecting to. For Azure SQL Database or SQL database in Fabric, use the server and database values from the connection strings tab to build a mssql-python connection string with a supported authentication mode. If you start with an ODBC string, remove its `Driver` keyword because mssql-python doesn't accept it. For more information about connection string syntax, see [Connection strings for mssql-python](connection-strings.md).

   > [!TIP]  
   > On macOS, both `ActiveDirectoryInteractive` and `ActiveDirectoryDefault` work for Microsoft Entra authentication. `ActiveDirectoryInteractive` prompts you to sign in every time you run the script. To avoid repeated sign-in prompts, sign in once with the [Azure CLI](/cli/azure/install-azure-cli) `az login` command, and use `ActiveDirectoryDefault`. `ActiveDirectoryDefault` reuses the cached credential.

### Create a Jupyter Notebook

1. Select **File**, then **New File** and **Jupyter Notebook** from the list. A new notebook opens.

1. Select **File**, then **Save As...** and give your new notebook a name.

1. Add the following imports in the first cell.

   ```python
   from os import getenv
   from mssql_python import connect
   from dotenv import load_dotenv
   from rich.console import Console
   from rich.table import Table
   import matplotlib.pyplot as plt
   ```

1. Use the **+ Markdown** button at the top of the notebook to add a new markdown cell.

1. Add the following text to the new markdown cell.

   ```text
   ## Define queries for use later
   ```

1. Select the **check mark** in the cell toolbar or use the keyboard shortcuts `Ctrl+Enter` or `Shift+Enter` to render the markdown cell.

1. Use the **+ Code** button at the top of the notebook to add a new code cell.

1. Add the following code to the new code cell.

   ```python
   SQL_QUERY_ORDERS_BY_CUSTOMER = """
   SELECT TOP 5
       c.CustomerID,
       c.CompanyName,
       COUNT(soh.SalesOrderID) AS OrderCount
   FROM SalesLT.Customer AS c
   LEFT OUTER JOIN SalesLT.SalesOrderHeader AS soh
       ON c.CustomerID = soh.CustomerID
   GROUP BY
       c.CustomerID,
       c.CompanyName
   ORDER BY OrderCount DESC, c.CustomerID;
   """

   SQL_QUERY_SPEND_BY_CATEGORY = """
   SELECT TOP 10
       pc.Name AS ProductCategory,
       SUM(sod.OrderQty * sod.UnitPrice) AS Spend
   FROM SalesLT.SalesOrderDetail AS sod
   INNER JOIN SalesLT.SalesOrderHeader AS soh
       ON sod.SalesOrderID = soh.SalesOrderID
   INNER JOIN SalesLT.Product AS p
       ON sod.ProductID = p.ProductID
   INNER JOIN SalesLT.ProductCategory AS pc
       ON p.ProductCategoryID = pc.ProductCategoryID
   GROUP BY pc.Name
   ORDER BY Spend DESC, pc.Name;
   """
   ```

### Display results in a table

1. Use the **+ Markdown** button at the top of the notebook to add a new markdown cell.

1. Add the following text to the new markdown cell.

   ```text
   ## Print orders by customer and display in a table
   ```

1. Select the **check mark** in the cell toolbar or use the keyboard shortcuts `Ctrl+Enter` or `Shift+Enter` to render the markdown cell.

1. Use the **+ Code** button at the top of the notebook to add a new code cell.

1. Add the following code to the new code cell.

   ```python
   load_dotenv()
   with connect(getenv("SQL_CONNECTION_STRING")) as conn: # type: ignore
       with conn.cursor() as cursor:
           cursor.execute(SQL_QUERY_ORDERS_BY_CUSTOMER)
           table = Table(title="Orders by Customer")
           # https://rich.readthedocs.io/en/stable/appendix/colors.html
           table.add_column("Customer ID", style="bright_blue", justify="center")
           table.add_column("Company Name", style="bright_white", justify="left")
           table.add_column("Order Count", style="bold green", justify="right")

           records = cursor.fetchall()

           for r in records:
               table.add_row(f"{r.CustomerID}", f"{r.CompanyName}", f"{r.OrderCount}")

           Console().print(table)
   ```

1. Use the **Run All** button at the top of the notebook to run the notebook.

1. Select the **jupyter-notebook-qs** kernel when prompted.

### Display results in a chart

1. Review the output of the previous cell. Here's the expected output against the `AdventureWorksLT` sample database.

   ```output
                         Orders by Customer
   ┏━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━┓
   ┃ Customer ID ┃ Company Name                   ┃ Order Count ┃
   ┡━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━┩
   │    29485    │ Professional Sales and Service │           1 │
   │    29531    │ Remarkable Bike Store          │           1 │
   │    29546    │ Bulk Discount Store            │           1 │
   │    29568    │ Coalition Bike Company         │           1 │
   │    29584    │ Futuristic Bikes               │           1 │
   └─────────────┴────────────────────────────────┴─────────────┘
   ```

1. Use the **+ Markdown** button at the top of the notebook to add a new markdown cell.

1. Add the following text to the new markdown cell.

   ```text
   ## Display spend by category in a horizontal bar chart
   ```

1. Select the **check mark** in the cell toolbar or use the keyboard shortcuts `Ctrl+Enter` or `Shift+Enter` to render the markdown cell.

1. Use the **+ Code** button at the top of the notebook to add a new code cell.

1. Add the following code to the new code cell.

   ```python
   with connect(getenv("SQL_CONNECTION_STRING")) as conn: # type: ignore
       with conn.cursor() as cursor:
           cursor.execute(SQL_QUERY_SPEND_BY_CATEGORY)
           data = cursor.arrow().to_pandas()
   # Set the style. Run print(plt.style.available) to see all options.
   plt.style.use('seaborn-v0_8-notebook')
   plt.barh(data['ProductCategory'], data['Spend'])
   ```

   `cursor.arrow()` returns the result set as a `pyarrow.Table`, and `to_pandas()` converts it to a DataFrame. Column names come from the result set. The `Spend` column holds `Decimal` values, which matplotlib plots directly. For more ways to move data between the driver and pandas, see [Use mssql-python with pandas](pandas-integration.md).

1. Use the **Run** icon to the left of the cell or `Ctrl+Enter` to run the cell.

1. Review the chart.

## Related content

- [Build connection strings programmatically](build-connection-strings.md)
- [Use mssql-python with pandas](pandas-integration.md)
- [Use mssql-python with Apache Arrow](arrow-integration.md)
