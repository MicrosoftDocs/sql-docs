---
title: Upgrade SQL Server Connector for Azure Key Vault for TDE
description: Upgrade SQL Server Connector for Azure Key Vault from 1.0.4.0 to 1.0.5.0, or recover a database after a key-version change.
author: Pietervanhove
ms.author: pivanho
ms.reviewer: pivanho
ms.date: 12/09/2026
ms.service: sql
ms.subservice: security
ms.topic: how-to
---

# Upgrade SQL Server Connector for Azure Key Vault for TDE

[!INCLUDE [SQL Server](../../../includes/applies-to-version/sqlserver.md)]

Migrate SQL Server transparent data encryption (TDE) from Azure Key Vault (AKV) extensible key management (EKM) connector **1.0.4.0** to **1.0.5.0**. This procedure changes the protection of the existing database encryption key (DEK) to use the connector's new thumbprint model. It doesn't create a new DEK or disable TDE.

For an online database, follow [Path A: Planned migration](#path-a-planned-migration). If your database is already in `RECOVERY_PENDING` after another version of its AKV key was created, follow [Path B: Recovery migration](#path-b-recovery-migration).

Before starting either path, complete the [prerequisites](#prerequisites) and [identify the current configuration](#identify-the-current-configuration).

> [!IMPORTANT]
> Connector versions 1.0.4.0 and 1.0.5.0 calculate AKV key thumbprints differently.
>
> Upgrading the connector DLL alone doesn't migrate the TDE protector.
>
> Preserve access to the original AKV key version throughout the migration.

## Applies to

| Component | Configuration |
| --- | --- |
| Product | SQL Server on Windows |
| Encryption | Transparent Data Encryption (TDE) |
| Key management | Azure Key Vault through EKM |
| Original connector | 1.0.4.0 |
| Target connector | 1.0.5.0 |
| Key type | RSA asymmetric key |

## Understand the thumbprint change

EKM connector versions 1.0.4.0 and 1.0.5.0 calculate AKV key thumbprints differently.

| Connector version | Thumbprint calculation |
| --- | --- |
| 1.0.4.0 | Derived from the AKV key name |
| 1.0.5.0 | Derived from the RSA public-key material |

Because of this difference, the same AKV key can have different thumbprints depending on the connector version.

SQL Server uses the protector thumbprint to identify the asymmetric key that protects the DEK. Upgrading the connector DLL by itself doesn't update the DEK protector. The migration process must re-protect the existing DEK after you verify the new thumbprint against the intended key version.

Keep the original AKV key version available. Don't assume that the latest version is the one protecting the DEK. For key-version examples and recovery background, see [Why multiple AKV key versions can prevent recovery](#why-multiple-akv-key-versions-can-prevent-recovery).

## Prerequisites

Before you begin, confirm that your environment matches the [configuration covered by this article](#applies-to), collect the required information, and complete the safety checks in this section.

The credential examples use a client ID and client secret. Have these values available for the setup authentication. To calculate the new thumbprint, you also need Windows, the Azure CLI, and an authenticated identity with permission to retrieve the key. See [New connector 1.0.5.0](#new-connector-1050).

### Connector downloads

| Version | Download |
| --- | --- |
| 1.0.4.0 | [SQL Server Connector 1.0.4.0 installer](https://download.microsoft.com/download/8/0/9/809494f2-bac9-4388-ad07-7eaf9745d77b/SQL%20Server%20Connector%20for%20Microsoft%20Azure%20Key%20Vault%201.0.4.0.msi) |
| 1.0.5.0 | [SQL Server Connector download page](https://www.microsoft.com/download/details.aspx?id=45344) |

### Required information

Collect the following information before making changes. Use the [configuration queries](#identify-the-current-configuration) to record the database state, provider details, and existing protector.

| Information | What to record or verify |
| --- | --- |
| SQL Server instance and database | Record the instance and encrypted database names. Check the database state with `sys.databases`. |
| Connector version, provider name, and DLL path | Record the provider details from `sys.cryptographic_providers`. Confirm that the starting connector version is 1.0.4.0. |
| Existing asymmetric key and legacy thumbprint | Record the protector name and thumbprint from the current TDE protector query. |
| AKV vault hostname and key name | Record the vault hostname and the key name used by the existing protector. |
| Original AKV key version | Record the full, versioned URL of the key that protects the DEK. Don't assume that the latest key version is the original version. If you can't identify the original version, stop and investigate. |
| New thumbprint | Calculate and record the expected thumbprint from the intended, versioned key URL by using the [connector 1.0.5.0 reference script](#new-connector-1050). |
| SQL Server service account | Record the service account for each affected instance so you can verify its access to the connector DLL and provider registry subtree. |
| EKM credential and login | Record the existing credential and TDE login names, and identify the setup login used to open the key. |

### Safety requirements

Before proceeding:

1. Take and verify a database backup when the database is accessible.
2. Preserve the connector 1.0.4.0 installation files.
3. Confirm that the original AKV key version remains available.
4. Plan a maintenance window for SQL Server service restarts.
5. Identify other databases and instances using the same connector.

> [!CAUTION]
> Don't:
>
> - Delete the original AKV key or required key versions.
> - Replace the TDE protector without verifying the new key.
> - Create another DEK.
> - Disable TDE as part of this migration.
> - Assume the newest AKV key version protects the DEK.
> - Delete the legacy connector files or thumbprint mappings required for older backup recovery.

### Example configuration

The procedures use the following example configuration.

| Object | Example |
| --- | --- |
| Database | `EkmTdeTest` |
| EKM provider | `AKVProvider` |
| Original asymmetric key | `CONTOSO_KEY` |
| New asymmetric key | `CONTOSO_KEY_1050` |
| TDE login | `TDE_Login` |
| AKV key name | `SQLEkmKey` |
| Vault | `contosotdekv` |
| Original key version | `58e5901cdd3d45a8b2f80c29983e441f` |
| Legacy thumbprint | `0xB6B99F2CD94564` |
| New thumbprint | `0xDE6DDFA801BEE33CD0275565F7774594C1B12568` |

Replace these values with those from your environment.

## Identify the current configuration

Run the following queries before selecting a migration path.

### 1. Check the database state

Run the following command in `master`:

```sql
USE [master];
GO

SELECT
    name,
    state_desc
FROM sys.databases
WHERE name = N'EkmTdeTest';
GO
```

Interpret the result:

- `ONLINE`: Continue with the planned migration.
- `RECOVERY_PENDING`: Continue with the recovery procedure.

If the database is in another state, investigate that condition before applying this procedure.

### 2. Identify the EKM connector version

```sql
USE [master];
GO

SELECT
    name,
    version,
    dll_path,
    is_enabled
FROM sys.cryptographic_providers
WHERE name = N'AKVProvider';
GO
```

Verify:

- The provider is registered.
- The connector version is 1.0.4.0.
- The DLL path points to the expected installation.
- `is_enabled = 1`.

### 3. Identify the current TDE protector

```sql
USE [master];
GO

SELECT
    d.name,
    dek.encryption_state,
    dek.encryptor_thumbprint,
    ak.name AS protector_name
FROM sys.dm_database_encryption_keys AS dek
JOIN sys.databases AS d
    ON d.database_id = dek.database_id
LEFT JOIN sys.asymmetric_keys AS ak
    ON ak.thumbprint = dek.encryptor_thumbprint
WHERE d.name = N'EkmTdeTest';
GO
```

Record the protector name and thumbprint.

For the example configuration:

| Property | Value |
| --- | --- |
| Protector | `CONTOSO_KEY` |
| Thumbprint | `0xB6B99F2CD94564` |

## Choose the migration path

Start with the path that matches your database state, and follow its cross-references to shared steps.

| Database condition | Action |
| --- | --- |
| Database is `ONLINE` | Follow [Path A: Planned migration](#path-a-planned-migration) |
| Database is `RECOVERY_PENDING` after an AKV key-version change | Follow [Path B: Recovery migration](#path-b-recovery-migration) |

---

## Path A: Planned migration

Use this procedure when the database is online and protected by an asymmetric key through connector 1.0.4.0.

### Step 1. Preserve the existing connector

Before installing version 1.0.5.0:

1. Back up the existing connector installation folder.
2. Retain the original AKV key URL and legacy thumbprint.
3. Confirm that a verified database backup is available.
4. Stop the SQL Server service.
5. Stop any other SQL Server instances using the same connector binary.

> [!IMPORTANT]
> Installing connector 1.0.5.0 removes the older connector installation.
>
> Preserve the older files for legacy backup recovery.

### Step 2. Install connector 1.0.5.0

Download the newer connector:

[SQL Server Connector download](https://www.microsoft.com/download/details.aspx?id=45344)

During installation:

1. Select **Yes** when prompted to upgrade.
2. Keep the default installation location unless your environment requires another path.
3. Verify that the installed DLL has version 1.0.5.0.
4. Confirm that the SQL Server service account can access the DLL.

Default DLL path:

```text
C:\Program Files\SQL Server Connector for Microsoft Azure Key Vault\Microsoft.AzureKeyVaultService.EKM.dll
```

Start SQL Server after installation.

### Step 3. Update the registered EKM provider

Run in `master`:

```sql
USE [master];
GO

ALTER CRYPTOGRAPHIC PROVIDER [AKVProvider]
FROM FILE =
'C:\Program Files\SQL Server Connector for Microsoft Azure Key Vault\Microsoft.AzureKeyVaultService.EKM.dll';
GO
```

Restart SQL Server after updating the provider.

Reconnect and verify:

```sql
SELECT
    name,
    version,
    dll_path,
    is_enabled
FROM sys.cryptographic_providers
WHERE name = N'AKVProvider';
GO
```

**Expected result:**

| Property | Expected value |
| --- | --- |
| Version | `1.0.5.0` |
| Enabled | `1` |
| DLL path | Newly installed connector |

> [!WARNING]
> Stop if the provider version is incorrect or the provider is disabled.
>
> Do not proceed until the provider is correctly registered.

### Step 4. Open the AKV key by using connector 1.0.5.0

Keep the existing legacy asymmetric key and its TDE login.

Create a separate setup credential so the original TDE credential stays attached to `TDE_Login`.

Run in `master`:

```sql
USE [master];
GO

CREATE CREDENTIAL [sysadmin_ekm_cred_1050]
WITH IDENTITY = '<KEY_VAULT_NAME>',
     SECRET = '<CLIENT_ID_WITHOUT_HYPHENS><CLIENT_SECRET>'
FOR CRYPTOGRAPHIC PROVIDER [AKVProvider];
GO

ALTER LOGIN [<DOMAIN>\<SETUP_LOGIN>]
ADD CREDENTIAL [sysadmin_ekm_cred_1050];
GO
```

Run the following command as the setup login with the attached credential:

```sql
USE [master];
GO

CREATE ASYMMETRIC KEY [CONTOSO_KEY_1050]
FROM PROVIDER [AKVProvider]
WITH PROVIDER_KEY_NAME = 'SQLEkmKey',
     CREATION_DISPOSITION = OPEN_EXISTING;
GO
```

`OPEN_EXISTING` opens an existing AKV key. It doesn't create a new key in AKV.

#### Verify the thumbprints

```sql
SELECT
    name,
    algorithm_desc,
    key_length,
    thumbprint
FROM sys.asymmetric_keys
WHERE name IN
(
    N'CONTOSO_KEY',
    N'CONTOSO_KEY_1050'
);
GO
```

Expected values for the example configuration:

| Asymmetric key | Thumbprint |
| --- | --- |
| `CONTOSO_KEY` | `0xB6B99F2CD94564` |
| `CONTOSO_KEY_1050` | `0xDE6DDFA801BEE33CD0275565F7774594C1B12568` |

> [!CAUTION]
> Verify that the new thumbprint matches the thumbprint calculated from the intended, versioned AKV key URL.
>
> `PROVIDER_KEY_NAME` opens the key by name. Don't assume it resolves to the original key version.
>
> **Stop if the thumbprint differs. Don't re-protect the DEK with an unverified key.**

See [Reference: Thumbprint computation](#reference-thumbprint-computation).

### Step 5. Configure the TDE login

Reuse the existing `TDE_Login`.

Detach the newer credential from the setup login, remove the older credential mapping from `TDE_Login`, create the login again with the new asymmetric key, and attach the newer credential.

```sql
USE [master];
GO

ALTER LOGIN [<DOMAIN>\<SETUP_LOGIN>]
DROP CREDENTIAL [sysadmin_ekm_cred_1050];
GO

ALTER LOGIN [TDE_Login]
DROP CREDENTIAL [sysadmin_ekm_cred];
GO

DROP LOGIN [TDE_Login]
GO

CREATE LOGIN TDE_Login
    FROM ASYMMETRIC KEY CONTOSO_KEY_1050;

ALTER LOGIN [TDE_Login]
ADD CREDENTIAL [sysadmin_ekm_cred_1050];
GO
```

Stop and resolve any credential-mapping error before continuing.

### Step 6. Re-protect the database encryption key

Run the following command **in the encrypted database, not in `master`**.

```sql
USE [EkmTdeTest];
GO

ALTER DATABASE ENCRYPTION KEY
ENCRYPTION BY SERVER ASYMMETRIC KEY [CONTOSO_KEY_1050];
GO
```

This command changes the asymmetric key protecting the existing DEK.

It doesn't require creating a new DEK or disabling TDE.

### Step 7. Verify the migrated database

```sql
USE [master];
GO

SELECT
    d.name,
    dek.encryption_state,
    dek.encryptor_thumbprint,
    ak.name AS protector_name
FROM sys.dm_database_encryption_keys AS dek
JOIN sys.databases AS d
    ON d.database_id = dek.database_id
LEFT JOIN sys.asymmetric_keys AS ak
    ON ak.thumbprint = dek.encryptor_thumbprint
WHERE d.name = N'EkmTdeTest';
GO
```

Expected result for the following example:

| Property | Expected value |
| --- | --- |
| Database | `EkmTdeTest` |
| Encryption state | `3` |
| Protector | `CONTOSO_KEY_1050` |
| Thumbprint | `0xDE6DDFA801BEE33CD0275565F7774594C1B12568` |

Confirm that:

1. The database is online and accessible.
2. TDE remains enabled.
3. The protector is the newer asymmetric key.
4. The thumbprint matches the intended AKV key version.
5. You can create a new backup.
6. You can restore the new backup on an appropriately configured test instance.

Repeat the migration and verification for each database that uses the legacy protector.

---

## Path B: Recovery migration

Use this procedure when a database protected through connector 1.0.4.0 can't recover after you create another version of its AKV key.

### Step 1. Identify the original AKV key version

Determine the exact AKV key version that protected the DEK before the recovery failure.

For the example configuration:

**Original version:**

```text
58e5901cdd3d45a8b2f80c29983e441f
```

**Newer version:**

```text
01f1b6588b294eaba8eea6fa9f019d64
```

Use the original version for recovery.

> [!CAUTION]
> Don't select the latest AKV key version just because it's current.
>
> If you can't identify the original version, stop and investigate.

### Step 2. Upgrade the connector

Follow Steps 1 through 3 of [Path A: Planned migration](#path-a-planned-migration).

1. Preserve the older connector files.
2. Stop SQL Server and other instances using the connector.
3. Install connector 1.0.5.0.
4. Start SQL Server.
5. Update the registered provider.
6. Restart SQL Server.
7. Verify that the provider reports version 1.0.5.0 and is enabled.

> [!IMPORTANT]
> Installing the newer connector alone doesn't complete database recovery.
>
> You must still map the original key version to the legacy thumbprint.

### Step 3. Map the legacy thumbprint to the original key version

Connector 1.0.4.0 derives the thumbprint from the AKV key name.

For the example key:

| Property | Value |
| --- | --- |
| Key name | `SQLEkmKey` |
| Legacy thumbprint | `0xB6B99F2CD94564` |

The registry mapping associates this legacy thumbprint with the original AKV key version.

#### Configure the registry

1. Back up the Windows registry.
2. Open Registry Editor as an administrator.
3. Go to:

   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider`

4. Under this key, create the hierarchy:

   `Azure Key Vault\<vault-hostname>\<legacy-thumbprint>`

    Use the vault hostname without `https://`.

    Use the legacy thumbprint without the `0x` prefix.

5. In the thumbprint key, create a String Value (`REG_SZ`) named `KeyUri`.

Set its value to:

```text
<key-name>/<original-key-version>
```

Don't use the full HTTPS URL as the value.

#### Example registry mapping

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider\Azure Key Vault\contosotdekv.vault.azure.net\B6B99F2CD94564

KeyUri (REG_SZ) = SQLEkmKey/58e5901cdd3d45a8b2f80c29983e441f
```

#### Example registry import

Back up the registry before importing this configuration.

Save the following code as a `.reg` file.

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider]

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider\Azure Key Vault]

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider\Azure Key Vault\contosotdekv.vault.azure.net]

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQL Server Cryptographic Provider\Azure Key Vault\contosotdekv.vault.azure.net\B6B99F2CD94564]
"KeyUri"="SQLEkmKey/58e5901cdd3d45a8b2f80c29983e441f"
```

Replace the example values with values from your environment.

### Step 4. Verify database recovery

After creating the registry mapping, take the database offline and bring it back online. Verify the database state.

Run:

```sql
USE [master];
GO

SELECT
    name,
    state_desc
FROM sys.databases
WHERE name = N'EkmTdeTest';
GO
```

**Expected result:** The status changes from `RECOVERY_PENDING` to `ONLINE`.

Verify that the database is accessible.

If the database remains unavailable:

1. Check the registry mapping.
2. Verify the original AKV key version.
3. Verify access to the original key.
4. Verify registry permissions.
5. Review the SQL Server error log.
6. Review EKM provider diagnostics.

> [!WARNING]
> Don't continue with DEK re-protection until the database is online.

### Step 5. Complete the migration

After the database is online, continue with [Step 4: Open the AKV key by using connector 1.0.5.0](#step-4-open-the-akv-key-by-using-connector-1050).

The connector upgrade and provider registration are already complete.

Perform the remaining steps:

1. Open the AKV key through connector 1.0.5.0.
2. Verify the RSA-based thumbprint.
3. Configure the TDE login.
4. Re-protect the existing DEK.
5. Verify the migrated protector.
6. Create and restore-test a new backup.

---

## Background: Key-version resolution and recovery

### Database recovery after a key-version change

Use the recovery migration path when a database protected by an AKV asymmetric key becomes unavailable after another version of that key is created.

A typical sequence is:

1. The database uses EKM connector 1.0.4.0.
2. A new version of the existing AKV key is created.
3. The database remains accessible temporarily.
4. SQL Server restarts.
5. The database enters `RECOVERY_PENDING`.

The database can't complete recovery because the older connector can't reliably resolve the original AKV key version.

### Why multiple AKV key versions can prevent recovery

Connector 1.0.4.0 derives the thumbprint from the AKV key name without considering the key version.

For example, the following key versions produce the same legacy thumbprint.

**Original version:**

```text
https://contosotdekv.vault.azure.net/keys/SQLEkmKey/58e5901cdd3d45a8b2f80c29983e441f
```

**Newer version:**

```text
https://contosotdekv.vault.azure.net/keys/SQLEkmKey/01f1b6588b294eaba8eea6fa9f019d64
```

Both versions use the key name `SQLEkmKey`.

Because the legacy thumbprint doesn't identify a specific key version, the older connector can't reliably determine which version originally protected the DEK.

SQL Server might continue accessing the database while caching the required key material.

After a restart, SQL Server must retrieve the required key material again. If the connector can't resolve the original version, database recovery fails.

> [!WARNING]
> Disabling the newer AKV key version, creating another version, or making other AKV-only changes doesn't resolve the legacy connector's key-version ambiguity.
>
> Preserve the original AKV key version and follow [Path B: Recovery migration](#path-b-recovery-migration).

## Reference: Thumbprint computation

This section contains the methods used to calculate and verify thumbprints for both connector versions.

### Legacy connector 1.0.4.0

The older connector gets the thumbprint from the AKV key name.  

The vault hostname and key version don't affect the calculation.  

Save the following script as `Get-LegacyEkmThumbprint.ps1`.

> [!NOTE]
> The script supports key names up to 26 characters, which fit within the 20-byte SQL thumbprint limit.
>
> Use this script for connector 1.0.4.0 only.

```powershell
[CmdletBinding()]
param
(
    [Parameter(Mandatory = $true, Position = 0)]
    [uri] $KeyUrl
)

if (-not $KeyUrl.IsAbsoluteUri -or $KeyUrl.Scheme -ne 'https')
{
    throw 'Provide an absolute HTTPS key URL.'
}

if ($KeyUrl.AbsolutePath -cnotmatch '^/keys/([A-Za-z0-9-]+)(?:/[A-Za-z0-9-]+)?/?$')
{
    throw 'Expected a key URL with path /keys/<key-name>[/<version>]. Key names support only letters, digits, and hyphens.'
}

$keyName = $Matches[1]
if ($keyName.Length -gt 26)
{
    throw 'The legacy encoding supports at most 26 key-name characters within the 20-byte SQL thumbprint limit.'
}

$charset = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-'
$bytes = [byte[]]::new([int][Math]::Ceiling($keyName.Length * 6 / 8.0))
$bitPosition = 0

foreach ($character in $keyName.ToCharArray())
{
    $value = $charset.IndexOf($character) + 1
    for ($bit = 5; $bit -ge 0; $bit--)
    {
        $byteIndex = [int][Math]::Floor($bitPosition / 8.0)
        $shift = 7 - ($bitPosition % 8)
        $bytes[$byteIndex] = $bytes[$byteIndex] -bor ((($value -shr $bit) -band 1) -shl $shift)
        $bitPosition++
    }
}

'0x' + [BitConverter]::ToString($bytes).Replace('-', '')
```

Example:

```powershell
.\Get-LegacyEkmThumbprint.ps1 -KeyUrl 'https://contosotdekv.vault.azure.net/keys/SQLEkmKey/58e5901cdd3d45a8b2f80c29983e441f'
```

Expected output:

```text
0xB6B99F2CD94564
```

Compare the result with `sys.asymmetric_keys.thumbprint` on the instance that uses connector 1.0.4.0.

### New connector 1.0.5.0

Connector 1.0.5.0 computes the thumbprint from the RSA public-key material.

The script retrieves the public modulus and exponent from Azure Key Vault.

It doesn't export the private key.

#### Prerequisites

- Windows
- Azure CLI
- An authenticated identity with permission to retrieve the key
- The full, versioned AKV key URL

Save the following script as `Get-EkmRsaThumbprint.ps1`.

```powershell
param([Parameter(Mandatory)][uri]$KeyUrl)
$ErrorActionPreference = 'Stop'
if (-not $KeyUrl.IsAbsoluteUri -or $KeyUrl.Scheme -ne 'https' -or
    $KeyUrl.AbsolutePath -cnotmatch '^/keys/[A-Za-z0-9-]+(?:/[A-Za-z0-9-]+)?/?$') {
    throw 'Expected an HTTPS URL: /keys/<name>[/<version>].'
}
$json = & az keyvault key show --id $KeyUrl.AbsoluteUri --query key -o json --only-show-errors
if ($LASTEXITCODE -ne 0) { throw 'Key lookup failed. Check az login and key get permissions.' }
$key = ($json -join "`n") | ConvertFrom-Json
if ($key.kty -cnotin @('RSA', 'RSA-HSM') -or
    [string]::IsNullOrWhiteSpace($key.n) -or [string]::IsNullOrWhiteSpace($key.e)) {
    throw 'Expected an RSA public key with modulus n and exponent e.'
}
function Decode([string]$value) {
    $s = $value.Replace('-', '+').Replace('_', '/')
    return ,([Convert]::FromBase64String($s.PadRight([int]([Math]::Ceiling($s.Length / 4.0) * 4), '=')))
}
function UInt32Bytes([uint32]$value) { return ,([BitConverter]::GetBytes($value)) }
[byte[]]$n = Decode $key.n
[byte[]]$e = Decode $key.e
if (!$n.Length -or !$e.Length -or $e.Length -gt 4) { throw 'Invalid RSA parameters.' }
[uint32]$exponent = 0
foreach ($b in $e) { $exponent = ($exponent -shl 8) -bor $b }
[Array]::Reverse($n)
[byte[]]$blob = (UInt32Bytes 0x2400) + (UInt32Bytes 0x8004) +
    (UInt32Bytes (20 + $n.Length)) +
    [byte[]](6, 2, 0, 0) + (UInt32Bytes 0xA400) +
    (UInt32Bytes 0x31415352) + (UInt32Bytes ($n.Length * 8)) +
    (UInt32Bytes $exponent) + $n
$sha1 = [System.Security.Cryptography.SHA1]::Create()
try {
    $hash = $sha1.ComputeHash($blob)
    [Array]::Reverse($hash)
    '0x' + [BitConverter]::ToString($hash).Replace('-', '')
} finally { $sha1.Dispose() }
```

Authenticate to the appropriate tenant:

```powershell
az login --tenant '<TENANT_ID>'
```

Calculate the thumbprint:

```powershell
.\Get-EkmRsaThumbprint.ps1 -KeyUrl 'https://contosotdekv.vault.azure.net/keys/SQLEkmKey/58e5901cdd3d45a8b2f80c29983e441f'
```

Expected output for the example key version:

```text
0xDE6DDFA801BEE33CD0275565F7774594C1B12568
```

Compare the result with the thumbprint that `sys.asymmetric_keys` returns after you open the key through connector 1.0.5.0.

> [!IMPORTANT]
> Use a versioned URL.
>
> A versionless URL resolves to the current key version, which might not be the version originally protecting the DEK.

## Related content

- [SQL Server Connector for Microsoft Azure Key Vault](https://www.microsoft.com/download/details.aspx?id=45344)
- [Set up Transparent Data Encryption with Azure Key Vault for SQL Server](../../../relational-databases/security/encryption/set-up-transparent-data-encryption-with-azure-key-vault-for-sql-server.md)
- [Use SQL Server Connector with SQL encryption features](../../../relational-databases/security/encryption/use-sql-server-connector-with-sql-encryption-features.md)
