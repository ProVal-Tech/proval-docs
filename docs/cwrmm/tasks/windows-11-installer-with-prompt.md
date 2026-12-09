---
id: '81d84d04-7fe5-40b1-92d6-2ae994a15af4'
slug: /81d84d04-7fe5-40b1-92d6-2ae994a15af4
title: 'Windows 11 Installer With Prompt'
title_meta: 'Windows 11 Installer With Prompt'
keywords: ['windows-11', '24h2', 'windows-10', 'in-place-upgrade', 'feature-update', 'prompt', 'omniprompt', 'bitlocker']
description: 'Upgrades Windows 10 and older Windows 11 workstations to Windows 11 24H2 after prompting the user to postpone or schedule the upgrade. ConnectWise RMM implementation of the Invoke-Windows11InstallerWithPrompt script.'
tags: ['upgrade', 'windows', 'notifications']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

The **Windows 11 Installer With Prompt** task upgrades Windows 10 workstations, and Windows 11 workstations older than 24H2, to Windows 11 24H2. It asks the logged-in user to postpone or schedule the upgrade, upgrades the device at the chosen time, and confirms the result after the restart. Apps, files and settings stay in place.

It works by running the [Invoke-Windows11InstallerWithPrompt](/docs/b2f20f90-99f9-4bb1-ac7a-a3939f73ccec) script. Every setting comes from the task parameters, so the task reads no custom fields. The default values of the parameters are the defaults of the script, so they're visible when the task runs.

The task is the way to bring older devices into the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution. Once a device runs 24H2, the solution can move it on to 25H2 and 26H2.

### How it works

1. **Check the device.** Hardware compatibility, disk space and BitLocker are checked before the first prompt. A device that fails a check is never prompted and is reported as a failure. A device already on 24H2 or later is reported as a success and left unchanged.
2. **Prompt the user.** The first prompt is shown while the task runs. The user can postpone it `MaxPostpone` times, then picks the upgrade time on the final prompt. Scheduled tasks on the device show the later prompts.
3. **Upgrade.** A scheduled task starts the upgrade at the chosen time. BitLocker is suspended for the upgrade, and a laptop must be on power. The upgrade takes an hour or more and restarts the device, sometimes more than once.
4. **Confirm.** After the restart, a scheduled task checks the new version and shows the completion prompt. All the scheduled tasks are removed when the cycle ends, whatever the result.

**Requirements:** Windows 10, or Windows 11 earlier than 24H2, workstation editions only. The device must meet the Windows 11 hardware requirements and have 24 GB free on the system drive by default. Internet access is needed to download the prompt tools, the upgrade tool and the Windows 11 image.

:::note

The first prompt is shown while the task runs, so the PowerShell row needs at least 60 minutes. The upgrade itself always runs from a scheduled task, so it never hits the task's time limit.

:::

:::warning

Run the [Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff) task first, and run this task only on devices where [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) is `Yes`. The script checks the hardware again, but a device that fails is reported as a failure.

:::

## Sample Run

Run the task on the devices to upgrade. The prompts follow the parameters of the run that started them.

### Standard Upgrade

Leave every parameter at its default value. The user gets five prompts four hours apart that can be postponed, then the final prompt where they pick the upgrade time.

![Image1](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image1.webp)

### Business Hours Only

Turn on `SkipWeekends` and set `SuppressPopupTimeWindows` to `1800-0900`. No prompts are shown on weekends or between 18:00 and 09:00. A time the user picks is still kept, even outside those hours.

![Image2](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image2.webp)

### Upgrade Without Prompting

Turn on `WithoutPrompt`. Every prompt is skipped, and the upgrade starts from a scheduled task one minute later. Use it on devices nobody uses, or when the user has agreed to the upgrade.

![Image3](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image3.webp)

### Restart the Prompts With New Settings

Turn on `Force`, and set the other parameters to the new values. The prompt cycle in progress is cleared, and a new one starts from the first prompt.

![Image4](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image4.webp)

## Dependencies

- [PowerShell: Invoke-Windows11InstallerWithPrompt](/docs/b2f20f90-99f9-4bb1-ac7a-a3939f73ccec)
- [Application: OmniPrompt](/docs/8ead1ffd-dade-4e17-9958-3313da9a7aa8)
- [Application: SilentLauncher](/docs/b0b9f423-eee3-4148-b8a0-e99400c45698)
- [Application: windows-upgrader](/docs/8c083d5d-a464-4937-91ef-980a062b26fd)
- [Task: Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## User Parameters

A parameter left empty uses the default of Invoke-Windows11InstallerWithPrompt. A flag passes the switch of the same name when it's turned on.

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `MaxPostpone` | `3` | 0 to 50 | False | `5` | Number Value | Postponements before the final prompt, where the user picks the upgrade time. |
| `IntervalMinutes` | `120` | 10 to 1440 | False | `240` | Number Value | Minutes between prompts. Also the wait before any retry. |
| `RegularPromptTimeout` | `300` | 60 to 86400 | False | `600` | Number Value | Seconds before an ignored prompt closes and counts as missed. Also used for the completion prompt. |
| `FinalPromptTimeout` | `600` | 60 to 86400 | False | `900` | Number Value | Seconds before the final prompt and the missed upgrade prompt close. |
| `DelayAfterFinalPrompt` | `900` | 0 to 86400 | False | `600` | Number Value | Seconds before the upgrade starts after an ignored final prompt. |
| `SuppressPopupTimeWindows` | `1800-0900` | `HHmm-HHmm` in 24-hour time | False |  | Text String | Time window in which no prompts are shown. Empty shows prompts at any time. |
| `SkipWeekends` | `True` | `True`, `False` | False | `False` | Flag | Hides prompts on Saturdays and Sundays. |
| `IfNotLoggedIn` | `True` | `True`, `False` | False | `False` | Flag | Upgrades without a prompt when no user is logged in. |
| `MaxMissedPromptsBeforeForce` | `3` | 0 to 100 | False | `0` | Number Value | Upgrades without a prompt after this many missed prompts in a row on a locked device. `0` turns this off. |
| `UpgradeDuringSuppress` | `True` | `True`, `False` | False | `False` | Flag | Lets the upgrades from `IfNotLoggedIn` and `MaxMissedPromptsBeforeForce` run inside the suppress window and on weekends. |
| `Force` | `True` | `True`, `False` | False | `False` | Flag | Clears a prompt cycle in progress and starts a new one with the parameters of this run. Refused while an upgrade is running. |
| `WithoutPrompt` | `True` | `True`, `False` | False | `False` | Flag | Skips every prompt and starts the upgrade from a scheduled task one minute later, cancelling any cycle in progress. |
| `Icon` | `https://example.com/logo.png` | URL, local path or UNC path to an image | False |  | Text String | Icon in the title bar of the prompts. |
| `HeaderImage` | `https://example.com/banner.png` | URL, local path or UNC path to an image | False |  | Text String | Header image at the top of the prompts. |
| `Title` | `IT Department - Windows 11 Upgrade` | Any text | False |  | Text String | Title of the regular, final and missed upgrade prompts. Empty uses the built-in title. |
| `RegularPromptMessage` | `IT will upgrade ComputerName to Windows 11 24H2.\nYou have PromptsLeft reminder(s) left.` | Any text, with `\n` and live values | False |  | Text String | Message of the prompts the user can postpone. Empty uses the built-in message. |
| `FinalPromptMessage` | `Pick a time for the Windows 11 upgrade.` | Any text, with `\n` and live values | False |  | Text String | Message of the final prompt, where the user picks the upgrade time. Empty uses the built-in message. |
| `MissedUpgradePromptMessage` | `The upgrade did not start at the chosen time. Pick a new time.` | Any text, with `\n` and live values | False |  | Text String | Message of the prompt that asks for a new time after a missed upgrade. Empty uses the built-in message. |
| `ReminderPromptTitle` | `Windows 11 Upgrade in 10 Minutes` | Any text | False |  | Text String | Title of the 10-minute warning. Empty uses the built-in title. |
| `ReminderPromptMessage` | `Save your work. The upgrade starts in MinutesUntilUpgrade minutes.` | Any text, with `\n` and live values | False |  | Text String | Message of the 10-minute warning. Empty uses the built-in message. |
| `CompletionPromptTitle` | `Windows 11 Upgrade Complete` | Any text | False |  | Text String | Title of the completion confirmation. Empty uses the built-in title. |
| `CompletionPromptMessage` | `Your computer now runs Windows 11 24H2.` | Any text, with `\n` and live values | False |  | Text String | Message of the completion confirmation. Empty uses the built-in message. |
| `PromptDisplayRetryCount` | `2` | 0 to 5 | False | `1` | Number Value | Extra attempts when a prompt fails to appear. `0` gives it a single attempt. |
| `PromptDisplayRetryDelay` | `60` | 0 to 600 | False | `30` | Number Value | Seconds between attempts to display a prompt. |
| `ShowProgressPrompt` | `True` | `True`, `False` | False | `False` | Flag | Shows a notice on the desktop while the upgrade runs. |
| `ProgressPromptInterval` | `15` | 0 to 1440 | False | `10` | Number Value | Minutes between in-progress notices. `0` turns them off. Ignored with `KeepProgressPromptVisible`. |
| `ProgressPromptTimeout` | `120` | 30 to 86400 | False | `300` | Number Value | Seconds each in-progress notice stays on screen. Ignored with `KeepProgressPromptVisible`. |
| `KeepProgressPromptVisible` | `True` | `True`, `False` | False | `False` | Flag | Keeps the in-progress notice on screen for the whole upgrade, and brings it back if it is closed. |
| `ProgressPromptTitle` | `Windows 11 Upgrade in Progress` | Any text | False |  | Text String | Title of the in-progress notice. Empty uses the built-in title. |
| `ProgressPromptMessage` | `Your computer is upgrading. Keep it plugged in.` | Any text, with `\n` and live values | False |  | Text String | Message of the in-progress notice. Empty uses the built-in message. |
| `Theme` | `Light` | `Dark`, `Light` | False | `Dark` | Dropdown | Color theme of the prompts. |
| `Uri` | `https://example.com/Win11_24H2.iso` | `https://` link to an ISO or ZIP file | False |  | Text String | Installs your own Windows 11 24H2 image instead of the image hosted by ProVal. Empty uses the ProVal image. ProVal is not responsible for any issue caused by a custom image. |
| `MinimumFreeSpaceGB` | `40` | 1 to 1024 | False | `24` | Number Value | Free space required on the system drive, in GB. |
| `MinimumReservedPartitionFreeMB` | `20` | 1 to 1024 | False | `15` | Number Value | Free space required on the system reserved partition, in MB. |
| `SkipBitLockerSafetyCheck` | `True` | `True`, `False` | False | `False` | Flag | Continues when BitLocker lacks the recommended protectors or can't be suspended. |
| `MaxACPowerRetries` | `5` | 0 to 10 | False | `3` | Number Value | Times the upgrade waits for a laptop to be connected to power before the cycle ends as a failure. |
| `MaxMissedScheduledUpgrades` | `1` | 0 to 10 | False | `3` | Number Value | Missed or unanswered upgrade times allowed before the cycle ends as a failure. `0` ends it at the first missed time. |

Text values reach the script inside single quotes, so type a single quote twice, for example `Don''t`. The messages accept `\n` for a line break and the live values listed in the [Invoke-Windows11InstallerWithPrompt](/docs/b2f20f90-99f9-4bb1-ac7a-a3939f73ccec#insert-live-values) document, which also shows the built-in messages.

:::warning

`Uri` replaces the Windows 11 24H2 image hosted by ProVal with your own file. ProVal is not responsible for any issue caused by a custom ISO or ZIP file.

`SkipBitLockerSafetyCheck` lets the upgrade continue when BitLocker can't be suspended safely, which can leave the device at a recovery screen. Use it only on tested devices.

:::

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

### Description

- **Name:** `Windows 11 Installer With Prompt`
- **Description:**

```PlainText
Upgrades Windows 10 and older Windows 11 workstations to Windows 11 24H2 with Invoke-Windows11InstallerWithPrompt. The user can postpone the upgrade, then picks the upgrade time. Devices that fail the hardware, disk space or BitLocker checks are never prompted. Every setting comes from the task parameters, whose default values are the defaults of the script.

https://content.provaltech.com/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4
```

- **Category:** `Patching`
- **Script Isolation Mode:** `Inactive`

![Image5](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image5.webp)

### Parameters

Add the parameters in this order. Leave **Required Field** off for all of them, and set the default values shown.

#### MaxPostpone

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxPostpone` | `False` | `Number Value` | `5` |

![Image6](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image6.webp)

#### IntervalMinutes

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `IntervalMinutes` | `False` | `Number Value` | `240` |

![Image7](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image7.webp)

#### RegularPromptTimeout

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RegularPromptTimeout` | `False` | `Number Value` | `600` |

![Image8](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image8.webp)

#### FinalPromptTimeout

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `FinalPromptTimeout` | `False` | `Number Value` | `900` |

![Image9](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image9.webp)

#### DelayAfterFinalPrompt

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `DelayAfterFinalPrompt` | `False` | `Number Value` | `600` |

![Image10](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image10.webp)

#### SuppressPopupTimeWindows

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `SuppressPopupTimeWindows` | `False` | `Text String` |  |

![Image11](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image11.webp)

#### SkipWeekends

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `SkipWeekends` | `False` | `Flag` | `False` |

![Image12](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image12.webp)

#### IfNotLoggedIn

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `IfNotLoggedIn` | `False` | `Flag` | `False` |

![Image13](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image13.webp)

#### MaxMissedPromptsBeforeForce

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxMissedPromptsBeforeForce` | `False` | `Number Value` | `0` |

![Image14](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image14.webp)

#### UpgradeDuringSuppress

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `UpgradeDuringSuppress` | `False` | `Flag` | `False` |

![Image15](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image15.webp)

#### Force

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Force` | `False` | `Flag` | `False` |

![Image16](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image16.webp)

#### WithoutPrompt

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `WithoutPrompt` | `False` | `Flag` | `False` |

![Image17](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image17.webp)

#### Icon

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Icon` | `False` | `Text String` |  |

![Image18](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image18.webp)

#### HeaderImage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `HeaderImage` | `False` | `Text String` |  |

![Image19](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image19.webp)

#### Title

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Title` | `False` | `Text String` |  |

![Image20](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image20.webp)

#### RegularPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RegularPromptMessage` | `False` | `Text String` |  |

![Image21](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image21.webp)

#### FinalPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `FinalPromptMessage` | `False` | `Text String` |  |

![Image22](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image22.webp)

#### MissedUpgradePromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MissedUpgradePromptMessage` | `False` | `Text String` |  |

![Image23](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image23.webp)

#### ReminderPromptTitle

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ReminderPromptTitle` | `False` | `Text String` |  |

![Image24](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image24.webp)

#### ReminderPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ReminderPromptMessage` | `False` | `Text String` |  |

![Image25](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image25.webp)

#### CompletionPromptTitle

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `CompletionPromptTitle` | `False` | `Text String` |  |

![Image26](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image26.webp)

#### CompletionPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `CompletionPromptMessage` | `False` | `Text String` |  |

![Image27](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image27.webp)

#### PromptDisplayRetryCount

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `PromptDisplayRetryCount` | `False` | `Number Value` | `1` |

![Image28](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image28.webp)

#### PromptDisplayRetryDelay

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `PromptDisplayRetryDelay` | `False` | `Number Value` | `30` |

![Image29](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image29.webp)

#### ShowProgressPrompt

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ShowProgressPrompt` | `False` | `Flag` | `False` |

![Image30](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image30.webp)

#### ProgressPromptInterval

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ProgressPromptInterval` | `False` | `Number Value` | `10` |

![Image31](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image31.webp)

#### ProgressPromptTimeout

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ProgressPromptTimeout` | `False` | `Number Value` | `300` |

![Image32](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image32.webp)

#### KeepProgressPromptVisible

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `KeepProgressPromptVisible` | `False` | `Flag` | `False` |

![Image33](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image33.webp)

#### ProgressPromptTitle

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ProgressPromptTitle` | `False` | `Text String` |  |

![Image34](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image34.webp)

#### ProgressPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ProgressPromptMessage` | `False` | `Text String` |  |

![Image35](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image35.webp)

#### Theme

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Theme` | `False` | `Dropdown` | `Dark` |

- **Option Type:** `String`
- **Options:** `Dark`, `Light`

![Image36](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image36.webp)

#### Uri

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Uri` | `False` | `Text String` |  |

![Image37](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image37.webp)

#### MinimumFreeSpaceGB

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MinimumFreeSpaceGB` | `False` | `Number Value` | `24` |

![Image38](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image38.webp)

#### MinimumReservedPartitionFreeMB

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MinimumReservedPartitionFreeMB` | `False` | `Number Value` | `15` |

![Image39](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image39.webp)

#### SkipBitLockerSafetyCheck

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `SkipBitLockerSafetyCheck` | `False` | `Flag` | `False` |

![Image40](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image40.webp)

#### MaxACPowerRetries

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxACPowerRetries` | `False` | `Number Value` | `3` |

![Image41](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image41.webp)

#### MaxMissedScheduledUpgrades

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxMissedScheduledUpgrades` | `False` | `Number Value` | `3` |

![Image42](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image42.webp)

### Completed Parameters Section

![Image43](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image43.webp)

:::note

Name the parameters exactly as shown. The script reads them by these names.

:::

### Script Editor

Add one row per subsection, in this order.

#### Row 1 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `3600`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/windows-11-installer-with-prompt/script.ps1)

![Image44](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image44.webp)

#### Row 2 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

![Image45](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image45.webp)

## Completed Task

![Image46](../../../static/img/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4/image46.webp)

## Output

- Script Log. The run fails, and shows the error log, when the script reports an error.
- Log of the run started by the task: `C:\ProgramData\_Automation\Script\Invoke-Windows11InstallerWithPrompt\Invoke-Windows11InstallerWithPrompt-log.txt`
- Log of the scheduled runs: `C:\ProgramData\_Automation\Script\Invoke-Windows11InstallerWithPrompt\Scheduled\Invoke-Windows11InstallerWithPrompt-log.txt`
- Output of the upgrade tool: `windows-upgrader-stdout.txt` and `windows-upgrader-stderr.txt` in the same `Scheduled` folder
- Windows Setup log: `C:\$WINDOWS.~BT\Sources\Panther\setuperr.log`

## Changelog

### 2026-12-07

- Initial version of the document
