---
id: '8cde08f1-4884-4c86-ad94-12912392399f'
slug: /8cde08f1-4884-4c86-ad94-12912392399f
title: 'Strapper'
title_meta: 'Strapper'
keywords: ['strapper', 'module', 'logging', 'powershell-module', 'install-psgallerymodule']
description: 'PowerShell helper module that ProVal scripts use for their log files, stored data and verified downloads.'
tags: ['windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-11
---

## Overview

Strapper is the PowerShell helper module that ProVal scripts load when they start. It writes each script's log files, keeps small amounts of data between runs, such as how many times a prompt has been shown, and checks downloaded files before a script uses them. The scripts that need Strapper install and update it automatically, so there's nothing to set up.

**Key Features:**

- **Log files:** Each script gets its own log file next to the script, plus an error file when something fails, so you can see what it did.
- **Stored data:** Scripts can keep data between runs in a local database on the machine.
- **Verified downloads:** Scripts can refuse to use a downloaded file unless its SHA-256 hash matches the expected one.
- **Approved version only:** ProVal scripts install and load the Strapper version ProVal has approved, and remove older versions.

## Requirements

- PowerShell version 5.0 or later.
- .NET Framework 4.7.2 or later. Windows 10 version 1803 or later, Windows 11 and Windows Server 2019 or later include it. Windows Server 2016 and older Windows 10 builds may need it installed.
- Administrative privileges (SYSTEM context) to install or update Strapper.
- Network access to **ProVal's File Server** to download Strapper and its installer ([Install-PSGalleryModule.ps1](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)).

## Dependencies

- [Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547) installs and updates Strapper.

## Payload Usage

ProVal scripts install and load Strapper on their own. Below are examples for checking or installing it manually:

### Example 1

Installs or updates Strapper to the version approved by ProVal and removes older versions.

```powershell
.\Install-PSGalleryModule.ps1 -Name 'Strapper'
```

### Example 2

Shows the Strapper versions installed on the machine.

```powershell
Get-Module -Name 'Strapper' -ListAvailable
```

## What Happens When a Script Loads Strapper

1. The script checks which Strapper version ProVal has approved and which version is installed.
2. If Strapper is missing or older, or if older versions are still on the machine, the script runs [Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547) to install the approved version and remove the others.
3. The script loads exactly the approved version.
4. Strapper writes the script's log files and keeps the script's data in its database.

You'll know it worked when the script's `-log.txt` file appears next to the script.

## Parameters

This module has no parameters.

## Good to Know

- Strapper keeps its data in a different place depending on how the script runs:

  | Script runs as | Data folder |
  | -------------- | ----------- |
  | SYSTEM or an elevated administrator | `%ProgramData%\Strapper` |
  | A standard user | `%LOCALAPPDATA%\Strapper` |

- Scripts running as SYSTEM and scripts running as the logged-on user don't share data.
- Strapper doesn't change file or folder permissions anywhere on the machine.
- Only one version of Strapper is kept in `%ProgramFiles%\WindowsPowerShell\Modules\Strapper`.

:::note

Strapper 1.8.0 is a security release, and ProVal scripts update older versions automatically. Data stored by earlier versions isn't carried over, so scripts that count prompts or notifications, such as reboot prompts, start counting again once after the update.

:::

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Install-PSGalleryModule does not match its published SHA-256 hash.` | The download was changed or cut off on the way. | Run the script again. If it keeps happening, contact ProVal support. |
| The script stops when it loads Strapper, with an error about .NET Framework 4.7.2. | The machine has an older .NET Framework. | Install .NET Framework 4.7.2 or later, then run the script again. |
| A prompt or notification sequence started over. | Data from versions before 1.8.0 isn't carried over. | No action needed. It happens once after the update. |
| Any other error while Strapper is installed. | See [Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547). | Follow the Troubleshooting section of that document. |

## Output

Strapper writes these files for each script that uses it.

Log files (next to the script):

- `.\<ScriptName>-log.txt`
- `.\<ScriptName>-error.txt` (only when the script logs an error)

Stored data:

- `%ProgramData%\Strapper\Strapper.db` when the script runs as SYSTEM or an elevated administrator.
- `%LOCALAPPDATA%\Strapper\Strapper.db` when the script runs as a standard user.

The module itself is installed to `%ProgramFiles%\WindowsPowerShell\Modules\Strapper\<Version>\`.

## Changelog

### 2026-12-11

- Initial version of the document
