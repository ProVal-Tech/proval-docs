---
id: '0b67d67a-706f-4106-bcf9-5529133b440e'
slug: /0b67d67a-706f-4106-bcf9-5529133b440e
title: 'Uninstall ConnectWise RMM Agent'
title_meta: 'Uninstall ConnectWise RMM Agent'
keywords: ['connectwise', 'cw-rmm', 'itsplatform', 'agent', 'uninstall', 'migration']
description: 'Uninstalls the ConnectWise RMM agent (ITSPlatform) from Windows devices, removes the services and folders it leaves behind, and confirms the agent is gone.'
tags: ['connectwise', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Overview

The **Uninstall ConnectWise RMM Agent** automation removes the ConnectWise RMM agent from Windows devices. The automation uninstalls it silently, removes the services and folders it leaves behind, and then checks that the agent is gone.

Use it to offboard a device from ConnectWise RMM, for example after moving the device to NinjaOne.

:::warning  
After the agent is removed, the device stops reporting to ConnectWise RMM and can't be managed from there until the agent is installed again.  
:::

:::note  
The automation never restarts the device. If Windows needs a restart to finish the removal, Activity Details says so.  
:::

## Requirements

- Windows desktop or server
- Run As: `System`
- PowerShell 5.1


## What It Removes

1. **The ConnectWise RMM agent.** Every installed ITSPlatform product is uninstalled silently with Windows Installer.
2. **Leftover services.** Any remaining service whose name starts with `ITSPlatform` is stopped and deleted.
3. **Leftover folders.** These folders are deleted if they still exist:
   - `C:\Program Files (x86)\ITSPlatform`
   - `C:\ProgramData\ITSPlatform`

The automation then checks Windows again to confirm the agent is no longer installed.

## Sample Run

`Play Button` > `Run Automation` > `Script`

![SampleRun1](../../../static/img/docs/b97b3d2c-ecc6-42ff-9236-36b14765c9b7/samplerun1.webp)

Search and select `Uninstall ConnectWise RMM Agent`.

![Image1](../../../static/img/docs/0b67d67a-706f-4106-bcf9-5529133b440e/image1.webp)

## Results

| Result | When it happens | Activity Details ends with |
| ------ | --------------- | -------------------------- |
| Success | The agent was removed. | `Success: ITSPlatform was uninstalled from <Computer>.` |
| Success, restart needed | The agent was removed, but Windows needs a restart to finish. | `Success: ITSPlatform was uninstalled from <Computer>. Restart the device to complete the removal.` |
| Success, nothing to do | The agent was not installed. | `Success: ITSPlatform is not installed on <Computer>. Nothing was uninstalled.` |
| Failed | An uninstall failed, or the agent is still listed as installed. The automation shows as failed in NinjaOne. | `Failure: ITSPlatform was not fully removed from <Computer>.` |

## Troubleshooting

| Problem | Solution |
| ------- | -------- |
| The automation failed. | Open the uninstall log named in the `[FAIL]` line. Logs are saved in `C:\ProgramData\_Automation\Script\Uninstall-ITSPlatform`. |
| `[WARNING] ITSPlatform services are still present` | Restart the device, then run the automation again. |
| `[WARNING] Failed to remove folder` | A file in the folder is in use. Restart the device, then run the automation again. |
| `The uninstall string is not an MSI product code` | The agent was not installed with Windows Installer, so the automation can't remove it. Uninstall it manually. |

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/uninstall-connectwise-rmm-agent.ps1)

## Output

- Activity Details
- Uninstall logs in `C:\ProgramData\_Automation\Script\Uninstall-ITSPlatform`

## Changelog

### 2026-12-04

- Initial version of the document
