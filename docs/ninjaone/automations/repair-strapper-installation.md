---
id: 'f40fd853-afa3-402a-adec-6e3c3a338b85'
slug: /f40fd853-afa3-402a-adec-6e3c3a338b85
title: 'Repair Strapper Installation'
title_meta: 'Repair Strapper Installation'
keywords: ['strapper', 'module', 'repair', 'permissions', 'remediation']
description: 'Runs Repair-StrapperInstallation in NinjaOne to remove Strapper installations that a standard user could have changed and install the version of Strapper approved by ProVal.'
tags: ['cleanup', 'permissions', 'security', 'vulnerability', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

Removes Strapper module installations that a standard user could have changed, deletes the old Strapper database, and installs the version of Strapper approved by ProVal. This automation runs the [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601) script in NinjaOne. It doesn't use custom fields; the result shows in the activity details.

:::note  
Run it once on every Windows device that has had Strapper installed, with **Report Only** checked first to see what it would change. The automation shows as failed when a Strapper version folder can't be deleted, usually because it's in use. Restart the device and run it again.  
:::

## Requirements

- Windows 10, Windows 11, or Windows Server 2016 or later
- Run As: `System`
- PowerShell 5.1
- Network access to ProVal's File Server

## Sample Run

**Report Only** checked, to see what the repair would change without changing anything:

![Image1](../../../static/img/docs/f40fd853-afa3-402a-adec-6e3c3a338b85/image1.webp)

**Remove All Older** and **Install Strapper** checked, and **Report Only** cleared, to run the repair and install the approved Strapper version:

![Image2](../../../static/img/docs/f40fd853-afa3-402a-adec-6e3c3a338b85/image2.webp)

## Dependencies

- [Repair-StrapperInstallation](/docs/f85541af-e94b-445d-951e-ec4521152601)

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `Remove All Older` | Checkbox | No | Checked | Deletes every Strapper version older than 1.8.0, not only the ones that can't be trusted. |
| `Install Strapper` | Checkbox | No | Checked | Installs the version of Strapper approved by ProVal after the cleanup, when it isn't already installed. |
| `Report Only` | Checkbox | No | Unchecked | Shows what would be removed, repaired or installed, without changing anything. |

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/repair-strapper-installation.ps1)

## Output

- Activity Details
- Log files in `C:\ProgramData\_Automation\Script\Repair-StrapperInstallation`

You'll know it worked when the activity details show `can be trusted` or `Removed Strapper` for every version, and `Installed Strapper` or `is already installed`.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `A file in it may be in use; restart the computer and run this again.` | A program has a file in that Strapper version loaded. | Restart the device and run the automation again. |
| The activity shows `does not match its published SHA256` or `does not match the SHA-256 hash published at`. | A download was damaged or changed on the way. | Run the automation again. If it keeps failing, check whether a proxy or security product changes downloads from ProVal's File Server. |
| The activity shows `Invalid Signature`. | The script was changed after import. | Re-import the automation without editing the script. |
| The activity shows `A security application seems to have interrupted the script.` | A security product blocked the script before it wrote its log. | Allow the script in the security product and run the automation again. |

## Changelog

### 2026-12-25

- Initial version of the document
