---
title: "Step 1: Configure Development Environment for Ruby"
description: "Step 1 of this getting started guide involves installing Ruby and the TinyTDS gem into your development environment."
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel
ms.date: 12/05/2026
ms.service: sql
ms.subservice: connectivity
ms.custom: linux-related-content
ms.topic: how-to
ai-usage: ai-assisted
---
# Step 1: Configure development environment for Ruby development

Configure your development environment with the prerequisites to develop an application by using TinyTDS, the Ruby driver for SQL Server.

TinyTDS uses the Tabular Data Stream (TDS) protocol, which is enabled by default in SQL Server and Azure SQL Database. No additional configuration is required.

## Install Ruby and TinyTDS

### [Windows](#tab/windows)

The TinyTDS gem for Windows x64 includes FreeTDS and OpenSSL.

1. **Download Ruby Installer**
   If your machine doesn't have Ruby, install it. Go to the [Ruby download page](https://rubyinstaller.org/downloads/) and download the latest **Ruby+Devkit (x64)** installer. On Windows on Arm, use the x64 installer too.

1. **Install Ruby**
   Run the installer:
   1. Select your language, and agree to the terms.
   1. On the install settings screen, select the check boxes next to both **Add Ruby executables to your PATH** and **Associate `.rb` and `.rbw` files with this Ruby installation**.
   1. After installation, the MSYS2 setup dialog appears. Select option **3** (MSYS2 and MINGW development toolchain) and press **Enter** to install the build tools.

1. **Open a new command prompt**

1. **Install TinyTDS gem**
   ```console
   gem install tiny_tds
   ```

### [Ubuntu](#tab/ubuntu)

The TinyTDS gem for Linux on x64 and ARM64 includes FreeTDS and OpenSSL. That gem requires Ruby 3.0 or later. Use Ubuntu 24.04 or later.

1. **Open terminal**

1. **Install Ruby and prerequisites**
   ```bash
   sudo apt-get update
   sudo apt-get install -y ruby-full build-essential
   ```

1. **Verify Ruby installation**
   ```bash
   ruby -v
   ```

1. **Install TinyTDS**

   Install the gem in your home directory:

   ```bash
   gem install --user-install tiny_tds
   ```

### [macOS](#tab/macos)

TinyTDS requires Ruby 2.7 or later. Install Ruby and FreeTDS by using Homebrew. The gem compiles against FreeTDS when you install it.

1. **Open terminal**

1. **Install Homebrew package manager**
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

1. **Install Ruby**
   ```bash
   brew install ruby
   ```

1. **Put Homebrew Ruby on your PATH**

   Add the Homebrew Ruby directory ahead of `/usr/bin`, so `ruby` and `gem` run the Homebrew version. Add the same line to `~/.zshrc` to keep the setting for new terminals.

   ```bash
   export PATH="$(brew --prefix ruby)/bin:$PATH"
   ruby -v
   ```

1. **Install FreeTDS**
   ```bash
   brew install freetds
   ```

1. **Install TinyTDS gem**
   ```bash
   gem install tiny_tds
   ```

---

## Related content

- [Step 2: Create a SQL database for Ruby development](step-2-create-a-sql-database-for-ruby-development.md)
- [Step 3: Proof of concept connecting to SQL using Ruby](step-3-proof-of-concept-connecting-to-sql-using-ruby.md)
