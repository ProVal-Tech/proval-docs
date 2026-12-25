---
id: '894bc4d7-204a-4db3-8dae-21bb2a009e2a'
slug: /894bc4d7-204a-4db3-8dae-21bb2a009e2a
title: 'Restore Strapper SQLite Libraries'
title_meta: 'Restore Strapper SQLite Libraries'
keywords: ['strapper', 'sqlite', 'database', 'module', 'repair']
description: 'Runs Restore-SQLite in NinjaOne to restore the SQLite library files of the installed Strapper module from the Strapper package approved by ProVal.'
tags: ['database', 'logging', 'recovery', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

Restores the SQLite library files of the installed Strapper module when they're missing, damaged or blocked, so Strapper can open its database again. This automation runs the [Restore-SQLite](/docs/d4a4ef6e-02a3-48b4-85a5-30d27130662c) script in NinjaOne. It doesn't use custom fields; the result shows in the activity details.

:::note  
The approved Strapper version must be installed in a protected folder. When it isn't, the automation stops without changing anything; run [Repair Strapper Installation](/docs/f40fd853-afa3-402a-adec-6e3c3a338b85) with **Install Strapper** checked first. A library file that's in use can't be replaced, and the automation then shows as failed. Restart the device and run it again.  
:::

## Requirements

- Windows 10, Windows 11, or Windows Server 2016 or later
- Run As: `System`
- PowerShell 5.1
- Network access to ProVal's File Server
- The version of Strapper approved by ProVal, installed for all users

## Sample Run

**Force Restore** cleared, to replace only the files that are missing or don't match the package:

![Image1](../../../static/img/docs/894bc4d7-204a-4db3-8dae-21bb2a009e2a/image1.webp)

**Force Restore** checked, to replace every SQLite library file:

![Image2](../../../static/img/docs/894bc4d7-204a-4db3-8dae-21bb2a009e2a/image2.webp)

## Dependencies

- [Restore-SQLite](/docs/d4a4ef6e-02a3-48b4-85a5-30d27130662c)
- [Automation - Repair Strapper Installation](/docs/f40fd853-afa3-402a-adec-6e3c3a338b85)

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `Force Restore` | Checkbox | No | Unchecked | Replaces every SQLite library file, even when the installed copy matches the package. |

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/restore-strapper-sqlite-libraries.ps1)

## Output

- Activity Details
- Log files in `C:\ProgramData\_Automation\Script\Restore-SQLite`

You'll know it worked when the activity details show `Restored` followed by the number of files, or `Nothing needed to be restored`.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `Run Repair-StrapperInstallation with Install to install it.` | The approved Strapper version isn't installed. | Run [Repair Strapper Installation](/docs/f40fd853-afa3-402a-adec-6e3c3a338b85) with **Install Strapper** checked, then run this automation again. |
| The activity shows `can be changed by non-administrators, or it is a link.` | The Strapper folder isn't protected. | Run [Repair Strapper Installation](/docs/f40fd853-afa3-402a-adec-6e3c3a338b85), then run this automation again. |
| The activity shows `A file that is in use cannot be replaced; restart the computer and run this again.` | A PowerShell session has the file loaded. | Restart the device and run the automation again. |
| The activity shows `Invalid Signature`. | The script was changed after import. | Re-import the automation without editing the script. |

## Changelog

### 2026-12-25

- Initial version of the document
