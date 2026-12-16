---
id: '51ce4c52-633c-41c4-b69c-7f100d47e619'
slug: /51ce4c52-633c-41c4-b69c-7f100d47e619
title: 'Software Version Enforcement [Winget]'
title_meta: 'Software Version Enforcement [Winget]'
keywords: ['software', 'winget', 'update', 'install', 'latest-version', 'minimum-version', 'parse', 'custom-fields']
description: 'Checks every application listed in the SVE_Software_List custom fields with winget, updates the ones that are behind and installs the missing + entries, inside an installation window. Saves the results on the endpoint for the Software Version Enforcement monitor and writes the SVE_Last_ custom fields.'
tags: ['software', 'update', 'installation', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Keeps the applications listed in the SVE_Software_List custom fields at their latest version, or at their minimum version, with winget. Applications that are already current are left alone.

The task is part of the [Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7) solution. The [Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92) monitor runs it as its autofix. Run it by hand with `ManualRun` turned on to update an endpoint straight away.

### How it works

1. **Read the lists.** Rows 1 to 3 read [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d), [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) and [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a). The first script merges them in that order: a later entry for the same ID replaces the earlier one, `-Publisher.App` removes an entry, and `-*` removes every entry read so far.
2. **Save the settings.** The first script saves the merged list, `InstallationWindow` and `RetryHours` under `HKLM\SOFTWARE\ProVal\SoftwareVersionEnforcement`, because the monitor can't read custom fields or task parameters.
3. **Check each application.** The script finds winget 1.6 or later for the SYSTEM account, and runs `winget list` for each listed ID to read the installed version and any available update.
4. **Update or install.** Inside the installation window, or with `ManualRun`, the script runs `winget upgrade` for applications that are behind, and `winget install --scope machine` for missing `+` applications, then checks the version again. Outside the window, it only records what is due. An application that failed, or waits for a restart, is skipped until `RetryHours` have passed, unless `ManualRun` is on.
5. **Report the result.** The first script saves the result of every application for the monitor. The second script returns the run result as JSON, the **Parse** row reads it, and the task writes [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097), [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) and [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9).

:::warning
An update can close a running application, or fail with `The application is running`. Keep the default `InstallationWindow` outside working hours if that matters to the partner.
:::

:::note
The first script stops starting new updates after 30 minutes, and stops a single update or install after 20 minutes, so it finishes inside the 65 minutes CW RMM allows a 3600-second step. Applications it didn't reach stay due, and the next monitor check starts another run.
:::

## Sample Run

The task reads the three SVE_Software_List fields on every run. The parameters only change how the run uses them.

- Search for `Software Version Enforcement` and click the task
  
  ![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image.webp)

- Task description will appear, click Next
  
  ![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-1.webp)

- Select the target and click Next
  
  ![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-2.webp)

### Run Like the Monitor

Leave every parameter at its default value. The run reads the lists and saves them for the monitor, checks every application, and updates or installs only inside `InstallationWindow`. Use this run to apply a changed list straight away.

![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-3.webp)

### Update Now

Turn on `ManualRun`. The applications that are due are updated or installed straight away, whatever the installation window and the retry wait say.

![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-4.webp)

## Dependencies

- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Custom Field: SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097)
- [Custom Field: SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411)
- [Custom Field: SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9)
- [Monitor: Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92)
- [Monitor: Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e)
- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)

## User Parameters

A run started by the monitor uses the default values, so the default values apply to every endpoint the monitor checks.

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `ManualRun` | `True` | `True`, `False` | False | `False` | Flag | Updates and installs straight away, without the installation window and retry checks. |
| `InstallationWindow` | `1800-0700` | `HHmm-HHmm` in 24-hour time | False | `0000-0000` | Text String | Hours in which a run without `ManualRun` can update or install, in the local time of the endpoint. The start time is included and the end time is not. A start time later than the end time spans midnight, and the same start and end time allow any time of day. Empty or invalid allows any time. |
| `RetryHours` | `48` | 1 to 720 | False | `24` | Number Value | Hours before an application that failed, or waits for a restart, is tried again. Empty or invalid uses `24`. |

:::warning

Keep the default value of `ManualRun` off. The monitor runs the task with the default values, so a default of on would make every monitor run ignore the installation window and the retry wait.

:::

## Results by Application

| Application on the endpoint | Result |
|--------|--------|
| Listed, installed and current, or at or above its minimum version | `Current`. No changes. |
| Listed, behind, inside the installation window | Updated to the latest version. Shown as `Updated` in SVE_Last_Details. |
| Listed with `+`, missing, inside the installation window | Installed machine-wide at the latest version. Shown as `Installed`. |
| Listed without `+`, missing | `Not installed`. No changes. |
| Behind or missing, outside the installation window | `Waiting`. No changes until the window opens. |
| winget finished, but the old version is still reported | `Restart pending`. Usually completes when the application or the endpoint restarts. Tried again after `RetryHours`. |
| Update or install failed | `Failed`, with the winget result. Tried again after `RetryHours`. |
| Entry isn't a winget ID | Listed under `Ignored entries`. No changes. |
| winget 1.6 or later not available to SYSTEM | Every application `Failed`. Install or repair App Installer on the endpoint. |

## Custom Fields

| Name | Example | Level | Type | Default Value | Description |
| --- | --- | --- | --- | --- | --- |
| [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d) | `+Google.Chrome; 7zip.7zip` | `Company` | `Text Box` |  | Applications to manage on the endpoints of the company. Read by Row 1. |
| [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) | `-7zip.7zip; +Mozilla.Firefox` | `Site` | `Text Box` |  | Site-level additions and removals. Read by Row 2. |
| [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a) | `-*; +Zoom.Zoom` | `Endpoint` | `Text Box` |  | Endpoint-level additions and removals. Read by Row 3. |
| [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097) | `2026-12-15 14:10:22` | `Endpoint` | `Text Box` |  | Local time of the last run. Written by Row 8.1. |
| [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) | `Success` | `Endpoint` | `Text Box` |  | Result of the last run: `Success`, `Waiting`, `Restart Pending` or `Failed`. Written by Row 8.2. |
| [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9) | `Updated: Google.Chrome (131.0.6778.86); Current: 2` | `Endpoint` | `Text Box` |  | What the last run did, per application. Written by Row 8.3. |

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

### Description

- **Name:** `Software Version Enforcement [Winget]`
- **Description:**

  ```plainText
  Checks every application listed in SVE_Software_List, SVE_Software_List_Site and SVE_Software_List_Endpoint with winget, updates the ones that are behind and installs the missing + entries, inside the InstallationWindow parameter. ManualRun updates straight away. Saves the results for the Software Version Enforcement monitor and writes the SVE_Last_ custom fields. Run by the Software Version Enforcement monitor.

  https://content.provaltech.com/docs/51ce4c52-633c-41c4-b69c-7f100d47e619
  ```

- **Category:** `Application`
- **Script Isolation Mode:** `Inactive`

![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-5.webp)

### Parameters

Add the parameters in this order. Leave **Required Field** off for all of them, and set the default values shown.

#### ManualRun

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ManualRun` | `False` | `Flag` | `False` |

#### InstallationWindow

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `InstallationWindow` | `False` | `Text String` | `0000-0000` |

#### RetryHours

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RetryHours` | `False` | `Number Value` | `24` |

:::note

Name the parameters exactly as shown. The first script reads them by these names.

:::

![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-6.webp)

### Script Editor

Add one row per subsection, in this order.

#### Row 1 Function: Set Pre-defined Variable ( @SVE_Software_List@ = SVE_Software_List )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `SVE_Software_List`
- **Custom Field:** `SVE_Software_List (STRING - COMPANY)`

#### Row 2 Function: Set Pre-defined Variable ( @SVE_Software_List_Site@ = SVE_Software_List_Site )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `SVE_Software_List_Site`
- **Custom Field:** `SVE_Software_List_Site (STRING - SITE)`

#### Row 3 Function: Set Pre-defined Variable ( @SVE_Software_List_Endpoint@ = SVE_Software_List_Endpoint )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `SVE_Software_List_Endpoint`
- **Custom Field:** `SVE_Software_List_Endpoint (STRING - ENDPOINT)`

#### Row 4 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `3600`
- **Continue on Failure:** `True`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/software-version-enforcement-winget/script1.ps1)

:::note

Paste the script as it is, and open the row again after saving to check that the whole script is there. It ends with the `foreach ($line in $logLines)` loop. A run that worked shows `Software Version Enforcement run started at ...` in its script log.

**Continue on Failure** is on so the next rows still report a run that stopped on the way. The first script saves such a run as `Failed`.

:::

#### Row 5 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

#### Row 6 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `300`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/software-version-enforcement-winget/script2.ps1)

#### Row 7 Function: Parse

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `sveStatus`
- **Value:** `%Output%`

:::note

The Parse function reads the JSON returned by Row 6. The later rows use its values as `@sveStatus:update@`, `@sveStatus:runtime@`, `@sveStatus:result@` and `@sveStatus:details@`. `update` is `Yes` when the first script finished a run in the last 3 hours, so a run that never started leaves the custom fields as they are.

:::

#### Row 8 Logic: If/Then

- **Logic Setup:** `Value` `@sveStatus:update@` `Contains` `Yes`

Add three rows inside the **If** block:

##### Row 8.1 Function: Set Custom Field ( SVE_Last_Run = @sveStatus:runtime@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `SVE_Last_Run`
- **Value:** `@sveStatus:runtime@`

##### Row 8.2 Function: Set Custom Field ( SVE_Last_Result = @sveStatus:result@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `SVE_Last_Result`
- **Value:** `@sveStatus:result@`

##### Row 8.3 Function: Set Custom Field ( SVE_Last_Details = @sveStatus:details@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `SVE_Last_Details`
- **Value:** `@sveStatus:details@`

## Complete Script

![Image](../../../static/img/docs/7211d247-e982-4589-b5ee-2dd25a92dc92/image-7.webp)

## Attach the Task to the Monitor

The task isn't scheduled. The monitor runs it when an application is due or the saved settings need reading again.

1. Create the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group.
2. Create the [Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92) monitor, and select this task in its **Add Automation** setting.

## Output

- Script Log
- [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097), [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) and [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9): written after every completed run
- Script log on the endpoint: `C:\ProgramData\_Automation\Script\SoftwareVersionEnforcement\SoftwareVersionEnforcement-log.txt`
- The `HKLM\SOFTWARE\ProVal\SoftwareVersionEnforcement` registry key on the endpoint, which holds the saved settings and the result of every application for the monitors:

| Value | Content |
|---|---|
| `SettingsReadTime` | UTC time the task last read the lists. The monitor runs the task when it is more than 24 hours old. |
| `InstallationWindow`, `RetryHours` | The parameter values the task last used. |
| `Packages` | JSON with one record per application: `Id`, `Mode`, `Pin`, `State` (`Current`, `Due`, `NotInstalled`, `Failed`, `Pending` or `Unknown`), `Installed`, `Target`, `RegVersion`, `ArpView`, `ArpKey`, `NameRegex`, `NextAttempt`, `Message`, `LastError` and `CheckedTime`. |
| `RunStartedTime`, `LastRunTime`, `LastRunTimeLocal`, `LastRunResult`, `LastRunDetails` | Run tracking for the monitors and for Row 6. |

## Changelog

### 2026-12-15

- Initial version of the document
