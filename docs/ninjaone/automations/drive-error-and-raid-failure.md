---
id: 'b592c941-008e-4963-9fac-758aaf295497'
slug: /b592c941-008e-4963-9fac-758aaf295497
title: 'Drive Error and Raid Failure'
title_meta: 'Drive Error and Raid Failure'
keywords: ['disk', 'raid', 'drive error', 'bad block', 'controller error', 'event log']
description: 'Checks the Windows System event log for drive and RAID errors logged since its last run.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Overview

This automation checks the Windows System event log for drive errors logged since its last run.

It is run by the [Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition, which raises an alert when drive errors are found.

:::note  
Running this automation manually also updates the last run time. The condition will not check those same events again.  
:::

## Script Variables

Leave these empty to use the custom field values.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `Allowed Controller Errors` | Integer | No | Number of controller errors (Event ID 11) allowed since the last run. `0` = alert on the first error. |
| `Allowed Bad Blocks` | Integer | No | Number of bad block errors (Event ID 7) allowed since the last run. `0` = alert on the first error. |
| `Skip Virtual Machines` | Drop-down (`Enable`, `Disable`) | No | `Enable` = do not check virtual machines. |
| `Exclude Removable Media` | Drop-down (`Enable`, `Disable`) | No | `Enable` = ignore errors from USB, SD, MMC and FireWire disks. |
| `Exclude Disconnected Disks` | Drop-down (`Enable`, `Disable`) | No | `Enable` = ignore errors from disks that are no longer attached. |

:::note  
**Allowed Controller Errors** and **Allowed Bad Blocks** must have a value in either the script variable or the custom field. Without a value, the check does not run. The drop-downs count as `Disable` when empty.  
:::

## Sample Run

![Image1](../../../static/img/docs/b592c941-008e-4963-9fac-758aaf295497/Sample-run.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b) | System, Organization, Location, Device | Integer | Number of controller errors allowed since the last run. |
| [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa) | System, Organization, Location, Device | Integer | Number of bad block errors allowed since the last run. |
| [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3) | System, Organization, Location, Device | Drop-down | Skips virtual machines. |
| [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d) | System, Organization, Location, Device | Drop-down | Ignores errors from USB, SD, MMC and FireWire disks. |
| [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) | System, Organization, Location, Device | Drop-down | Ignores errors from disks that are no longer attached. |
| [cPVAL Drive Errors Last Runtime](/docs/80d05cab-37af-4bac-a129-463fed671d6e) | Device | Text | Time of the last run. Filled in by the automation. Do not edit it. |

## Dependencies

- [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
- [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
- [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
- [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
- [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)
- [Custom Field: cPVAL Drive Errors Last Runtime](/docs/80d05cab-37af-4bac-a129-463fed671d6e)
- [Condition: Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/drive-error-and-raid-failure.ps1)

## Output

The result is shown in the device's **Activities**. No files are saved on the device.

## Changelog

### 2026-12-31

- Removed the Lookback Minutes script variable and custom field. The automation now checks the events logged since its last run.
- Added the [cPVAL Drive Errors Last Runtime](/docs/80d05cab-37af-4bac-a129-463fed671d6e) custom field to store the last run time.
- Removed the log files. Nothing is saved on the device.
- Updated the output messages.

### 2026-12-21

- Initial version of the document