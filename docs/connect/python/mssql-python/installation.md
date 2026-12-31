---
title: Install mssql-python
description: Learn how to install the mssql-python driver on Windows, Linux, and macOS. No external ODBC driver is required.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: sumitsar, spaitandi
ms.date: 12/18/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: how-to
ai-usage: ai-assisted
---

# Install mssql-python

The `mssql-python` driver is Microsoft's official Python driver for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Install the driver on Windows, Linux, or macOS by using pip or conda.

## Prerequisites

- The driver requires **Python 3.11 or later** and doesn't support earlier Python versions.
- To install with pip, you need the **pip** package manager, which is included with Python.
- To install with conda, you need the **conda** package manager.

> [!IMPORTANT]
> The mssql-python driver uses **DDBC** (Direct Database Connectivity), which bundles and manages the ODBC layer internally. You don't need to install the Microsoft ODBC Driver for SQL Server separately.

## Install from PyPI

Install the driver using pip:

```bash
pip install mssql-python
```

To upgrade an existing installation:

```bash
pip install --upgrade mssql-python
```

To install a specific version:

```bash
pip install mssql-python==1.20.0
```

The `pip install mssql-python` command also installs two companion packages that the driver requires at runtime:

- `mssql-python-odbc==18.7.2.1` ships the Microsoft ODBC Driver 18 binaries.
- `mssql-python-rs==0.6.0` ships the Rust runtime that powers bulk copy and the opt-in `mssql-odbc` provider.

The driver pins exact versions of both packages. Install or upgrade `mssql-python` rather than selecting companion versions independently. For the pins by version, see [Dependency requirements](support-lifecycle.md#dependency-requirements).

The driver also requires `azure-identity>=1.12.0`, which pip installs automatically.

Check that the installed packages satisfy their dependency requirements:

```bash
python -m pip check
```

pip installs the driver from prebuilt wheels on these platforms:

| Platform | Python versions | Requirement |
| --- | --- | --- |
| Windows x64 | 3.11 through 3.15 | None. |
| Windows Arm64 | 3.11 through 3.15 | None. |
| Linux x64, Linux Arm64 (glibc) | 3.11 through 3.15 | glibc 2.28 and later versions (`manylinux_2_28`). Also install the system libraries listed in [Linux](#linux). |
| Linux x64, Linux Arm64 (musl) | 3.11 through 3.15 | musl 1.2 and later versions (`musllinux_1_2`), such as Alpine Linux. Also install the system libraries listed in [Linux](#linux). |
| macOS Intel, macOS Apple silicon | 3.11 through 3.15 | macOS 15 and later versions (`universal2`). Encrypted connections require OpenSSL installed on the system, as described in [macOS](#macos). |

## Install from conda

The driver is also available on the `microsoft` channel on [Anaconda.org](https://anaconda.org/microsoft/mssql-python):

```bash
conda install -c microsoft mssql-python
```

The conda package is a self-contained package. It includes the Python bindings, the ODBC driver binaries, and the Rust runtime, so conda installs one package instead of three. Running `pip list` in the environment still shows `mssql-python-odbc` and `mssql-python-rs`, because the conda package includes their package metadata. Conda selects the build that matches your platform and Python version, and manages upgrades:

```bash
conda update -c microsoft mssql-python
```

Install the driver with either conda or pip in a given environment, not both.

The conda package has these platform requirements:

| Platform | Python versions | Requirement |
| --- | --- | --- |
| Windows x64 | 3.11 through 3.15 | None. |
| Windows Arm64 | 3.12 through 3.15 | None. |
| Linux x64, Linux Arm64 | 3.11 through 3.15 | glibc 2.34 and later versions. Use pip on Red Hat Enterprise Linux (RHEL) 8, Alpine Linux, and other distributions with an older glibc or with musl. |
| macOS Intel, macOS Apple silicon | 3.11 through 3.15 | macOS 15 and later versions. Encrypted connections require OpenSSL installed on the system, as described in [macOS](#macos). The driver doesn't load OpenSSL from the conda environment. |

## Verify the installation

After installation, verify the driver is working:

```python
import mssql_python

print(f"mssql-python version: {mssql_python.__version__}")
print(f"DB-API level: {mssql_python.apilevel}")
print(f"Thread safety: {mssql_python.threadsafety}")
print(f"Parameter style: {mssql_python.paramstyle}")
```

The output shows the installed version and the DB-API constants:

```output
mssql-python version: 1.20.0
DB-API level: 2.0
Thread safety: 1
Parameter style: pyformat
```

## Platform-specific notes

The following sections describe what each operating system needs to run the driver.

### Windows

The driver ships as a prebuilt wheel that includes all necessary components.

### Linux

The driver requires certain system libraries for Kerberos authentication and dynamic loading. Install them using your distribution's package manager:

On Ubuntu or Debian, run these commands:

```bash
sudo apt-get update
sudo apt-get install libltdl7 libkrb5-3 libgssapi-krb5-2
```

On Red Hat Enterprise Linux, CentOS, or Fedora, run this command:

```bash
sudo dnf install libtool-ltdl krb5-libs
```

> [!NOTE]
> On RHEL 8 and other glibc 2.28 compatible distributions (AlmaLinux 8, Rocky Linux 8), the driver installs from the standard `manylinux_2_28` wheel published to PyPI.

On Alpine Linux, run this command:

```bash
apk add libltdl krb5-libs libstdc++
```

### macOS

The driver ships as a `universal2` fat binary that runs natively on both Apple silicon (arm64) and Intel (x86_64) Macs. You don't need a separate unixODBC install.

The driver requires OpenSSL. Install it by using Homebrew:

```bash
brew install openssl
```

The driver loads OpenSSL at run time from fixed system locations that Homebrew and MacPorts use. It doesn't load OpenSSL from a conda or virtual environment, and build variables such as `LDFLAGS` and `CPPFLAGS` don't change where the driver looks. If an encrypted connection fails with an SSL error, install OpenSSL with Homebrew or MacPorts.

## Virtual environments

To avoid conflicts, install Python packages in a virtual environment:

```bash
# Create a virtual environment
python -m venv .venv

# Activate it (Windows)
.venv\Scripts\activate

# Activate it (Linux/macOS)
source .venv/bin/activate

# Install the driver
pip install mssql-python
```

## Development installation

To contribute to the driver, clone the repository and install the development requirements:

```bash
git clone https://github.com/microsoft/mssql-python.git
cd mssql-python
pip install -r requirements.txt
```

The driver includes a native extension that you build from source. For build steps, see the [build instructions for developers](https://github.com/microsoft/mssql-python/blob/main/mssql_python/pybind/README.md) in the repository.

## Troubleshoot installation issues

The following sections describe common installation errors and how to fix them.

### pip install fails with "no matching distribution"

Make sure you're using a 64-bit Python 3.11 or later. The [wheel table](#install-from-pypi) lists the supported combinations. Check your version:

```bash
python --version
```

If you're using an older Python version, upgrade Python or use pyenv to manage multiple versions.

### Import error after installation

If you see `ModuleNotFoundError: No module named 'mssql_python'`, verify you're using the same Python environment where you installed the package.

```bash
pip show mssql-python
```

### Permission errors on Linux/macOS

If you encounter permission errors, avoid using `sudo pip`. Instead, use a virtual environment or the `--user` flag.

```bash
pip install --user mssql-python
```

## Related content

- [Quickstart: Connect with the mssql-python driver for Python](python-sql-driver-mssql-python-quickstart.md)
- [Connection strings for mssql-python](connection-strings.md)
- [mssql-python GitHub repository](https://github.com/microsoft/mssql-python)
