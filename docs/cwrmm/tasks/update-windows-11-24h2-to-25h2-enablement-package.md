---
id: '9fcea9b8-4086-4b99-9457-568b08323c45'
slug: /9fcea9b8-4086-4b99-9457-568b08323c45
title: 'Update Windows 11 24H2 To 25H2 [Enablement Package]'
title_meta: 'Update Windows 11 24H2 To 25H2 [Enablement Package]'
keywords: ['windows-11', '25h2', '24h2', 'feature-update', 'enablement-package', 'kb5054156', 'upgrade', 'safeguard-hold', 'parse', 'custom-fields']
description: 'Upgrades eligible Windows 11 version 24H2 devices to version 25H2 with the KB5054156 enablement package and a single restart, as set by the EP_ custom fields of the Windows 11 Enablement Package Upgrade solution. ConnectWise RMM implementation of the Update-Windows11To25H2 script.'
tags: ['update', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Upgrades Windows 11 version 24H2 devices to version 25H2 with a single restart. Apps, files, and settings stay in place.

The upgrade uses Microsoft's enablement package (KB5054156), a small update that switches on 25H2 features already delivered to the device by monthly updates. To learn how it works, see [KB5054156: Feature update to Windows 11, version 25H2 by using an enablement package](https://support.microsoft.com/en-us/topic/kb5054156-feature-update-to-windows-11-version-25h2-by-using-an-enablement-package-4d307e2d-3028-4323-bb46-552cff491643).

It works by running the [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36) script. Devices that do not qualify are left unchanged and reported as failures.

The task is part of the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution. The [Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e) monitor runs it as its autofix. Run it by hand with `ManualRun` turned on to upgrade a device straight away.

### How it works

1. **Read the settings.** Rows 1 to 6 read the [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) and [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) custom fields at the company, site and endpoint level. The most specific field that holds a value wins: endpoint, then site, then company.
2. **Decide whether to upgrade.** Without `ManualRun`, the first script saves the settings on the device for the monitor, then skips the run without changes when EP_Enable_Upgrades doesn't allow the 25H2 upgrade, or when the local time of the device is outside `InstallationWindow`. With `ManualRun`, both checks are skipped.
3. **Upgrade.** The first script records the run, downloads Update-Windows11To25H2, checks its digital signature and runs it. EP_Reboot_Option decides whether the device restarts after `RebootDelaySeconds`, keeps running, or gets reboot prompts.
4. **Report the result.** The second script returns the result as JSON, and the **Parse** row reads it. When the upgrade ran, the task writes the run time, the result and the source version to the `EP_Autofix_` custom fields. When the result is `Reboot Pending` and EP_Reboot_Option is `Reboot Prompts`, the task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable`.

:::warning
`No Reboot` and `Reboot Prompts` do not guarantee that the device stays up. They only stop this task from restarting the device. Windows Update can still restart it on its own schedule, for example to finish installing other updates, and patch policies or users can restart it too. Any restart completes the upgrade, so keep the default `InstallationWindow` inside a maintenance window if restart timing matters.
:::

:::note
Devices need Windows 11 version 24H2 with the August 29, 2025 update (KB5064081) or any later monthly update.
:::

## Sample Run

The task reads `EP_Enable_Upgrades` and `EP_Reboot_Option` on every run. The parameters only change how the run uses them.

### Run Like the Monitor

Leave every parameter at its default value. The run reads the settings and saves them for the monitor. It upgrades the device only when `EP_Enable_Upgrades` allows the 25H2 upgrade and the local time is inside `InstallationWindow`. Use this run to apply a changed setting straight away.

![Image1](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image1.webp)

### Upgrade Now

Turn on `ManualRun`. The device is upgraded straight away, whatever `EP_Enable_Upgrades` and the installation window say. `EP_Reboot_Option` still decides the restart.

![Image2](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image2.webp)

### Upgrade a Tested Device With a Safeguard Hold

Turn on `ManualRun` and `IgnoreSafeguardHold`, and set `RebootDelaySeconds` to `900`. The device is upgraded even though Microsoft has placed a safeguard hold on it, and restarts 15 minutes after the install when `EP_Reboot_Option` is `Reboot`.

![Image3](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image3.webp)

## Dependencies

- [PowerShell: Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [Custom Field: EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed)
- [Custom Field: EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8)
- [Custom Field: EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09)
- [Custom Field: EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b)
- [Custom Field: EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a)
- [Custom Field: EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411)
- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)
- [Monitor: Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## User Parameters

A run started by the monitor uses the default values, so the default values apply to every device the monitor upgrades. Keep the default values of this task and of [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) the same.

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `ManualRun` | `True` | `True`, `False` | False | `False` | Flag | Upgrades the device straight away, without the EP_Enable_Upgrades and `InstallationWindow` checks. EP_Reboot_Option still decides the restart. The run is recorded like any other run. |
| `RebootDelaySeconds` | `900` | 60 to 86400 | False | `120` | Number Value | Seconds between the install and the restart when EP_Reboot_Option is `Reboot`. Signed-in users see a restart warning during this time. Any other value fails the run without changes. |
| `IgnoreSafeguardHold` | `True` | `True`, `False` | False | `False` | Flag | Installs the upgrade even when Microsoft has placed a safeguard hold on the device. Use only on tested devices. |
| `InstallationWindow` | `2200-0400` | `HHmm-HHmm` in 24-hour time | False | `2100-0500` | Text String | Hours in which a run without `ManualRun` can upgrade the device, in the local time of the device. The start time is included and the end time is not. A start time later than the end time spans midnight, and the same start and end time allow any time of day. Empty or invalid uses `2100-0500`. |

:::warning

Keep the default value of `ManualRun` off. The monitor runs the task with the default values, so a default of on would upgrade every device in the group at the next check, whatever EP_Enable_Upgrades says.

Keep `RebootDelaySeconds` at 120 or more. The rows after the first script run while the delay counts down, and they must finish before the device restarts.

:::

## Results by Device

| Device | Result |
|--------|--------|
| Windows 11 24H2, all requirements met | `Reboot Pending`. Upgraded to 25H2 at the next restart. Restarts after the delay when EP_Reboot_Option is `Reboot`. |
| Windows 11 25H2 or newer | `Success`. No changes. |
| Windows 11 24H2 without the required update | `Failed`. No changes. Install the latest monthly update and run again. |
| Windows 11 23H2 or earlier, or Windows 10 | `Failed`. No changes. These versions need a full feature update instead. See [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4). |
| Windows 11 LTSC edition or Windows Server | `Failed`. No changes. Not eligible for this upgrade. |
| Device under a safeguard hold | `Failed`. No changes, unless `IgnoreSafeguardHold` is set. |
| Upgrade not turned on, or outside the installation window | Skipped, unless `ManualRun` is set. No changes, and the `EP_Autofix_` custom fields keep their values. |

:::note
A safeguard hold is Microsoft blocking an update on devices with a known problem, such as an incompatible driver. The failure message includes the safeguard ID, which you can look up on the [Windows 11, version 25H2 known issues](https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-25h2) page.
:::

## Custom Fields

| Name | Example | Level | Type | Default Value | Description |
| --- | --- | --- | --- | --- | --- |
| [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) | `25H2 and 26H2 with Tickets` | `Company` | `Dropdown` | `Disable` | Which enablement package upgrades run on the endpoints of the company, and whether a failed upgrade creates a ticket. Read by Row 1. |
| [EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2) | `Disable` | `Site` | `Dropdown` |  | Site-level override of EP_Enable_Upgrades. Read by Row 2. |
| [EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb) | `25H2 Only` | `Endpoint` | `Dropdown` |  | Endpoint-level override of EP_Enable_Upgrades_Site and EP_Enable_Upgrades. Read by Row 3. |
| [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) | `Reboot Prompts` | `Company` | `Dropdown` | `Reboot` | What happens after the install: `Reboot`, `No Reboot` or `Reboot Prompts`. Read by Row 4. |
| [EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8) | `No Reboot` | `Site` | `Dropdown` |  | Site-level override of EP_Reboot_Option. Read by Row 5. |
| [EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09) | `Reboot` | `Endpoint` | `Dropdown` |  | Endpoint-level override of EP_Reboot_Option_Site and EP_Reboot_Option. Read by Row 6. |
| [EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b) | `2026-12-04 21:05:12` | `Endpoint` | `Text Box` |  | Time of the last upgrade run. Written by Row 11.1. |
| [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) | `Reboot Pending` | `Endpoint` | `Text Box` |  | Result of the last upgrade run: `Success`, `Reboot Pending` or `Failed`. Written by Row 11.2. |
| [EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411) | `24H2` | `Endpoint` | `Text Box` |  | Windows 11 version of the device at the last upgrade run. Written by Row 11.3. |
| [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) | `Enable` | `Endpoint` | `Dropdown` | `Disable` | Set to `Enable` by Row 12.1 when the upgrade is installed and EP_Reboot_Option is `Reboot Prompts`, so the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution asks the user to restart. |

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

### Description

- **Name:** `Update Windows 11 24H2 To 25H2 [Enablement Package]`
- **Description:**

  ```plainText
  Upgrades eligible Windows 11 version 24H2 devices to version 25H2 with the KB5054156 enablement package and a single restart. EP_Enable_Upgrades and the InstallationWindow parameter decide when it upgrades, and EP_Reboot_Option decides the restart. ManualRun upgrades straight away. Writes the result to the EP_Autofix_ custom fields. Run by the Windows 11 Enablement Package - 25H2 Upgrade monitor.

  https://content.provaltech.com/docs/9fcea9b8-4086-4b99-9457-568b08323c45
  ```

- **Category:** `Patching`
- **Script Isolation Mode:** `Inactive`

![Image4](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image4.webp)

### Parameters

Add the parameters in this order. Leave **Required Field** off for all of them, and set the default values shown.

#### ManualRun

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ManualRun` | `False` | `Flag` | `False` |

![Image5](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image5.webp)

#### RebootDelaySeconds

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RebootDelaySeconds` | `False` | `Number Value` | `120` |

![Image6](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image6.webp)

#### IgnoreSafeguardHold

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `IgnoreSafeguardHold` | `False` | `Flag` | `False` |

![Image7](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image7.webp)

#### InstallationWindow

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `InstallationWindow` | `False` | `Text String` | `2100-0500` |

![Image8](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image8.webp)

### Completed Parameters Section

![Image9](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image9.webp)

:::note

Name the parameters exactly as shown. The first script reads them by these names.

:::

### Script Editor

Add one row per subsection, in this order.

#### Row 1 Function: Set Pre-defined Variable ( @EP_Enable_Upgrades@ = EP_Enable_Upgrades )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Enable_Upgrades`
- **Custom Field:** `EP_Enable_Upgrades (ENUM - COMPANY)`

![Image10](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image10.webp)

#### Row 2 Function: Set Pre-defined Variable ( @EP_Enable_Upgrades_Site@ = EP_Enable_Upgrades_Site )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Enable_Upgrades_Site`
- **Custom Field:** `EP_Enable_Upgrades_Site (ENUM - SITE)`

![Image11](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image11.webp)

#### Row 3 Function: Set Pre-defined Variable ( @EP_Enable_Upgrades_Endpoint@ = EP_Enable_Upgrades_Endpoint )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Enable_Upgrades_Endpoint`
- **Custom Field:** `EP_Enable_Upgrades_Endpoint (ENUM - ENDPOINT)`

![Image12](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image12.webp)

#### Row 4 Function: Set Pre-defined Variable ( @EP_Reboot_Option@ = EP_Reboot_Option )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Reboot_Option`
- **Custom Field:** `EP_Reboot_Option (ENUM - COMPANY)`

![Image13](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image13.webp)

#### Row 5 Function: Set Pre-defined Variable ( @EP_Reboot_Option_Site@ = EP_Reboot_Option_Site )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Reboot_Option_Site`
- **Custom Field:** `EP_Reboot_Option_Site (ENUM - SITE)`

![Image14](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image14.webp)

#### Row 6 Function: Set Pre-defined Variable ( @EP_Reboot_Option_Endpoint@ = EP_Reboot_Option_Endpoint )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `EP_Reboot_Option_Endpoint`
- **Custom Field:** `EP_Reboot_Option_Endpoint (ENUM - ENDPOINT)`

![Image15](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image15.webp)

#### Row 7 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `3600`
- **Continue on Failure:** `True`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/update-windows-11-24h2-to-25h2-enablement-package/script1.ps1)

![Image16](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image16.webp)

:::note

**Continue on Failure** is on so the next rows still report a run that stopped on the way, for example because the download or the signature check failed. The first script records such a run as `Failed` before it downloads anything.

:::

#### Row 8 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

![Image17](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image17.webp)

#### Row 9 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `300`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/update-windows-11-24h2-to-25h2-enablement-package/script2.ps1)

![Image18](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image18.webp)

#### Row 10 Function: Parse

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `upgradeStatus`
- **Value:** `%Output%`

![Image19](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image19.webp)

:::note

The Parse function reads the JSON returned by Row 9. The later rows use its values as `@upgradeStatus:update@`, `@upgradeStatus:runtime@`, `@upgradeStatus:result@`, `@upgradeStatus:sourceversion@` and `@upgradeStatus:rebootprompts@`. `update` is `Yes` only when the upgrade ran and its result hasn't been reported yet, so a skipped run leaves the custom fields as they are.

:::

#### Row 11 Logic: If/Then

- **Logic Setup:** `Value` `@upgradeStatus:update@` `Contains` `Yes`

![Image20](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image20.webp)

Add three rows inside the **If** block:

##### Row 11.1 Function: Set Custom Field ( EP_Autofix_RunTime = @upgradeStatus:runtime@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `EP_Autofix_RunTime`
- **Value:** `@upgradeStatus:runtime@`

![Image21](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image21.webp)

##### Row 11.2 Function: Set Custom Field ( EP_Autofix_Result = @upgradeStatus:result@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `EP_Autofix_Result`
- **Value:** `@upgradeStatus:result@`

![Image22](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image22.webp)

##### Row 11.3 Function: Set Custom Field ( EP_Autofix_SourceVersion = @upgradeStatus:sourceversion@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `EP_Autofix_SourceVersion`
- **Value:** `@upgradeStatus:sourceversion@`

![Image23](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image23.webp)

#### Row 12 Logic: If/Then

- **Logic Setup:** `Value` `@upgradeStatus:rebootprompts@` `Contains` `Enable`

![Image24](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image24.webp)

Add one row inside the **If** block:

##### Row 12.1 Function: Set Custom Field ( OP_Enable_Reboot_Prompts = Enable )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `OP_Enable_Reboot_Prompts`
- **Value:** `Enable`

![Image25](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image25.webp)

## Completed Task

![Image26](../../../static/img/docs/9fcea9b8-4086-4b99-9457-568b08323c45/image26.webp)

## Attach the Task to the Monitor

The task isn't scheduled. The monitor runs it when the upgrade is due or the saved settings need reading again.

1. Create the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group.
2. Create the [Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e) monitor, and select this task in its **Add Automation** setting.

## Output

- Script Log
- [EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b), [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) and [EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411): written when the upgrade ran
- [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8): set to `Enable` when reboot prompts apply
- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Update-Windows11To25H2\Update-Windows11To25H2-log.txt`
  - `C:\ProgramData\_Automation\Script\Update-Windows11To25H2\Update-Windows11To25H2-error.txt`
  - `C:\ProgramData\_Automation\Script\Update-Windows11To25H2\Update-Windows11To25H2-stdout.txt`
  - `C:\ProgramData\_Automation\Script\Update-Windows11To25H2\Update-Windows11To25H2-stderr.txt`
- The `Windows11To25H2CWRMM` Strapper table on the device, which holds the saved settings and the last result for the monitors

## Changelog

### 2026-12-07

- Added the task to the Windows 11 Enablement Package Upgrade solution.
- Added the EP_Enable_Upgrades and EP_Reboot_Option custom fields, and the `ManualRun` and `InstallationWindow` parameters.
- Replaced the `NoReboot` parameter with the EP_Reboot_Option custom fields, which can also turn on reboot prompts.
- Changed the default value of `RebootDelaySeconds` from `300` to `120`.
- Added a second script and a Parse row that write the result to the EP_Autofix_RunTime, EP_Autofix_Result and EP_Autofix_SourceVersion custom fields.

### 2026-10-06

- Initial version of the document.
