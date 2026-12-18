---
id: '153e4669-bc2b-49e3-9d2f-a6d9376d8bce'
slug: /153e4669-bc2b-49e3-9d2f-a6d9376d8bce
title: 'Software Minimum Version Audit (ConnectWise RMM)'
title_meta: 'Software Minimum Version Audit (ConnectWise RMM)'
keywords: ['software', 'version', 'minimum-version', 'compliance', 'audit', 'custom-fields', 'dynamic-groups', 'cw-rmm']
description: 'Checks whether the installed version of a chosen software is at or above a minimum version on Windows endpoints in ConnectWise RMM, stores the result in an endpoint custom field for that software, and lists the endpoints below and at or above the minimum in dynamic groups.'
tags: ['software', 'audit', 'compliance', 'custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Purpose

This solution checks whether the installed version of a chosen software, such as Google Chrome or Zoom Workplace, is at or above a minimum version on each Windows endpoint, and shows the result in ConnectWise RMM dynamic groups.

The [Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) task is a master task. For each software to check, the task is duplicated and named after the software, its first two rows are set to the software name and the minimum version, and a row is added that writes the result to an endpoint custom field created for that software. Two dynamic groups per software then list the endpoints below the minimum and the endpoints that meet it.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **One task design for any software** – The same task works for every software. Only the software name, the minimum version and the custom field change between copies, and no script is edited.
- **Correct version comparison** – Versions are compared part by part as whole numbers, so `10.0` is higher than `9.5`. A dynamic group compares the installed version as text and cannot do this.
- **Every install is checked** – Machine-wide installs in the 64-bit and 32-bit registry, and per-user installs of signed-in users, are compared with the minimum. The lowest installed version decides the result.
- **Group-ready result** – The custom field starts with `Compliant`, `Below Minimum`, `Review`, or `Not Installed`, followed by the installed and minimum versions, so groups and monitors match it with `Contains any of`.
- **Easy to change** – To raise the minimum version, edit row 2 of that software's task. The schedule does not change.

### Important Caveats & Behavior

- **Windows only** – The task reads the Windows uninstall registry entries shown in Programs and Features. macOS and Linux endpoints are not checked.
- **The version format must match the software** – The minimum version is compared with the `DisplayVersion` the software writes to Programs and Features, which is not always the marketing version. For example, Java 8 Update 401 reports `8.0.4010.7`. Check the version shown on a test endpoint before setting the minimum.
- **Per-user installs need a signed-in user** – Software installed for one user only, without admin rights, is found only while that user is signed in. On a run with no signed-in user, such an endpoint can report `Not Installed`.
- **One custom field per software** – Each software checked adds one endpoint custom field, one task and two groups. Name them by the pattern in [Naming Convention](#naming-convention) so they sort together.
- **The custom field keeps its last value** – When the task stops running on an endpoint, such as an endpoint that stays offline, the custom field and the group membership show the last result.

## How It Works

1. The task copy for a software runs daily against the Windows endpoints in scope.
2. Rows 1 and 2 hold the software name and the minimum version as user variables.
3. The PowerShell row finds every Programs and Features entry whose display name matches the software name, compares each version with the minimum, and returns the result as `key:value` lines.
4. When the PowerShell row fails, the task ends as failed with the reason, and the custom field keeps its previous value.
5. The `Parse` row reads the result, the `Script Log` row logs every install found, and the added `Set Custom Field` row writes the status to the software's custom field.
6. The two dynamic groups pick up the endpoints by the first word of the custom field value.

## Naming Convention

Name the content of each software by the following pattern, replacing `<Software>` with the software name. In the custom field name, use underscores instead of spaces.

| Content | Pattern | Example for Google Chrome |
| --- | --- | --- |
| Task | `Software Minimum Version Audit - <Software>` | `Software Minimum Version Audit - Google Chrome` |
| Custom Field | `MinVer_<Software>` | `MinVer_Google_Chrome` |
| Group | `<Software> - Below Minimum Version` | `Google Chrome - Below Minimum Version` |
| Group | `<Software> - Meets Minimum Version` | `Google Chrome - Meets Minimum Version` |

## Associated Content

### Task

| Name | Purpose |
| --- | --- |
| [Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) | Master task, created once. Duplicate it for each software, set the software name and the minimum version in rows 1 and 2, and add a `Set Custom Field` row for the software's custom field. Do not schedule the master task. |

### Custom Field

| Name | Level | Type | Purpose |
| --- | --- | --- | --- |
| [`MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c) | Endpoint | Text Box | One per software. Stores the result for that software, such as `Below Minimum: 128.0.6613.120 (Minimum 131.0.0)`. Written by the software's task copy. |

### Groups

| Name | Type | Purpose |
| --- | --- | --- |
| [`<Software> - Below Minimum Version`](/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84) | Dynamic | One per software. Endpoints where the lowest installed version of the software is below the minimum version. |
| [`<Software> - Meets Minimum Version`](/docs/fe3507d2-39cb-4b30-92cd-1ccb2a61f84a) | Dynamic | One per software. Endpoints where every installed version of the software is equal to or higher than the minimum version. |
| [Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15) | Dynamic | Existing ProVal group of Windows endpoints. Default target of the task copies. Use a narrower group when only some endpoints must run the software. |

## Implementation

### Step 1: Create the Master Task

Create the [Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) task once. It holds the six rows that every software uses, with `ChangeMe` in rows 1 and 2.

- [Task: Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6)

### Step 2: Create the Windows Machines Group

Create the [Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15) group if it does not exist in the environment. Skip this step when the task copies will target another group.

- [Group: Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15)

### Step 3: Collect the Software Details

Repeat steps 3 to 8 for each software to check.

On a test endpoint that has the software, note:

- **The display name** as shown in `Control Panel` ➞ `Programs and Features`, such as `Google Chrome`. Use `*` for a part that changes, such as `Zoom Workplace*` for `Zoom Workplace (64-bit)`. Avoid patterns that match other software, such as `Microsoft*`.
- **The version** as shown in the `Version` column, to use the same format for the minimum version.

Agree the minimum version with the consultant or the partner. Enter numbers separated by dots only, such as `131.0.6778.86`.

### Step 4: Create the Custom Field

Navigate to `SETTINGS` ➞ `Custom Fields` and create the endpoint custom field for the software, named `MinVer_<Software>`, such as `MinVer_Google_Chrome`. See the custom field document for the level, type and help text.

- [Custom Field: `MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c)

### Step 5: Duplicate the Task for the Software

Navigate to `AUTOMATION` ➞ `Tasks`, open the [Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) task, and click `Duplicate`. Then, in the copy:

1. Name the task `Software Minimum Version Audit - <Software>`, such as `Software Minimum Version Audit - Google Chrome`.
2. In row 1, replace `ChangeMe` with the display name from Step 3.
3. In row 2, replace `ChangeMe` with the minimum version from Step 3.
4. Add row 7, a `Set Custom Field` row that writes `@swcheck:status@` to the custom field from Step 4.
5. Save the task.

The task document describes each row: [Create a Task for a Software](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6#create-a-task-for-a-software).

### Step 6: Run the Task on a Test Endpoint

Run the new task on the test endpoint from Step 3. Check that:

- The task succeeds and its Script Log lists the install found, such as `Found: Google Chrome 131.0.6778.86 [Machine 64-bit]: meets minimum`.
- The custom field shows the expected status, such as `Compliant: 131.0.6778.86 (Minimum 131.0.0)`.

If the custom field shows `Not Installed`, the display name in row 1 does not match Programs and Features. Correct it before scheduling.

### Step 7: Create the Groups

Navigate to `ENDPOINTS` ➞ `Groups` and create the two dynamic groups for the software. Select the software's custom field in the criteria.

- [Group: `<Software> - Below Minimum Version`](/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84)
- [Group: `<Software> - Meets Minimum Version`](/docs/fe3507d2-39cb-4b30-92cd-1ccb2a61f84a)

### Step 8: Schedule the Task

Schedule the software's task copy **daily** against the [Windows Machines](/docs/b0c8b058-2cac-4922-a6a7-1c4275c4be15) group, or against the companies, sites or group that must run the software. See [Schedule Task](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6#schedule-task) in the task document.

You'll know it worked when, after the first scheduled run, every endpoint with the software appears in either `<Software> - Below Minimum Version` or `<Software> - Meets Minimum Version`.

### Change the Minimum Version Later

Edit row 2 of the software's task and save it. The next scheduled run uses the new minimum, and the groups update. The schedule does not need to change.

## FAQ

### Q: Why not use the Installed Software Name and Installed Software Version criteria of a dynamic group?

> The two criteria cannot answer "at or above a minimum version" reliably:
>
> - `Installed Software Version` is text, such as `89.0.4389.82`. A text comparison puts `9.5` above `10.0`, so there is no reliable "greater than or equal to" check on versions.
> - ConnectWise RMM evaluates each criterion separately against all the software on the endpoint. `Installed Software Name` = `Google Chrome` and `Installed Software Version` contains `131.` can match on an endpoint where Chrome is version 128 and another application is version 131.
>
> The native criteria work for "is the software installed" and for one exact version. The task is needed for a minimum version.

### Q: Why a copy of the task per software instead of one task with parameters?

> The `Set Custom Field` row writes to a custom field that is selected when the task is built, so each software needs its own row and therefore its own task. Task parameters are also entered when the task is scheduled, so raising the minimum version would mean editing every schedule. The user variables in rows 1 and 2 keep the software name and the minimum version in one place.

### Q: Is an endpoint on exactly the minimum version compliant?

> Yes. `Compliant` means the lowest installed version is equal to or higher than the minimum. Missing parts count as `0`, so `131.0` equals `131.0.0.0`.

### Q: What happens when the software is installed more than once?

> Every install is compared, and the lowest version decides the status. The custom field adds the number of installs, such as `Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)`, and the Script Log lists each install with its location, such as `Machine 64-bit` or `User CONTOSO/jdoe`.

### Q: What does `Review` mean?

> A matching Programs and Features entry has no readable version, and no other install is below the minimum. Check the software on the endpoint. The task cannot tell whether that install meets the minimum.

### Q: How do I raise an alert or a ticket for endpoints below the minimum?

> Create a Custom Field monitor on `MinVer_<Software>` with the condition `Contains` `Below Minimum`. Custom field monitors only fire when the value changes.

### Q: How do I list the endpoints that need review or do not have the software?

> Create another dynamic group on `MinVer_<Software>` with `Contains any of` `Review` or `Not Installed`.

### Q: Troubleshooting: the custom field is not updated or shows an unexpected value

> 1. Open the task history of the endpoint. A failed run shows `Software Minimum Version Audit failed.` followed by the reason, and leaves the custom field unchanged.
> 2. `The SoftwareName user variable is not set` or `The MinimumVersion user variable is not set`: rows 1 and 2 still hold `ChangeMe`, or the variable names are not exactly `SoftwareName` and `MinimumVersion`.
> 3. `is not a version`: the minimum version has letters or spaces. Use numbers separated by dots only.
> 4. `Not Installed` on an endpoint that has the software: the display name in row 1 does not match Programs and Features. Compare it with Programs and Features on that endpoint, or use `*` for the part that changes. Software installed for one user only is found only while that user is signed in.
> 5. The custom field is empty: the `Set Custom Field` row of the task copy points to another custom field, or its value is not exactly `@swcheck:status@`.
> 6. The log file on the endpoint lists every step: `C:\ProgramData\_Automation\Script\Software-Minimum-Version-Audit\Software-Minimum-Version-Audit-log.txt`.

## Changelog

### 2026-12-17

- Initial version of the document
