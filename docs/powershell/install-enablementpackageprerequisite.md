---
id: 'cf943d8c-c772-4f70-886a-299ab2fa4494'
slug: /cf943d8c-c772-4f70-886a-299ab2fa4494
title: 'Install-EnablementPackagePrerequisite'
title_meta: 'Install-EnablementPackagePrerequisite'
keywords: ['windows-11', '24h2', '25h2', 'cumulative-update', 'kb5124010', 'kb5043080', 'enablement-package', 'prerequisite']
description: 'Installs the cumulative update that the Windows 11 25H2 and 26H2 enablement packages need, on Windows 11 version 24H2 and 25H2 devices whose build is too old for them.'
tags: ['update', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-18
---

## What It Does

Gets Windows 11 version 24H2 and 25H2 devices ready for an enablement package upgrade by installing the monthly update the package needs.

The enablement packages only install on devices that already have a recent enough monthly update:

| Device | Upgrade | Needs |
| --- | --- | --- |
| Windows 11 24H2 | To 25H2 with [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36) | Build 26100.5074 or later |
| Windows 11 25H2 | To 26H2 with [Update-Windows11To26H2](/docs/37299bd4-991c-4c27-a8bf-96a86d348896) | Build 26200.9550 or later |

When a device is below that build, the script installs Microsoft's September 2026 update (KB5124010), which meets the requirement for both upgrades. A 24H2 device that gets it can move to 25H2 and then to 26H2 without another update. Devices that already meet the requirement are left unchanged.

Each run ends with one result line that starts with `Success:` or `Failure:`.

## When to Use It

- [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36) or [Update-Windows11To26H2](/docs/37299bd4-991c-4c27-a8bf-96a86d348896) reports that the required update is missing.
- You want to prepare 24H2 and 25H2 devices before you schedule an enablement package upgrade.

## What You Need

- Windows 11 version 24H2 or 25H2: Home, Pro, Enterprise, Education, Enterprise multi-session, or IoT Enterprise
- An Intel or AMD (x64) or Arm64 processor
- At least 20 GB of free space on the system drive
- The script running as SYSTEM or a local administrator through your RMM platform
- Internet access to Microsoft's download servers and ProVal's File Server
- An RMM script timeout of at least an hour. The update is about 4.4 GB and can take a while to install.

Windows 11 LTSC editions, Windows Server, and Windows 11 version 23H2 or earlier are not supported. See [Results by Device](#results-by-device).

## How It Works

1. **Checks the device.** Confirms the Windows version, edition and current build. Devices that already meet the requirement, or don't qualify, stop here with no changes.
2. **Checks for a waiting update.** If a recent enough update is already installed and only waiting for a restart, the script skips the download and goes straight to the restart.
3. **Downloads and verifies the update.** The update comes directly from Microsoft and is checked for tampering before it is installed. Very old 24H2 devices also get an earlier base update that Microsoft requires first.
4. **Installs the update silently.** Users see no installer windows. Windows Update policies don't block the install, and the script doesn't change them.
5. **Restarts the device once.** Signed-in users get a restart warning five minutes in advance. The new build takes effect during this restart.

**You'll know it worked when** the OS build in Settings > System > About is 26100.9550 or later on 24H2, or 26200.9550 or later on 25H2. The device is then ready for its enablement package upgrade.

## Parameters

| Parameter | Default | Type | Description |
| --- | --- | --- | --- |
| `NoReboot` | `False` | Switch | Installs the update without restarting. The update completes on the next restart. |
| `RebootDelaySeconds` | `300` | Int | Seconds to wait before restarting, from 60 to 86400. Ignored when `NoReboot` is used. |

With no parameters, the script updates devices that need it and restarts them after five minutes.

## Results by Device

| Device | Result |
| --- | --- |
| Windows 11 24H2 below build 26100.5074 | Update installed. Returns `Success:`. Ready for [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36) after the restart. |
| Windows 11 24H2 at build 26100.5074 or later | Returns `Success:`. No changes. Ready for [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36). |
| Windows 11 25H2 below build 26200.9550 | Update installed. Returns `Success:`. Ready for [Update-Windows11To26H2](/docs/37299bd4-991c-4c27-a8bf-96a86d348896) after the restart. |
| Windows 11 25H2 at build 26200.9550 or later | Returns `Success:`. No changes. Ready for [Update-Windows11To26H2](/docs/37299bd4-991c-4c27-a8bf-96a86d348896). |
| Windows 11 26H2 or newer | Returns `Success:`. No changes. |
| Windows 11 23H2 or earlier, or Windows 10 | Returns `Failure:`. No changes. These versions need a full feature update instead. |
| Windows 11 LTSC edition or Windows Server | Returns `Failure:`. No changes. Not eligible for the enablement packages. |
| Not enough free space, or the download fails | Returns `Failure:`. No changes. |

Failures stop the script with an error, so your RMM platform reports the run as failed.

## Usage Examples

### Example 1: Install the update and restart

```powershell
.\Install-EnablementPackagePrerequisite.ps1
```

What happens:

- Devices that need the update get it and restart five minutes later.
- Signed-in users see a warning to save their work.
- To cancel a scheduled restart, run `shutdown /a` on the device before the delay ends.

### Example 2: Give users more time before the restart

```powershell
.\Install-EnablementPackagePrerequisite.ps1 -RebootDelaySeconds 900
```

What happens:

- Devices that need the update get it and restart 15 minutes later.

### Example 3: Install without restarting

```powershell
.\Install-EnablementPackagePrerequisite.ps1 -NoReboot
```

What happens:

- The update is installed, and the device keeps its old build until its next restart.
- `NoReboot` only stops this script from restarting the device. A restart from Windows Update, a patch policy, or a user also completes the update.

:::note
If restart timing matters, run the script inside a maintenance window instead of relying on `NoReboot`.
:::

## Troubleshooting

| Problem | Cause | Solution |
| --- | --- | --- |
| Not enough free space | The system drive has less than 20 GB free. | Free up space and run again. |
| The download fails | The device cannot reach Microsoft's download servers. | Allow HTTPS to `catalog.sf.dl.delivery.mp.microsoft.com` and run again. |
| The script times out in the RMM platform | The download and install take longer than the RMM timeout. | Raise the script timeout to an hour or more and run again. The download is reused if it finished. |
| The install fails with `0x800F081E` | The update doesn't apply right now, often because other updates are waiting for a restart. | Restart the device and run again. |
| The install fails with another error | A pending restart or a Windows servicing problem. | Restart and run again. See the logs below. |
| The build hasn't changed after `Success:` | The device has not restarted yet. | Restart the device. |

## Files and Logs

| File | Location |
| --- | --- |
| Script log | `.\Install-EnablementPackagePrerequisite-log.txt` |
| Error log | `.\Install-EnablementPackagePrerequisite-error.txt` |
| Installer log | `C:\ProgramData\_Automation\Script\Install-EnablementPackagePrerequisite\KB5124010-<timestamp>.log` (kept for troubleshooting) |
| Downloaded update | `C:\ProgramData\_Automation\Script\Install-EnablementPackagePrerequisite\` (removed after the install) |

## Changelog

### 2026-12-18

- Initial version of the document
