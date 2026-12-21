---
id: 'b592c941-008e-4963-9fac-758aaf295497'
slug: /b592c941-008e-4963-9fac-758aaf295497
title: 'Drive Error and Raid Failure'
title_meta: 'Drive Error and Raid Failure'
keywords: ['disk', 'raid', 'drive error', 'bad block', 'controller error', 'event log']
description: 'Checks the Windows System event log for drive and RAID errors and returns a result code that the Drive Error and Raid Failure - Servers condition alerts on.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Overview

This automation checks the Windows System event log for Critical, Error and Warning events from the `disk` source within a set lookback window. It ignores known noisy messages, allows a set number of controller errors (Event ID 11) and bad blocks (Event ID 7) before reporting them, and can skip virtual machines and ignore removable or disconnected disks. Each setting comes from its script variable or, when the script variable is empty, from its custom field. It is built to run from the [Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition, which alerts when the automation finds drive errors.

:::note  
The automation reports its result through the result code: `0` = no drive errors, or a virtual machine that was skipped; `1` = drive errors found; `2` = generic script failure (the check could not run). Alert on result code `1`. Set Lookback Minutes to match how often the condition runs, so events are neither missed nor counted twice.  
:::

## Requirements

- Windows desktops, laptops and servers
- Run As: `System`
- PowerShell 5.1
- The six `cPVAL Drive Errors` custom fields, with the Automation permission set to Read Only

## Script Variables

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| Allowed Controller Errors | Integer | No | Controller errors (Event ID 11) allowed in the lookback window before alerting. `0` = alert on the first one. Leave empty to use [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b). |
| Allowed Bad Blocks | Integer | No | Bad block errors (Event ID 7) allowed in the lookback window before alerting. `0` = alert on the first one. Leave empty to use [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa). |
| Lookback Minutes | Integer | No | How far back to search the System event log, in minutes. Leave empty to use [cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09). |
| Skip Virtual Machines | Drop-down (`Enable`, `Disable`) | No | `Enable` skips virtual machines and reports them as healthy; `Disable` checks every machine. Leave empty to use [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3). |
| Exclude Removable Media | Drop-down (`Enable`, `Disable`) | No | `Enable` ignores events for disks attached by USB, SD, MMC or FireWire; `Disable` reports them. Leave empty to use [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d). |
| Exclude Disconnected Disks | Drop-down (`Enable`, `Disable`) | No | `Enable` ignores events for disks that are no longer attached, such as an unplugged USB drive; `Disable` reports them. A failed internal disk that has dropped off is ignored too. Leave empty to use [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93). |

The number settings have no default value. If both the script variable and the custom field are empty, the run stops with result code `2` and names the missing setting. An Enable/Disable setting counts as `Disable` when neither its script variable nor its custom field has a value.

## Sample Run

![Image1](../../../static/img/docs/b592c941-008e-4963-9fac-758aaf295497/Sample-run.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b) | System, Organization, Location, Device | Integer | Controller errors (Event ID 11) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa) | System, Organization, Location, Device | Integer | Bad block errors (Event ID 7) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09) | System, Organization, Location, Device | Integer | How far back, in minutes, the System event log is searched. |
| [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3) | System, Organization, Location, Device | Drop-down | `Enable` skips virtual machines and reports them as healthy. |
| [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d) | System, Organization, Location, Device | Drop-down | `Enable` ignores events for disks attached by USB, SD, MMC or FireWire. |
| [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) | System, Organization, Location, Device | Drop-down | `Enable` ignores events for disks that are no longer attached. |

## Dependencies

* [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
* [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
* [Custom Field: cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09)
* [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
* [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
* [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)
* [Condition: Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)
* [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/drive-error-and-raid-failure.ps1)

## Output

- Activity Details: each setting with where its value came from, any ignored disks, and either an OK line or the details of the drive errors found
- Log file: `C:\ProgramData\_Automation\Script\Get-DriveErrorsAndRaidFailures\Get-DriveErrorsAndRaidFailures-log.txt`
- Error log: `C:\ProgramData\_Automation\Script\Get-DriveErrorsAndRaidFailures\Get-DriveErrorsAndRaidFailures-error.txt` (only when the check could not run)

## Changelog

### 2026-12-21

- Initial version of the document