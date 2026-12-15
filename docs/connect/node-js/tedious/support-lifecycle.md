---
title: "Support and Lifecycle for Tedious"
titleSuffix: Microsoft SQL
description: How Tedious is supported, which SQL services and Node.js versions current releases support, and how to plan upgrades of Tedious and Node.js.
author: dlevy-msft-sql
ms.author: dlevy
ms.reviewer: davidengel, cmalhotra, singhsaura
ms.date: 12/10/2026
ms.service: sql
ms.subservice: connectivity
ms.topic: concept-article
ai-usage: ai-assisted
---

# Support and lifecycle for Tedious

Tedious is community-supported software. Microsoft contributes to Tedious but doesn't own the project or provide Microsoft product support for it. This article describes where to get help, how to report a security problem, which SQL services current releases connect to, and how Tedious versions line up with Node.js versions.

## Get help

The `tediousjs` organization on GitHub maintains Tedious under the [MIT license](https://github.com/tediousjs/tedious/blob/master/LICENSE).

- To report a bug or request a feature, open an [issue in the Tedious repository](https://github.com/tediousjs/tedious/issues). Include the Tedious version, the Node.js version, and the server version. The facts query in [Troubleshoot connections and queries with Tedious](troubleshooting.md#collect-the-facts-first) collects them, and [Collect information for a bug report](logging-diagnostics.md#collect-information-for-a-bug-report) describes what else to attach.
- For API details, see the [Tedious API documentation](https://tediousjs.github.io/tedious/).
- For service problems with SQL Server, Azure SQL Database, Azure SQL Managed Instance, or Microsoft Fabric, use the support channel for that service.

## Report a security vulnerability

Report a suspected vulnerability privately through [GitHub private vulnerability reporting](https://github.com/tediousjs/tedious/security/advisories/new) for the Tedious repository. Don't describe a vulnerability in a public issue, discussion, or pull request. Leave credentials, secrets, and customer data out of the report. For more information, see the repository's [security policy](https://github.com/tediousjs/tedious/blob/master/SECURITY.md).

## Release and versioning

Tedious publishes releases to [npm](https://www.npmjs.com/package/tedious) and lists the changes in each one on the [releases page](https://github.com/tediousjs/tedious/releases). It follows semantic versioning:

- A major version can drop Node.js versions, change defaults, and remove options.
- A minor version adds features.
- A patch version fixes bugs.

The project doesn't publish a support window for earlier major versions. Fixes ship in the current major version. Tedious 19.2.2 shipped a few fixes on the same day as Tedious 20.0.0, but don't plan on further 19.x releases. Upgrade to the current major version to receive fixes.

Read the release notes before you upgrade, and pin the version range in `package.json` so that a new major version doesn't install without review. A caret range, such as `"tedious": "^20.4.3"`, accepts minor and patch releases and stops at the next major version. For the changes in each version and the upgrade actions they need, see [What's new in Tedious](whats-new.md).

## SQL version support

Current releases of Tedious connect to all supported versions of SQL Server, Azure SQL Database, Azure SQL Managed Instance, SQL database in Microsoft Fabric, Warehouse in Microsoft Fabric, and the SQL analytics endpoint in Microsoft Fabric.

Warehouse and the SQL analytics endpoint are analytics services, so Tedious features that rely on Transact-SQL those services don't implement aren't available. For more information, see [T-SQL surface area in Fabric Data Warehouse](/fabric/data-warehouse/tsql-surface-area).

For the authentication and connection settings that Warehouse and the SQL analytics endpoint need, see [Connect to Warehouse and the SQL analytics endpoint](connection-configuration.md#connect-to-warehouse-and-the-sql-analytics-endpoint).

## Node.js version requirements

Each Tedious major version sets a minimum Node.js version in the `engines` field of its package manifest. Tedious drops a Node.js version in a major release after that Node.js version reaches end of life. Tedious 20.x requires Node.js 22 and later versions. Every earlier Tedious major version requires a minimum Node.js version that's past end of life. For the release history of each major version, see [Breaking changes in major versions](whats-new.md#breaking-changes-in-major-versions).

To check the requirement for the exact version you install, read its `engines` field:

```bash
npm view tedious@20 engines
```

npm warns when the running Node.js version doesn't satisfy `engines`, and it still installs the package unless you set `engine-strict`.

## Plan Node.js upgrades

Run Tedious on a Node.js version that's in Active or Maintenance long-term support (LTS). Tedious 20.x runs on Node.js 22, 24, and 26. According to the [Node.js release schedule](https://github.com/nodejs/release#release-schedule), Node.js 22 reaches end of life on April 30, 2027, Node.js 24 on April 30, 2028, and Node.js 26 on April 30, 2029. Plan the move from Node.js 22 to Node.js 24 or 26 before April 30, 2027. When a later Tedious major version drops Node.js 22, you need Node.js 24 and later versions to install it.

Odd-numbered Node.js releases, such as Node.js 25, never become LTS releases and reach end of life after about eight months. Don't run production workloads on them.

## Related packages

These packages build on Tedious or replace part of it. Their maintainers support them, not the Tedious project.

| Package | Relationship to Tedious | Status |
| --- | --- | --- |
| [`mssql`](https://www.npmjs.com/package/mssql) (node-mssql) | A wrapper that adds a pool, promises, and a connection string parser. Version 12.8.3 depends on `tedious` `^19.2.2 \|\| ^20.0.0`. | Maintained in the `tediousjs` organization. |
| [`tedious-connection-pool`](https://www.npmjs.com/package/tedious-connection-pool) | A connection pool for Tedious. Its latest version, 1.0.5, depends on `tedious` `^1.14.0`. | Not maintained. Don't use it. For more information, see [Avoid tedious-connection-pool](connection-pooling.md#avoid-tedious-connection-pool). |
| [`msnodesqlv8`](https://www.npmjs.com/package/msnodesqlv8) | A different driver that calls the Microsoft ODBC Driver for SQL Server through a native module. It doesn't use Tedious. | Third-party. To move from it to Tedious, see [Migrate to Tedious](migrate-to-tedious.md). |

## Related content

- [Install the Tedious driver for Node.js](install.md)
- [What's new in Tedious](whats-new.md)
- [Security best practices for Tedious](security-best-practices.md)
- [Limitations of Tedious](limitations.md)
- [Node.js release schedule](https://github.com/nodejs/release#release-schedule)
