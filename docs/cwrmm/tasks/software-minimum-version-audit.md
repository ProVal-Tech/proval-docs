---
id: 'cfe59443-6518-4d10-a216-3c85b84a58f6'
slug: /cfe59443-6518-4d10-a216-3c85b84a58f6
title: 'Software Minimum Version Audit'
title_meta: 'Software Minimum Version Audit'
keywords: ['software', 'version', 'minimum-version', 'compliance', 'audit', 'custom-fields', 'cw-rmm']
description: 'Master task that checks whether the installed version of a software is at or above a minimum version on a Windows endpoint. Duplicate it for each software and add a row that writes the result to that software''s custom field.'
tags: ['software', 'audit', 'compliance', 'custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Summary

The **Software Minimum Version Audit** task checks whether the installed version of a software is at or above a minimum version on a Windows endpoint, and returns `Compliant`, `Below Minimum`, `Review`, or `Not Installed` with the installed and minimum versions.

This is a master task. Do not schedule it. For each software, duplicate it, set the software name and the minimum version in rows 1 and 2, and add a `Set Custom Field` row that writes the result to the software's [`MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c) custom field. See [Create a Task for a Software](#create-a-task-for-a-software).

### How it works

1. **Read the inputs.** Rows 1 and 2 set the `SoftwareName` and `MinimumVersion` user variables, which ConnectWise RMM writes into the script of row 3.
2. **Find the software.** The script reads the entries shown in Programs and Features: machine-wide entries from the 64-bit and 32-bit registry, and per-user entries of signed-in users. It keeps the entries whose display name matches `SoftwareName`. Wildcards `*` and `?` are supported.
3. **Compare the versions.** Each install is compared with `MinimumVersion` part by part, as whole numbers, so `10.0` is higher than `9.5`. The lowest installed version decides the result:
   - `Compliant`: the lowest installed version is equal to or higher than the minimum.
   - `Below Minimum`: the lowest installed version is lower than the minimum.
   - `Review`: an install has no readable version, and no install is below the minimum.
   - `Not Installed`: no Programs and Features entry matches the name.
4. **Stop on a failure.** When the inputs are missing or invalid, or the registry cannot be read, row 4 ends the task as failed with the reason, and the custom field keeps its previous value.
5. **Report the result.** Row 5 parses the result, row 6 writes every install found to the Script Log, and row 7 of the software's copy writes the status to its custom field.

**Requirements:** Windows, PowerShell 5.1 or later. No internet access is needed.

## Sample Run

Run the task copy of a software, such as `Software Minimum Version Audit - Google Chrome`, on an endpoint.

- Navigate to Action -> Run. Search for the `Software Mini
  ![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image.webp)

- It open the task description -> Click Next
  ![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-1.webp)

- Choose Targets and click Next
  ![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-2.webp)

- Select Schedule and Run
  ![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-3.webp)

## Dependencies

- [Solution: Software Minimum Version Audit (ConnectWise RMM)](/docs/153e4669-bc2b-49e3-9d2f-a6d9376d8bce)
- [Custom Field: `MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c)
- [Group: `<Software> - Below Minimum Version`](/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84)
- [Group: `<Software> - Meets Minimum Version`](/docs/fe3507d2-39cb-4b30-92cd-1ccb2a61f84a)
- [Group: Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15)

## User Parameters

This task has no parameters. The software and the minimum version are set in rows 1 and 2 of each task copy. See [User Variables](#user-variables).

## User Variables

| Name | Example | Accepted Values | Row | Description |
| ---- | ------- | --------------- | --- | ----------- |
| `SoftwareName` | `Google Chrome` | Display name as shown in Programs and Features. `*` and `?` are wildcards. No single quotes; replace them with `?`. No `[` or `]`; replace them with `*`. | 1 | The software to check. Without a wildcard, the display name must match exactly, ignoring case. `Zoom Workplace*` matches `Zoom Workplace (64-bit)`. |
| `MinimumVersion` | `131.0.6778.86` | Numbers separated by dots, in the same format as the `Version` column of Programs and Features | 2 | The lowest version that counts as compliant. An endpoint on exactly this version is `Compliant`. |

:::warning

A broad name pattern, such as `Microsoft*`, matches many applications, and the lowest version among all of them decides the result. Match one software only.

:::

## Custom Fields

| Name | Example | Level | Type | Default Value | Description |
| --- | --- | --- | --- | --- | --- |
| [`MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c) | `Below Minimum: 128.0.6613.120 (Minimum 131.0.0)` | `Endpoint` | `Text Box` | | One per software. Written by row 7 of the software's task copy. The master task writes no custom field. |

## Parsed Variable

Row 5 parses `%output%`, the output of row 3, into the variable `swcheck`. On success, the script writes only two `key:value` lines. Backslashes in the values are written as forward slashes and double quotes as single quotes, because those characters can break the `Parse` function.

| Key | Reference | Used By | Example |
| --- | --- | --- | --- |
| `status` | `@swcheck:status@` | Row 7 of each task copy, `MinVer_<Software>` | `Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)` |
| `log` | `@swcheck:log@` | Row 6, Script Log | `Software: Google Chrome \| Minimum: 131.0.0 \| Found: Google Chrome 128.0.6613.120 [Machine 64-bit]: below minimum; Google Chrome 131.0.6778.86 [User CONTOSO/jdoe]: meets minimum \| Result: Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)` |

Sample output of row 3:

```text
status:Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)
log:Software: Google Chrome | Minimum: 131.0.0 | Found: Google Chrome 128.0.6613.120 [Machine 64-bit]: below minimum; Google Chrome 131.0.6778.86 [User CONTOSO/jdoe]: meets minimum | Result: Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)
```

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

### Description

- **Name:** `Software Minimum Version Audit`
- **Description:**

```PlainText
Checks whether the installed version of a software is at or above a minimum version and returns Compliant, Below Minimum, Review, or Not Installed.
Master task: duplicate it per software, set the display name in row 1 and the minimum version in row 2, and add a Set Custom Field row for the software's MinVer_ custom field.
```

- **Category:** `Application`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-4.webp)

### Script Editor

#### Row 1 Function: Set User Variable ( @SoftwareName@ = ChangeMe )

- **Notes:** `Display name of the software as in Programs and Features. Wildcards * and ? are supported.`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `SoftwareName`
- **Value:** `ChangeMe`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-5.webp)

#### Row 2 Function: Set User Variable ( @MinimumVersion@ = ChangeMe )

- **Notes:** `Minimum version, numbers separated by dots, such as 131.0.6778.86`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `MinimumVersion`
- **Value:** `ChangeMe`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-6.webp)

:::note

Name the variables exactly as shown. The script of row 3 reads them by these names. The master task keeps `ChangeMe` in both rows, and the script stops with an error until the values are set.

:::

#### Row 3 Function: PowerShell script

- **Notes:** `Data Collection Script`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `300`
- **Continue on Failure:** `True`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/software-minimum-version-audit/script.ps1)

On success, the only output of the script is the `status:` and `log:` lines for the `Parse` row. On failure, the script writes `Software Minimum Version Audit Result: Failure.` and the reason, with no `status:` line, and exits with code 1. Row 4 ends the task in that case.

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-7.webp)

#### Row 4: Logic If/Then

Add a logic `If/Then` by clicking the `Add Logic` button.

#### Row 4a: Condition Output Does Not Contain

- **Condition:** `Output` ➞ `Does not contain` ➞ `status:`

The script writes the `status:` line only when the check completed. The condition catches a failed check, a script that timed out or could not start, and empty output, whatever exit code row 3 returned.

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-8.webp)

#### Row 4b: Script Exit

Add a row inside the If/Then section and select the `Script Exit` function.

- **Error Message:** `Software Minimum Version Audit failed. %output%`

This ends the task as failed before `Parse`, so the custom field keeps its previous value. The message carries the output of row 3, which ends with the reason.

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-9.webp)

#### Row 5 Function: Parse

- **Notes:** `Parse the data collection result`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `swcheck`
- **Value:** `%output%`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-10.webp)

#### Row 6 Function: Script Log

- **Notes:** `Data Collection Log`
- **Continue on Failure:** `True`
- **Operating System:** `Windows`
- **Script Log Message:** `@swcheck:log@`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-11.webp)

## Save Task

Click the `Save` button at the top-right corner of the screen to save the task.

## Completed Task

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-13.webp)

## Create a Task for a Software

Repeat these steps for each software to check. Create the software's [`MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c) custom field first.

1. Navigate to `AUTOMATION` ➞ `Tasks`, open the `Software Minimum Version Audit` task, and click `Duplicate`.
2. Set the name to `Software Minimum Version Audit - <Software>`, such as `Software Minimum Version Audit - Google Chrome`, and update the description with the software name.
3. In row 1, replace `ChangeMe` with the display name of the software, such as `Google Chrome`.
4. In row 2, replace `ChangeMe` with the minimum version, such as `131.0.6778.86`.
5. Add row 7 as described below.
6. Click `Save`.

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-14.webp)

### Row 7 Function: Set Custom Field ( `MinVer_<Software>` = @swcheck:status@ )

Add a row after row 6 and select the `Set Custom Field` function.

- **Notes:** `MinVer_<Software>`, such as `MinVer_Google_Chrome`
- **Custom Field:** the software's custom field, such as `MinVer_Google_Chrome`
- **Value:** `@swcheck:status@`
- **Continue on Failure:** `True`
- **Operating System:** `Windows`

![Image12](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image12.webp)

### Completed Task for a Software

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-15.webp)

### Change the Minimum Version

Edit row 2 of the software's task copy and save it. The next scheduled run uses the new minimum. The schedule does not change.

## Schedule Task

Schedule each software's task copy. Do not schedule the master task.

### Task Details

- **Name:** `Software Minimum Version Audit - Google Chrome`
- **Description:** `Same description as the task copy.`
- **Category:** `Application`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-16.webp)

### Schedule

- **Schedule Type:** `Schedule`
- **Timezone:** `Local Machine Time`
- **Start:** `<Current Date>`
- **Trigger:** `Time` `At` `<Current Time>`
- **Recurrence:** `Every day`
- **Execute at next agent check-in:** `1` `Day(s)`

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-17.webp)

### Targeted Resource

- **Device Group:** [Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15), or the companies, sites or group that must run the software

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-18.webp)

### Completed Scheduled Task

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-20.webp)

![Image](../../../static/img/docs/cfe59443-6518-4d10-a216-3c85b84a58f6/image-19.webp)

## Output

- Script Log
- Custom Field (task copies only)
- Log file on the endpoint: `C:\ProgramData\_Automation\Script\Software-Minimum-Version-Audit\Software-Minimum-Version-Audit-log.txt`. The file is removed and started again when it grows over 1 MB.

## Changelog

### 2026-12-17

- Initial version of the document
