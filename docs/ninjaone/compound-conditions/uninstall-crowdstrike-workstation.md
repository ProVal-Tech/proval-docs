---
id: 'e18cdba3-96f3-4961-b516-d021752ada6f'
slug: /e18cdba3-96f3-4961-b516-d021752ada6f
title: 'Uninstall CrowdStrike - Workstations'
title_meta: 'Uninstall CrowdStrike - Workstations'
keywords: ['crowdstrike', 'uninstallation', 'windows', 'ninjaone', 'security', 'file transfer']
description: 'Copies the CrowdStrike uninstaller to Windows workstations and then runs Uninstall CrowdStrike, when uninstallation is enabled and CrowdStrike is detected.'
tags: ['windows', 'auditing', 'uninstallation', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-18
---

## Summary

This compound condition removes CrowdStrike from Windows workstations. It triggers when [cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929) is set to `Windows` or `Windows Workstations` and [CrowdStrike Detection](/docs/f4ea23b5-d7ab-4ca3-832a-5b4fe369517a) finds the Falcon Sensor installed.

When it triggers, it runs two automations, in this order:

1. [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff) copies `CsUninstallTool.exe` to `C:\ProgramData\_automation\script\Crowdstrike`.
2. [Automation - Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a) runs the uninstaller from that folder.

## Details

- **Name:** `Uninstall CrowdStrike - Workstations`
- **Description:** `This compound condition is used to trigger the automation to uninstall CrowdStrike if it is detected on the machine.`
- **Recommended Agent Policies:** `Windows Workstation Policy`

## Automations

| Order | Automation | Type |
| ----- | ---------- | ---- |
| 1 | CrowdStrike Uninstaller | File transfer (Windows) |
| 2 | Uninstall CrowdStrike | PowerShell (Windows) |

NinjaOne runs the automations from top to bottom, as listed on the compound condition's **Automations** tab.

:::warning
The file transfer must be listed first. The uninstall script doesn't download the uninstaller. Without the file transfer above it, the script fails with `File not found. Please check if the NinjaOne file transfer completed successfully.`

If only Uninstall CrowdStrike is listed, click **Add automation**, add **CrowdStrike Uninstaller**, and drag it above Uninstall CrowdStrike.
:::

## Dependencies

- [Custom Field - cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929)
- [Automation - CrowdStrike Detection](/docs/f4ea23b5-d7ab-4ca3-832a-5b4fe369517a)
- [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff)
- [Automation - Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a)
- [Solution - Uninstall CrowdStrike](/docs/96ec2315-d8e2-4793-8db9-8d3f73803945)

## Compound Condition Creation

- [Compound Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/compound-conditions/uninstall-crowdstrike-workstations.toml)

## Changelog

### 2026-12-18

- Documented the trigger criteria and the two automations, with the file transfer first.
- Added all dependencies.

### 2026-10-14

- Initial version of the script.
