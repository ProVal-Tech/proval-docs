---
id: 'c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a'
slug: /c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a
title: 'Dell Command | Update - Install and Run Command'
title_meta: 'Dell Command | Update - Install and Run Command'
keywords: ['dell', 'dell-command-update', 'dcu', 'dcu-cli', 'bios', 'firmware', 'driver', 'winget', 'install', 'update']
description: 'Installs or upgrades Dell Command | Update on Dell Windows workstations and runs the Dell Command | Update command entered in the Argument parameter, using the Initialize-DellCommandUpdate script.'
tags: ['application', 'installation', 'software', 'update', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-02
---

## Summary

The **Dell Command | Update - Install and Run Command** task installs Dell Command | Update on Dell workstations running Windows 10 or Windows 11, or upgrades it when a newer version is available. It then runs the Dell Command | Update command entered in `Argument`, such as a scan for updates or the installation of BIOS, firmware, and driver updates. It runs the [Initialize-DellCommandUpdate](/docs/aa963f3d-f149-4bfa-8fdc-30f12c21ce7f) script.

### How it works

1. **Download and verify the script.** The task downloads the current script from ProVal's file server and checks its code signature. If the signature isn't valid, the task stops without changing anything.
2. **Install or upgrade Dell Command | Update.** On a Dell workstation running Windows 10 or Windows 11, the script installs Dell Command | Update from Winget when it's missing, or upgrades it when a newer version is published. A new installation uses the Universal edition, or the classic edition when the Universal edition can't be installed. On any other device, the task fails without changing anything.
3. **Get the device ready.** For every command except `/help` and `/version`, the script waits up to 10 minutes for a BIOS, firmware, or driver update that's already running. If it's still running after 10 minutes, the task stops without interrupting it. The script then closes other Dell Command | Update sessions, including open Dell Command | Update windows, and starts the Dell Client Management Service if it's stopped.
4. **Run the command.** `/applyUpdates` and `/driverInstall` run with `-reboot=disable` added when `Argument` doesn't set `-reboot`. When Dell Command | Update reports that it's busy, the command is retried up to three times. After updates or drivers are installed, a new scan lists any updates that are still pending.
5. **Report the result.** The script's log appears in the task output. The task fails when the command fails or the script logs an error. An update that needs a restart is reported as a warning, not a failure.

**Requirements:** PowerShell 5.1, a Dell workstation running Windows 10 or Windows 11, and internet access to ProVal's file server, the PowerShell Gallery, `api.github.com`, and the Winget and Dell download servers.

## Sample Run

**Scan for updates:** leave `Argument` at its default, `/scan`. Lists the updates the device needs without installing anything.

![Image1](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image1.webp)

**Install BIOS, firmware, and driver updates:** set `Argument` to `/applyUpdates -updateType=bios,firmware,driver -autoSuspendBitLocker=enable -silent`. Installs those updates without restarting the device, and suspends BitLocker while the BIOS update installs.

![Image2](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image2.webp)

**Install driver updates during a call:** set `Argument` to `/applyUpdates -updateType=driver -forceUpdate=enable -silent`. Installs driver updates even while the user is in a conference call.

![Image3](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image3.webp)

**Install base drivers on a new installation:** set `Argument` to `/driverInstall -silent`. Installs every base driver for the model on a freshly installed operating system, without restarting the device.

![Image4](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image4.webp)

**Turn off the Dell Command | Update schedule:** set `Argument` to `/configure -scheduleManual -silent`. Turns off Dell Command | Update's own automatic updates, so updates run only when this task runs.

![Image5](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image5.webp)

## Dependencies

- [PowerShell: Initialize-DellCommandUpdate](/docs/aa963f3d-f149-4bfa-8fdc-30f12c21ce7f)
- [PowerShell: Invoke-WingetProcessor](/docs/8496c2e9-0e52-4961-a1f1-4a95296e8cf7)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)

## User Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `Argument` | `/applyUpdates -updateType=driver -silent` | A Dell Command \| Update command and its options. See Dell's [CLI reference](https://www.dell.com/support/manuals/en-us/command-update/dcu_rg/dell-command-%7C-update-cli-commands?guid=guid-92619086-5f7c-4a05-bce2-0d560c15e8ed&lang=en-us). | False | `/scan` | Text String | The Dell Command \| Update command to run, with its options. When it's cleared, the task runs `/scan -silent`. |

### Common commands

| Command | What it does |
| ------- | ------------ |
| `/scan` | Lists the updates the device needs. Nothing is installed. |
| `/applyUpdates` | Installs the available updates. Add the options below to limit which updates are installed. |
| `/driverInstall` | Installs every base driver for the model on a freshly installed operating system. |
| `/configure` | Changes Dell Command \| Update settings, such as its update schedule or notifications. |
| `/version` | Shows the installed Dell Command \| Update version. |
| `/help` | Lists every command and option the installed version supports. |

### Common options

| Option | What it does |
| ------ | ------------ |
| `-silent` | Hides Dell Command \| Update's progress messages, so the task output shows only the results. |
| `-updateType` | Limits the updates to these types, separated by commas: `bios`, `firmware`, `driver`, `application`, `utility`, `others`. |
| `-updateSeverity` | Limits the updates to these severities, separated by commas: `security`, `critical`, `recommended`, `optional`. |
| `-autoSuspendBitLocker=enable` | Suspends BitLocker while a BIOS update installs. |
| `-reboot=enable` | Restarts the device as soon as an installed update needs it. |
| `-forceUpdate=enable` | Installs updates even while the user is in a conference call. |

:::note

- `/applyUpdates` and `/driverInstall` run with `-reboot=disable` unless `Argument` sets `-reboot`. Restart the device later to finish updates that need it.
- `/help` and `/version` only show information. They don't wait for other updates or close Dell Command | Update windows.
- Type a single quote twice when the value contains one.
- An option whose value is in double quotes, such as `-proxyPort=""`, may not reach Dell Command | Update exactly as typed. Check the task output after using one.
- The task output explains each Dell Command | Update exit code. The full list is in Dell's [exit code reference](https://www.dell.com/support/manuals/en-aw/command-update/dcu_rg/command-line-interface-error-codes?guid=guid-fbb96b06-4603-423a-baec-cbf5963d8948&lang=en-us).

:::

:::warning

- ProVal does not recommend updating the BIOS remotely. BIOS updates are installed at the MSP's own risk, and ProVal is not responsible for devices that fail after a remote BIOS update.
- Every command except `/help` and `/version` closes any Dell Command | Update window a user has open on the device.
- `-reboot=enable` restarts the device without warning the user.
- `-forceUpdate=enable` can interrupt a call the user is in, for example when an audio, video, or network driver is updated.

:::

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

:::note

Already have this task as `Dell Command Update - Install + Command Handler`? Rename it, replace its description, and replace the script in Row 1 with the current one. The `Argument` parameter and the Script Log row stay the same.

:::

### Description

- **Name:** `Dell Command | Update - Install and Run Command`
- **Description:**

```PlainText
Installs or upgrades Dell Command | Update on Dell Windows 10 and Windows 11 workstations, then runs the Dell Command | Update command entered in Argument. It waits up to 10 minutes for a BIOS, firmware, or driver update already in progress, closes open Dell Command | Update windows, and adds -reboot=disable to /applyUpdates and /driverInstall when Argument doesn't set -reboot.
Argument: the Dell Command | Update command and options to run, for example /applyUpdates -updateType=driver -silent. Default is /scan. When it's cleared, /scan -silent runs.
```

- **Category:** `Application`

![Image6](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image6.webp)

### Parameters

#### Argument

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Argument` | `False` | `Text String` | `/scan` |

![Image7](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image7.webp)

### Completed Parameters Section

![Image8](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image8.webp)

:::note

Name the parameter exactly as shown. The script reads it by this name.

:::

### Script Editor

#### Row 1 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `3600`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/dell-command-update-install-and-run-command/script.ps1)

![Image9](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image9.webp)

#### Row 2 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

![Image10](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image10.webp)

## Completed Task

![Image11](../../../static/img/docs/c5bc1518-dce5-4f6e-93c0-d37aec8f7e7a/image11.webp)

## Output

- Script Log
- Log files on the endpoint:
  - `C:\ProgramData\_Automation\Script\Initialize-DellCommandUpdate\Initialize-DellCommandUpdate-log.txt`
  - `C:\ProgramData\_Automation\Script\Initialize-DellCommandUpdate\Initialize-DellCommandUpdate-error.txt`
- `C:\ProgramData\_Automation\Script\Initialize-DellCommandUpdate\Initialize-DellCommandUpdate.json`, which keeps the latest published Dell Command | Update version for 24 hours

## Changelog

### 2026-12-02

- Renamed the task from `Dell Command Update - Install + Command Handler` to `Dell Command | Update - Install and Run Command`.
- The task now runs the [Initialize-DellCommandUpdate](/docs/aa963f3d-f149-4bfa-8fdc-30f12c21ce7f) script. Before running a command, it waits for a BIOS, firmware, or driver update already in progress, closes other Dell Command | Update sessions, and makes sure the Dell Client Management Service is running.
- `/applyUpdates` and `/driverInstall` run with `-reboot=disable` when `Argument` doesn't set `-reboot`.
- The task retries the command when Dell Command | Update is busy, and fails when the command fails.
- Corrected the description of `-forceUpdate=enable`, which installs updates during a conference call.
- Rewrote the document on the current template with new screenshots.

### 2025-04-10

- Initial version of the document

### 2025-03-12

- Updated the solution document to show more examples and fixed the powershell issue that caused during the migration from IT Glue to our content portal.
