---
id: 'f85541af-e94b-445d-951e-ec4521152601'
slug: /f85541af-e94b-445d-951e-ec4521152601
title: 'Repair-StrapperInstallation'
title_meta: 'Repair-StrapperInstallation'
keywords: ['strapper', 'module', 'repair', 'permissions', 'remediation', 'powershell-module']
description: 'Removes Strapper module installations that a standard user could have changed, deletes the old Strapper database, and can install the version of Strapper approved by ProVal.'
tags: ['cleanup', 'permissions', 'security', 'vulnerability', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

Earlier versions of the [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f) module let standard users change files in the module folder, while scheduled automation loads Strapper as SYSTEM. Upgrading Strapper closes that gap but can't prove the files weren't changed while it was open. This script removes every Strapper installation that can't be trusted, cleans up the rest, and can then install the version of Strapper approved by ProVal. It makes changes.

**Key Features:**

- **Safe on an untrusted machine:** The script never loads Strapper, so a changed module can't run during the repair.
- **Closes open permissions:** Removes write access for Everyone, Users and Authenticated Users from the Strapper module folders.
- **Removes untrusted versions:** Deletes every Strapper version that can't be trusted. Nothing outside the module folder is touched.
- **Removes the old database:** Deletes the old `Strapper.db` files, which any user could change.
- **Verified install:** With `-Install`, installs the approved Strapper version from ProVal's File Server only after it passes a hash check. The PowerShell Gallery isn't used.
- **Preview mode:** With `-WhatIf`, reports what it would change without changing anything.

## Requirements

- PowerShell version 5.1 or later.
- Windows 10, Windows 11, or Windows Server 2016 or later.
- Administrative privileges (SYSTEM context).
- Network access to **ProVal's File Server** when `-Install` is used.

## Payload Usage

### Example 1

Shows what the script would remove, repair or install, without changing anything.

```powershell
.\Repair-StrapperInstallation.ps1 -RemoveAllOlder -Install -WhatIf
```

### Example 2

Removes every Strapper version older than 1.8.0 and every version that can't be trusted, then installs the approved version. This is the recommended way to run it.

```powershell
.\Repair-StrapperInstallation.ps1 -RemoveAllOlder -Install
```

### Example 3

Removes only the versions that can't be trusted and deletes the old database from the rest. Nothing is installed.

```powershell
.\Repair-StrapperInstallation.ps1
```

## What Happens When You Run the Script

1. The script closes each Strapper module folder for Windows PowerShell and PowerShell 7. It gives the folder to the Administrators group when someone else owns it, and removes write access for Everyone, Users and Authenticated Users.
2. It checks every installed Strapper version. A version can't be trusted when:
   - Its version is 1.7.2.x.
   - Non-administrators had write access to it.
   - A file in it is owned by someone other than SYSTEM, Administrators or TrustedInstaller.
   - The signature on its main module file no longer matches the file.
   - Its folder is a link to another location.
   - `-RemoveAllOlder` is used and the version is older than 1.8.0.
3. It deletes every version that can't be trusted. From the versions it keeps, it deletes the old `Strapper.db` files.
4. It writes one line per version to the log: removed, repaired, unchanged or failed.
5. With `-Install`, it checks which Strapper version ProVal approves. When that version is already installed, it stops here. Otherwise it downloads the Strapper package from ProVal's File Server, checks it against its published hash, and installs it for all users. When the hash check fails, nothing is installed.

You'll know it worked when the log shows `can be trusted` or `Removed Strapper` for every version, and, with `-Install`, `Installed Strapper` or `is already installed`.

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `RemoveAllOlder` | `-RemoveAllOlder` | Switch | False | False | Switch | Deletes every Strapper version older than `FixedVersion`, not only the ones that can't be trusted. |
| `Install` | `-Install` | Switch | False | False | Switch | After the cleanup, installs the version of Strapper approved by ProVal when it isn't already installed. |
| `FixedVersion` | `1.8.0` | A version number | False | `1.8.0` | Version | The first Strapper version that doesn't open these permissions. |
| `ModuleRoot` | `'C:\Program Files\WindowsPowerShell\Modules\Strapper'` | One or more folder paths | False | The Strapper module folders for Windows PowerShell and PowerShell 7 | String[] | The Strapper module folders to check. |
| `WhatIf` | `-WhatIf` | Switch | False | False | Switch | Reports what the script would change, without changing anything. |

## Good to Know

- Run it once on every machine that has had Strapper installed. Run it with `-WhatIf` first to see what it would change.
- Without `-Install`, the next ProVal script that uses Strapper installs the approved version on its own.
- The script can't tell whether a changed module already ran before the repair. It makes sure that what's left of Strapper on the machine can be trusted.
- A version folder that's in use can't be deleted. Restart the machine and run the script again.
- Use [Restore-SQLite](/docs/d4a4ef6e-02a3-48b4-85a5-30d27130662c) when Strapper is installed but can't open its database.

:::warning

The old `Strapper.db` files are deleted, not moved. Information that ProVal scripts stored in them is lost, for example how many times a user postponed a prompt. The scripts start over on their next run.

:::

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `The directory is still present. A file in it may be in use; restart the computer and run this again.` | A program has a file in that Strapper version loaded. | Restart the machine and run the script again. |
| `Strapper <version> was not installed because <folder> could not be repaired.` | The approved version's folder couldn't be deleted, so a new copy isn't installed over it. | Restart the machine and run the script again. |
| `does not match the SHA-256 hash published at` | The download was damaged or blocked. | Run the script again. If it keeps failing, check whether a proxy or security product changes downloads from ProVal's File Server. |
| `Failed to read the approved Strapper version` | ProVal's File Server couldn't be reached. | Allow HTTPS access to ProVal's File Server and run the script again. |
| `Skipping <folder> because it is a link.` | The Strapper module folder points to another location. | Remove the link and run the script again. |
| `Failed to close <folder> to non-administrators.` | A security product blocked the permission change. | Allow the script in the security product and run it again. |

## Output

The script removes permissions, deletes untrusted Strapper versions and old database files, and, with `-Install`, installs the approved Strapper version in `C:\Program Files\WindowsPowerShell\Modules\Strapper`.

Log files (next to the script):

- `.\Repair-StrapperInstallation-log.txt`
- `.\Repair-StrapperInstallation-error.txt`

## Changelog

### 2026-12-25

- Initial version of the document
