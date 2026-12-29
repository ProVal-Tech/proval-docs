---
id: '66395a2a-353a-49ec-ab57-72064da4936e'
slug: /66395a2a-353a-49ec-ab57-72064da4936e
title: 'Remove HP Wolf Security'
title_meta: 'Remove HP Wolf Security'
keywords: ['hp', 'wolf', 'security', 'uninstall', 'remove', 'bloatware']
description: 'Silently uninstalls HP Wolf Security, HP Wolf Security - Console, and HP Security Update Service from Windows devices, then verifies the removal.'
tags: ['hp', 'security', 'software', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-29
---

## Overview

This automation silently uninstalls HP Wolf Security, HP Wolf Security - Console, and HP Security Update Service from Windows devices. It then checks the device again to confirm that the components are gone. Results are written to the activity details. Use it through the [Remove HP Wolf Security - NinjaOne](/docs/9241f0b5-66dd-450f-8fb3-8dd413442743) solution, or run it manually on a single device.

:::note  
- The automation uninstalls the software as soon as it runs. There is no confirmation prompt.
- It never restarts the device. If a restart is needed, the output shows `REBOOT REQUIRED`.
- It shows as failed if an uninstall returns an error or if any component is still installed afterward.
- It removes every MSI-installed product whose name starts with `HP Wolf` or `HP Security Update Service`. This includes variants such as HP Wolf Pro Security.  
:::

## Requirements

- Windows workstation or Windows server
- Run As: `System`
- PowerShell 5.1

## Sample Run

![Image1](../../../static/img/docs/66395a2a-353a-49ec-ab57-72064da4936e/sample-run-Wolf.webp)

## Custom Fields

The automation does not read or write this custom field. The compound conditions use it to decide when the automation runs.

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50) | `Organization, Location, Device` | `Dropdown` | Set to `Uninstall` to remove HP Wolf Security automatically. Set to `Disable` on a location or device to exclude it. |

## Dependencies

* [Custom Field: cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50)
* [Compound Condition: Uninstall - HP Wolf Security - Workstations](/docs/8268f5fc-98c7-4837-bf80-04ee08d706e2)
* [Compound Condition: Uninstall - HP Wolf Security - Servers](/docs/eca2f8d1-d50f-4595-a3e3-6552f6c3665e)
* [Solution: Remove HP Wolf Security - NinjaOne](/docs/9241f0b5-66dd-450f-8fb3-8dd413442743)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/remove-hp-wolf-security.ps1)

## Output

- Activity Details
- Uninstall logs on the device: `C:\ProgramData\_Automation\Script\Remove-HPWolf\HPWolf_<ProductCode>.log`

The automation creates the log folder if it does not exist. Each component has its own log file.

| Exit Code | Meaning |
| --------- | ------- |
| 0 | All components were removed, or none were installed. |
| 1 | An uninstall failed, or a component is still installed. |

## Changelog

### 2026-12-29

- Initial version of the document