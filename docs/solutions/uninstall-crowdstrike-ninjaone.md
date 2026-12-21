---
id: '96ec2315-d8e2-4793-8db9-8d3f73803945'
slug: /96ec2315-d8e2-4793-8db9-8d3f73803945
title: 'Uninstall CrowdStrike'
title_meta: 'Uninstall CrowdStrike'
keywords: ['crowdstrike', 'uninstallation', 'windows', 'ninjaone', 'security', 'file transfer', 'csuninstalltool']
description: 'Detects and uninstalls the CrowdStrike Falcon Sensor from Windows servers and workstations in NinjaOne, using a file transfer, automation scripts, compound conditions, and custom fields.'
tags: ['windows', 'auditing', 'uninstallation', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Purpose

This solution detects and uninstalls the CrowdStrike Falcon Sensor from Windows servers and workstations managed through NinjaOne. It uses a file transfer, automation scripts, compound conditions, and custom fields to find devices that have CrowdStrike installed and remove it.

If CrowdStrike tamper protection is enabled, the uninstallation needs the device's maintenance token or the uninstall password. If tamper protection is disabled, CrowdStrike is uninstalled without them.

## How It Works

1. The [cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929) custom field turns uninstallation on for an organization, location, or device.
2. The compound condition for the device type checks that the custom field is enabled and that the [CrowdStrike Detection](/docs/f4ea23b5-d7ab-4ca3-832a-5b4fe369517a) automation finds the Falcon Sensor installed.
3. When the condition triggers, it runs two automations in this order:
    1. [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff) copies `CsUninstallTool.exe` to `C:\ProgramData\_automation\script\Crowdstrike`.
    2. [Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a) runs `CsUninstallTool.exe` from that folder. It uses the maintenance token or password from the custom fields if tamper protection requires them.

:::warning  
The uninstall script doesn't download the uninstaller. It only uses the copy the file transfer puts in `C:\ProgramData\_automation\script\Crowdstrike`. If the file transfer is missing from the compound condition, or is listed after the uninstall script, the uninstallation fails with `File not found. Please check if the NinjaOne file transfer completed successfully.`
:::

## Associated Content

### Compound Conditions

| Content | Type | Function |
| ------- | ---- | -------- |
| [Uninstall CrowdStrike - Servers](/docs/dc76f6c4-2768-4e21-abe2-eb7e7bc05cb8) | Compound Condition | Runs the file transfer and then the uninstall script on Windows servers where uninstallation is enabled and CrowdStrike is detected. |
| [Uninstall CrowdStrike - Workstations](/docs/e18cdba3-96f3-4961-b516-d021752ada6f) | Compound Condition | Runs the file transfer and then the uninstall script on Windows workstations where uninstallation is enabled and CrowdStrike is detected. |

### Automations

| Content | Type | Function |
| ------- | ---- | -------- |
| [CrowdStrike Detection](/docs/f4ea23b5-d7ab-4ca3-832a-5b4fe369517a) | Automation | Checks whether the CrowdStrike Falcon Sensor is installed, using its Windows service or installation folder. |
| [Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a) | Automation | Runs `CsUninstallTool.exe` from `C:\ProgramData\_automation\script\Crowdstrike` to remove the Falcon Sensor. |

### File Transfer

| Content | Type | Function |
| ------- | ---- | -------- |
| [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff) | File Transfer | Copies `CsUninstallTool.exe` to `C:\ProgramData\_automation\script\Crowdstrike` on the device. It must be the first automation in both compound conditions, above Uninstall CrowdStrike. |

### Custom Fields

| Content | Type | Function |
| ------- | ---- | -------- |
| [cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929) | Custom Field | Turns uninstallation on. Options: `Disabled`, `Windows Workstations`, `Windows Servers`, `Windows`. |
| [cPVAL CS Maintenance Token](/docs/32e82fc8-8550-43ae-bd58-6abe3bfb693a) | Custom Field | Stores the CrowdStrike maintenance token, needed when tamper protection is enabled. |
| [cPVAL CS Password](/docs/7542dfd2-1e05-4203-8234-a703e70b6748) | Custom Field | Stores the CrowdStrike uninstall password, used when no maintenance token is available. |

## Implementation

### Step 1: Create the Custom Fields

Create the following custom fields:

* [cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929)
* [cPVAL CS Maintenance Token](/docs/32e82fc8-8550-43ae-bd58-6abe3bfb693a)
* [cPVAL CS Password](/docs/7542dfd2-1e05-4203-8234-a703e70b6748)

### Step 2: Import the Automation Scripts

Import the following automation scripts:

* [CrowdStrike Detection](/docs/f4ea23b5-d7ab-4ca3-832a-5b4fe369517a)
* [Uninstall CrowdStrike](/docs/3d721829-3986-4700-8eb5-5b1f746d460a)

### Step 3: Create the File Transfer

Create [File Transfer - CrowdStrike Uninstaller](/docs/7041c5e0-2aea-4dd7-a657-b8a5ae4caeff) with these settings:

| Setting | Value |
| ------- | ----- |
| Name | `CrowdStrike Uninstaller` |
| Operating System | `Windows` |
| Destination folder | `C:\ProgramData\_automation\script\Crowdstrike` |
| File | `CsUninstallTool.exe`, uploaded directly |
| Categories | `ProVal`, `Uninstallation` |

Download `CsUninstallTool.exe` (Falcon Windows Sensor Uninstallation Tool) from the CrowdStrike Falcon console for the partner's cloud region (US-1, US-2, or EU-1). Upload the `.exe` itself. It doesn't need to be zipped.

:::note
If you upload a `.zip` instead, enable **Expand .zip file after transfer** checkbox, and make sure `CsUninstallTool.exe` is at the top level of the archive. NinjaOne keeps the folder structure inside the archive, so an executable inside a subfolder won't be found by the uninstall script.
:::

After you click **Submit**, NinjaOne scans the file on the **Under review** tab of the Automation Library. The file transfer can only be added to the compound conditions after it moves to the **Automations** tab.

### Step 4: Create the Compound Conditions

Create the following compound conditions:

* [Uninstall CrowdStrike - Servers](/docs/dc76f6c4-2768-4e21-abe2-eb7e7bc05cb8)
* [Uninstall CrowdStrike - Workstations](/docs/e18cdba3-96f3-4961-b516-d021752ada6f)

Open the **Automations** tab of each compound condition and confirm it lists these two automations, in this order:

| Order | Automation | Type |
| ----- | ---------- | ---- |
| 1 | CrowdStrike Uninstaller | File transfer (Windows) |
| 2 | Uninstall CrowdStrike | PowerShell (Windows) |

NinjaOne runs the automations from top to bottom. If either compound condition lists only Uninstall CrowdStrike, click **Add automation**, add **CrowdStrike Uninstaller**, and drag it above Uninstall CrowdStrike.

### Step 5: Turn On Uninstallation

1. If tamper protection is enabled, set [cPVAL CS Maintenance Token](/docs/32e82fc8-8550-43ae-bd58-6abe3bfb693a), or [cPVAL CS Password](/docs/7542dfd2-1e05-4203-8234-a703e70b6748), at the organization, location, or device level.
2. Set [cPVAL Uninstall CrowdStrike](/docs/206d81f3-e3d9-457c-85aa-83fc6e95f929) at the organization, location, or device level:
    - `Windows Workstations` to uninstall from workstations only.
    - `Windows Servers` to uninstall from servers only.
    - `Windows` to uninstall from both.
    - `Disabled`, or leave it empty, to keep CrowdStrike installed.

:::note
**Updating from the October 2026 version of this solution:**

The file transfer was originally named `CrowdStrike`. In environments set up before 2026-11-04, check that:

- The file transfer uploads `CsUninstallTool.exe`. If it uploads a `.zip`, **Expand .zip file after transfer** must be ticked.
- Both compound conditions list the file transfer first and Uninstall CrowdStrike second, as described in Step 4.
:::

## FAQ

**Q: Does the solution support both servers and workstations?**

A: Yes. There is a separate compound condition for each. The value of `cPVAL Uninstall CrowdStrike` decides which of them run.

**Q: What happens if CrowdStrike isn't installed on a device?**

A: Nothing. The compound condition only triggers when CrowdStrike Detection finds the Falcon Sensor installed.

**Q: Are credentials needed to uninstall CrowdStrike?**

A: Only if tamper protection is enabled. The script first tries to uninstall without credentials. If CrowdStrike asks for authentication, it uses the maintenance token, and if no token is set, the uninstall password. If tamper protection is disabled, no credentials are needed.

**Q: Should the file transfer use the `.exe` or a `.zip`?**

A: Use the `.exe`. The uninstall script looks for `CsUninstallTool.exe` in `C:\ProgramData\_automation\script\Crowdstrike`, and uploading the executable puts it there with no extra settings. A `.zip` also works, but only if **Expand .zip file after transfer** is ticked and the executable is at the top level of the archive.

**Q: The uninstall fails with "File not found. Please check if the NinjaOne file transfer completed successfully." What should I check?**

A: The uninstaller wasn't in `C:\ProgramData\_automation\script\Crowdstrike` when the script ran. Check these in order:

1. Both compound conditions list **CrowdStrike Uninstaller** first and **Uninstall CrowdStrike** second.
2. The file transfer's destination folder is exactly `C:\ProgramData\_automation\script\Crowdstrike`.
3. The file transfer uploads `CsUninstallTool.exe`, or a `.zip` with **Expand .zip file after transfer** ticked.
4. The device's **Activities** show the file transfer completing. A failed transfer logs the reason there.

**Q: Can I run the uninstallation on demand?**

A: Yes. On the device, run these two automations in order:

1. **CrowdStrike Uninstaller** (File transfer). Wait for it to complete in the device's **Activities**.
2. **Uninstall CrowdStrike** (PowerShell). If tamper protection is enabled, enter `cs_maintenancetoken` or `cs_password`, unless the custom fields already hold them.

## Changelog

### 2026-12-21

- Document related changes only:
    - Added a `How It Works` section and the required order of automation in both compound conditions.
    - Added the file transfer settings, and a note on using a `.zip` with **Expand .zip file after transfer**.
    - Added Step 5 to turn on uninstallation, and a note for environments set up before 2026-11-04.
    - Added FAQs on `.exe` versus `.zip` and on the "File not found" error.
    - Fixed the `cPVAL Uninstall CrowdStrike` link and the Uninstall CrowdStrike - Workstations name in Associated Content.

### 2026-11-04

- Renamed file transfer to `CrowdStrike Uninstaller`.

### 2026-10-14

- Initial version of the document.
