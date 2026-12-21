---
id: '3d721829-3986-4700-8eb5-5b1f746d460a'
slug: /3d721829-3986-4700-8eb5-5b1f746d460a
title: 'Uninstall CrowdStrike'
title_meta: 'Uninstall CrowdStrike'
keywords: ['crowdstrike', 'uninstallation', 'windows', 'ninjaone', 'security']
description: 'Uninstalls the CrowdStrike Falcon Sensor from a Windows device.'
tags: ['windows', 'auditing', 'uninstallation', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Overview

This script removes the CrowdStrike Falcon Sensor from a Windows device by running the CrowdStrike uninstall tool, `CsUninstallTool.exe`. If tamper protection blocks the first attempt, the script retries with the maintenance token, and then with the uninstall password if no token is set.

## Requirements

The script doesn't download the uninstaller. It runs the [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff) and places the exe file at:

`C:\ProgramData\_automation\script\Crowdstrike\CsUninstallTool.exe`

- In both compound conditions, the file transfer must be listed first and this script second.
- When you run the script on demand, run the file transfer first and wait for it to complete.

:::warning
If `CsUninstallTool.exe` isn't in that folder, the script exits with code `1` and this message:

`File not found. Please check if the NinjaOne file transfer completed successfully.`

Check that the file transfer ran before the script, that it uploads the `.exe`, or a `.zip` with **Expand .zip file after transfer** ticked, and that its destination folder is `C:\ProgramData\_automation\script\Crowdstrike`.
:::

## Sample Run

![Image1](../../../static/img/docs/3d721829-3986-4700-8eb5-5b1f746d460a/sample-run.webp)

## Dependencies

- [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff)
- [Custom Field - cPVAL CS Maintenance Token](/docs/32e82fc8-8550-43ae-bd58-6abe3bfb693a)
- [Custom Field - cPVAL CS Password](/docs/7542dfd2-1e05-4203-8234-a703e70b6748)
- [Solution - Uninstall Crowdstrike Ninjaone](/docs/96ec2315-d8e2-4793-8db9-8d3f73803945)

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `cs_password` | -- | -- | False | -- | `string/text` | CrowdStrike Falcon Sensor uninstall password used as a fallback when the Maintenance Token is not available. |
| `cs_maintenancetoken` | -- | -- | False | -- | `string/text` | CrowdStrike Falcon Sensor Maintenance Token used to uninstall the sensor when the initial uninstallation attempt requires authentication. |

## Custom Fields

| Field Name | Type | Mandatory | Scope | Description |
| ---------- | ---- | --------- | ----- | ----------- |
| `cPVAL CS Maintenance token` | Text | `False` | `Device`, `Location`, `Organization`| Stores the CrowdStrike Falcon Sensor Maintenance Token used for authenticated sensor uninstallation. |
| `cPVAL CS Password` | Text | `false` | `Device`, `Location`, `Organization`| Stores the CrowdStrike Falcon Sensor uninstall password used for authenticated sensor removal. |

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/uninstall-crowdstrike.ps1 )

## Output

- Activity Details  

## Changelog

### 2026-12-21

- Document related changes only:
  - Added the `Requirements` section: the uninstaller location, the required order in the compound conditions, and the `File not found` error.
  - Added the custom fields to Dependencies.

### 2026-10-14

- Initial version of the script.