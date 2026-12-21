---
id: '7041c5e0-2aea-4dd7-a657-b8a5ae4caeff'
slug: /7041c5e0-2aea-4dd7-a657-b8a5ae4caeff
title: 'CrowdStrike Uninstaller'
title_meta: 'CrowdStrike Uninstaller'
keywords: ['crowdstrike', 'uninstallation', 'windows', 'ninjaone', 'security', 'file transfer', 'csuninstalltool']
description: 'Copies the CrowdStrike uninstaller CsUninstallTool.exe to C:\ProgramData\_automation\script\Crowdstrike, where the Uninstall CrowdStrike automation runs it.'
tags: ['windows', 'auditing', 'uninstallation', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Overview

This file transfer copies the CrowdStrike uninstaller, `CsUninstallTool.exe`, to the device. [Automation - Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a) runs the uninstaller from this location.

**Path Location:** `C:\ProgramData\_automation\script\Crowdstrike`

The uninstall script doesn't download the uninstaller itself. This file transfer must complete before the script runs:

- In both compound conditions, it must be the first automation, above Uninstall CrowdStrike.
- When you run the uninstallation on demand, run this file transfer first.

:::note
Download the Falcon Windows Sensor Uninstallation Tool (`CsUninstallTool.exe`) from the CrowdStrike Falcon console for the partner's cloud region (US-1, US-2, or EU-1).
:::

## Configuration

| Setting | Value |
| ------- | ----- |
| Name | `CrowdStrike Uninstaller` |
| Description | `This is used to uninstall the Crowdstrike on windows machines.` |
| Operating System | `Windows` |
| Destination folder | `C:\ProgramData\_automation\script\Crowdstrike` |
| File | `CsUninstallTool.exe`, uploaded directly |
| Categories | `ProVal`, `Uninstallation` |

Upload the `.exe` itself. It doesn't need to be zipped, and the **Expand .zip file after transfer** option only appears when the uploaded file is a `.zip`.

:::note
If you upload a `.zip` instead, tick **Expand .zip file after transfer**, and make sure `CsUninstallTool.exe` is at the top level of the archive. NinjaOne keeps the folder structure inside the archive, so an executable inside a subfolder won't be found by the uninstall script. If the option is left unticked, only the `.zip` reaches the device and the uninstall script fails with `File not found`.
:::

After you click **Submit**, NinjaOne scans the file on the **Under review** tab of the Automation Library. The file transfer can only be added to compound conditions, or run on a device, after it moves to the **Automations** tab.

## Sample Run

![Image1](../../../static/img/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff/sample-run.webp)

## Dependencies

- [Automation - Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a)
- [Compound Condition - Uninstall CrowdStrike - Servers](/docs/dc76f6c4-2768-4e21-abe2-eb7e7bc05cb8)
- [Compound Condition - Uninstall CrowdStrike - Workstations](/docs/e18cdba3-96f3-4961-b516-d021752ada6f)
- [Solution - Uninstall CrowdStrike Ninjaone](/docs/96ec2315-d8e2-4793-8db9-8d3f73803945)

## File Transfer Creation

[CrowdStrike Uninstaller](https://github.com/ProVal-Tech/ninjarmm/blob/main/file-transfer/crowdstrike-uninstaller.toml)

## Changelog

### 2026-12-21

- Document related changes only:
  - Added the path location, the configuration settings, and the required position before Uninstall CrowdStrike in both compound conditions.
  - Added a note on using a `.zip` with **Expand .zip file after transfer**.

### 2026-11-04

- Renamed uninstaller file.

### 2026-10-14

- Initial version of the script.
