---
title: Secure SqlPackage Output Files
description: Learn optional approaches to signing SqlPackage output files with OpenPGP or NuGet, and verify trusted signers in signed-artifact workflows.
author: mhyon
ms.author: mahyon
ms.date: 12/04/2026
ms.service: sql
ms.subservice: tools-other
ms.topic: how-to
ms.collection:
  - data-tools
ai-usage: ai-generated
---

# Secure SqlPackage output files

Signing and signature verification are optional security measures for files that you distribute or store after running SqlPackage. SqlPackage doesn't require signed artifacts. If you choose a signed-artifact workflow, you can sign `.dacpac` files created by [Extract](sqlpackage-extract.md) and `.bacpac` files created by [Export](sqlpackage-export.md), then verify their signatures before [Publish](sqlpackage-publish.md) or [Import](sqlpackage-import.md). You can also apply these approaches to generated SQL scripts and reports.

A checksum alone doesn't establish authenticity when an attacker can modify both a file and its checksum. A digital signature lets you detect changes made after signing and verify that the file was signed with an approved key. If you decide to use signing, choose one of these approaches:

- [Create a detached OpenPGP signature](#sign-and-verify-with-gnupg) to sign a file without changing its contents.
- [Include the file in a signed NuGet package](#sign-and-verify-a-nuget-wrapper) to integrate with a NuGet-based distribution workflow.

> [!IMPORTANT]
> SqlPackage doesn't create or verify these external signatures. If your workflow requires signed artifacts, verify the signature against an approved signer before passing a file to SqlPackage. In that workflow, stop if the signature is missing, invalid, or from an unexpected signer. Don't fall back to an unsigned file.

Signing doesn't encrypt the files or establish that their database changes are safe. `.bacpac` and `.dacpac` contents are compressed, not encrypted, and can contain sensitive data. Restrict access to the files, use encrypted storage and transport where appropriate, and review deployments before applying them.

## Prepare a trusted signing workflow

If you adopt a signed-artifact workflow, perform signing in a trusted environment after the output file is complete. Don't modify the file after signing. Keep the file protected against modification between verification and use, including when you extract it from a verified archive.

- Protect private signing keys with your organization's approved key-management tools. Don't put private keys or passphrases in source control, command-line arguments, or pipeline logs.
- Obtain approved public-key or certificate fingerprints through an authenticated channel independent of the downloaded artifact. An attacker who can replace an artifact might also replace a public key supplied with it.
- Store the approved fingerprints and verification configuration in an access-controlled location. Update them through an authorized process when keys rotate, expire, or are revoked.
- Confirm that the artifact is the version approved for your deployment. A valid signature doesn't prevent substitution with an older, correctly signed artifact.

The examples use a [supported version of PowerShell 7](/powershell/scripting/install/powershell-support-lifecycle) on Windows and an existing `AdventureWorksLT.dacpac` file in an access-controlled working directory. Replace the placeholder fingerprints and paths with your approved values. For a `.bacpac`, substitute its file name and use Import after verification.

## Sign and verify with GnuPG

Use [GnuPG](https://www.gnupg.org/) version 2.4.1 or later for the following examples. The verification example uses `--assert-signer` to require the approved signing key, rather than accepting any key in the local keyring. GnuPG is also available for Linux and macOS; adapt the paths for your environment.

### Prepare the signing key

Get an organization-approved OpenPGP signing key. If you need to create a key, use `gpg --full-generate-key` and follow your organization's algorithm, expiration, and private-key protection requirements.

Export only the public key for distribution to consumers. Replace `<approved-primary-key-fingerprint>` with the full primary-key fingerprint, without spaces. The primary-key fingerprint is the value on the line after `pub`. If the displayed fingerprint contains spaces, remove them before using it in signing or verification commands.

```powershell
$ErrorActionPreference = "Stop"

gpg --armor --output ".\signer-public-key.asc" --export "<approved-primary-key-fingerprint>"
if ($LASTEXITCODE -ne 0 -or (Get-Item -LiteralPath ".\signer-public-key.asc").Length -eq 0) {
    throw "Public-key export failed."
}
```

On the consuming system, inspect the public key before importing it:

```powershell
$ErrorActionPreference = "Stop"

gpg --show-keys ".\signer-public-key.asc"
if ($LASTEXITCODE -ne 0) {
    throw "Public-key inspection failed."
}
```

Compare the full primary-key fingerprint with the value you get through your independent, authenticated channel. Don't trust the key solely because its name or email address matches the expected signer. After you confirm the fingerprint, import the key:

```powershell
$ErrorActionPreference = "Stop"

gpg --import ".\signer-public-key.asc"
if ($LASTEXITCODE -ne 0) {
    throw "Public-key import failed."
}
```

Keep the verification system's public keys current, including revocation information, according to your organization's key-management policy.

### Sign the output file

On the signing system, create an ASCII-armored detached signature:

```powershell
$ErrorActionPreference = "Stop"

gpg --armor --detach-sign --local-user "<approved-primary-key-fingerprint>" ".\AdventureWorksLT.dacpac"
if ($LASTEXITCODE -ne 0) {
    throw "Package signing failed."
}
```

This command creates `AdventureWorksLT.dacpac.asc` without changing `AdventureWorksLT.dacpac`. Distribute both files together. For unattended signing, configure an approved signing agent or hardware-backed key instead of embedding a passphrase in a script.

### Verify before use

On the consuming system, verify the signature against both the exact file and the approved full primary-key fingerprint:

```powershell
$ErrorActionPreference = "Stop"

gpg --batch --assert-signer "<approved-primary-key-fingerprint>" --verify ".\AdventureWorksLT.dacpac.asc" ".\AdventureWorksLT.dacpac"
if ($LASTEXITCODE -ne 0) {
    throw "Package signature verification failed. Don't publish or import the file."
}
```

For a workflow that requires signed artifacts, continue to **Publish** or **Import** only after this command succeeds. A missing signature, modified file, or signature from a different key must stop that workflow.

> [!NOTE]
> A `Good signature` message by itself doesn't establish that the key belongs to an approved signer. The fingerprint check and `--assert-signer` requirement are essential even when GnuPG reports a cryptographically valid signature.
>
> If the key isn't certified in your local keyring, GnuPG might also report `WARNING: This key is not certified with a trusted signature!`. This warning doesn't by itself indicate signature verification failure. In this workflow, you establish approval by independently confirming the signer's fingerprint; `--assert-signer` enforces a match with that approved fingerprint.

For command details, see [GnuPG signing and verification commands](https://www.gnupg.org/documentation/manuals/gnupg/Operational-GPG-Commands.html).

## Sign and verify a NuGet wrapper

For a NuGet-based workflow, include the unchanged output file inside a genuine `.nupkg` package and sign the outer package. Don't rename a `.dacpac` or `.bacpac` to `.nupkg`; it isn't a NuGet package.

These examples require Windows, [NuGet CLI](/nuget/install-nuget-client-tools) version 7.0 or later, and an approved code-signing certificate with its private key accessible in the signing user's `CurrentUser\My` certificate store. Use a trusted certificate chain and your certificate provider's RFC 3161 timestamp service. See [Sign a NuGet package](/nuget/create-packages/sign-a-package) for certificate requirements.

### Create the wrapper package

Save the following manifest as `Contoso.Database.nuspec` beside `AdventureWorksLT.dacpac`. Use a package identifier and version appropriate for your release.

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2013/05/nuspec.xsd">
  <metadata>
    <id>Contoso.Database</id>
    <version>1.0.0</version>
    <authors>Contoso</authors>
    <description>Database deployment artifact.</description>
  </metadata>
  <files>
    <file src="AdventureWorksLT.dacpac" target="content" />
  </files>
</package>
```

Create the package:

```powershell
$ErrorActionPreference = "Stop"

nuget.exe pack ".\Contoso.Database.nuspec" -BasePath "." -OutputDirectory "." -NonInteractive
if ($LASTEXITCODE -ne 0) {
    throw "NuGet packaging failed."
}
```

This command creates `Contoso.Database.1.0.0.nupkg`. Include only the files needed by the consumer; don't package signing keys or credentials.

### Sign the wrapper package

Replace `<approved-certificate-sha256-fingerprint>` with the approved certificate's SHA-256 fingerprint, without spaces, and `<timestamp-service-url>` with your provider's timestamp service.

The Windows certificate store's `Thumbprint` property is SHA-1. You can use that value to locate the certificate and calculate the SHA-256 fingerprint required by these NuGet commands. Replace `<sha1-thumbprint>` with the certificate's `Thumbprint` value:

```powershell
(Get-Item -LiteralPath "Cert:\CurrentUser\My\<sha1-thumbprint>").GetCertHashString("SHA256")
```

Sign the package:

```powershell
$ErrorActionPreference = "Stop"

nuget.exe sign ".\Contoso.Database.1.0.0.nupkg" -CertificateFingerprint "<approved-certificate-sha256-fingerprint>" -CertificateStoreLocation CurrentUser -CertificateStoreName My -HashAlgorithm SHA256 -Timestamper "<timestamp-service-url>" -TimestampHashAlgorithm SHA256 -NonInteractive
if ($LASTEXITCODE -ne 0) {
    throw "NuGet package signing failed."
}
```

The timestamp supports verification after the signing certificate expires, subject to certificate validation and your organization's policy. Distribute the signed package through a private, access-controlled feed or artifact store. Don't publish sensitive database artifacts to public nuget.org.

### Verify and extract before use

On the consuming system, verify the downloaded package against the approved certificate fingerprint before extracting its contents:

```powershell
$ErrorActionPreference = "Stop"

nuget.exe verify -Signatures ".\Contoso.Database.1.0.0.nupkg" -CertificateFingerprint "<approved-certificate-sha256-fingerprint>" -NonInteractive
if ($LASTEXITCODE -ne 0) {
    throw "NuGet signature verification failed. Don't extract or use the package."
}

Add-Type -AssemblyName System.IO.Compression.FileSystem
New-Item -ItemType Directory -Path ".\verified" -ErrorAction Stop | Out-Null
[System.IO.Compression.ZipFile]::ExtractToDirectory(
    (Resolve-Path -LiteralPath ".\Contoso.Database.1.0.0.nupkg").ProviderPath,
    (Resolve-Path -LiteralPath ".\verified").ProviderPath
)
```

The `verified` directory must not already exist. Run this example in an access-controlled working directory and protect both the verified archive and extracted files against replacement. After successful verification and extraction, pass `.\verified\content\AdventureWorksLT.dacpac` to SqlPackage Publish. SqlPackage consumes the extracted database artifact, not the `.nupkg` file.

If you choose to require signed packages during NuGet restore or install, configure `signatureValidationMode` to `require` and configure approved `trustedSigners`. Don't assume default restore settings reject unsigned packages or unexpected signers. See [Manage package trust boundaries](/nuget/consume-packages/installing-signed-packages) and [NuGet verify](/nuget/reference/cli-reference/cli-ref-verify).

For .NET CLI alternatives, see [dotnet nuget sign](/dotnet/core/tools/dotnet-nuget-sign), [dotnet nuget verify](/dotnet/core/tools/dotnet-nuget-verify), and their [platform requirements](/dotnet/core/tools/nuget-signed-package-verification).

## Enforce verification in deployment workflows

If you choose to enforce signed artifacts in your [development pipeline](sqlpackage-pipelines.md#verify-artifacts-before-deployment), make signing and verification required steps for that workflow. Sign after Extract, Export, or a SQL project build, and verify after download but before any step consumes the file, including Script or DeployReport.

In that workflow, configure the pipeline to stop on verification errors. Don't bypass the verification step, ignore its exit code, or continue with an unsigned copy. Test that modified artifacts, missing or removed signatures, and signatures from unapproved keys all prevent deployment.

Retain the signed artifact, its signature when detached, the approved release identifier, and verification results for auditing. Signing a `.dacpac` doesn't protect external data files that it references, such as [Parquet files](sqlpackage-with-data-in-parquet-files.md). Protect those files separately.

## Related content

- [SqlPackage](sqlpackage.md)
- [SqlPackage in development pipelines](sqlpackage-pipelines.md)
- [Data-tier applications overview](../sql-database-projects/concepts/data-tier-applications/overview.md)
