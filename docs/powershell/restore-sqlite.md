---
id: 'd4a4ef6e-02a3-48b4-85a5-30d27130662c'
slug: /d4a4ef6e-02a3-48b4-85a5-30d27130662c
title: 'Restore-SQLite'
title_meta: 'Restore-SQLite'
keywords: ['strapper', 'sqlite', 'database', 'module', 'repair', 'system-data-sqlite']
description: 'Restores the SQLite library files of the installed Strapper module from the Strapper package approved by ProVal.'
tags: ['database', 'logging', 'recovery', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

The [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f) module keeps its database in SQLite. When one of its SQLite library files is missing, damaged or blocked, Strapper can't open its database and stops logging to it. This script compares those files with the Strapper package approved by ProVal and replaces the ones that are missing or different. It makes changes only to the SQLite library files of the installed Strapper version.

**Key Features:**

- **Matching files:** The library files come from the approved Strapper package itself, so they always match the installed Strapper version.
- **Verified download:** The package comes from ProVal's File Server and is used only after it passes a hash check.
- **Only what's needed:** Files that already match the package are left alone, unless `-Force` is used.
- **Safe on its own:** The script doesn't load Strapper, and it doesn't change anything when the Strapper folder can be changed by non-administrators.

## Requirements

- PowerShell version 5.1 or later.
- Windows 10, Windows 11, or Windows Server 2016 or later.
- Administrative privileges (SYSTEM context).
- Network access to **ProVal's File Server** to download the Strapper package.
- The version of Strapper approved by ProVal, installed for all users. Run [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601) with `-Install` first when it isn't.

## Dependencies

- [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601)

## Payload Usage

### Example 1

Replaces the SQLite library files that are missing or don't match the approved Strapper package.

```powershell
.\Restore-SQLite.ps1
```

### Example 2

Replaces every SQLite library file, even the ones that match the package.

```powershell
.\Restore-SQLite.ps1 -Force
```

## What Happens When You Run the Script

1. The script checks which Strapper version ProVal approves, and finds that version in `C:\Program Files\WindowsPowerShell\Modules\Strapper`. When it isn't installed, the script stops without changing anything.
2. It checks that non-administrators can't change the Strapper folders. When they can, the script stops without changing anything.
3. It downloads the Strapper package from ProVal's File Server and checks it against its published hash. A package downloaded earlier is reused when it still matches. When the check fails, the script stops without changing anything.
4. It compares each SQLite library file with the copy in the package, and replaces the files that are missing or different. With `-Force`, it replaces all of them.
5. It writes one line per replaced file to the log, followed by a summary.

You'll know it worked when the log shows `Restored` followed by the number of files, or `Nothing needed to be restored`.

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `Force` | `-Force` | Switch | False | False | Switch | Replaces every SQLite library file, even when the installed copy matches the package. |

## Good to Know

- A library file that's in use can't be replaced. Any PowerShell session that loaded Strapper keeps its files in use. Restart the machine and run the script again.
- PowerShell sessions that were already running keep using the old files until they're restarted.
- The script only changes the SQLite library files. Use [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601) for anything else in the Strapper installation.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Strapper <version> is not installed in <folder>. Run Repair-StrapperInstallation with Install to install it.` | The approved Strapper version isn't installed. | Run [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601) with `-Install`, then run this script again. |
| `can be changed by non-administrators, or it is a link. Run Repair-StrapperInstallation first.` | The Strapper folder isn't protected. | Run [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601), then run this script again. |
| `A file that is in use cannot be replaced; restart the computer and run this again.` | A PowerShell session has the file loaded. | Restart the machine and run the script again. |
| `Failed to get the Strapper <version> package. Nothing was restored.` | ProVal's File Server couldn't be reached, or the download failed the hash check. | Allow HTTPS access to ProVal's File Server and run the script again. |

## Output

The script replaces the SQLite library files under `Libraries\SQLite` in the installed Strapper version's folder.

Log files (next to the script):

- `.\Restore-SQLite-log.txt`
- `.\Restore-SQLite-error.txt`

## Changelog

### 2026-12-25

- Initial version of the document
