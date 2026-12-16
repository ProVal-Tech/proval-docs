---
id: '7211d247-e982-4589-b5ee-2dd25a92dc92'
slug: /7211d247-e982-4589-b5ee-2dd25a92dc92
title: 'Software Version Enforcement'
title_meta: 'Software Version Enforcement'
keywords: ['software', 'winget', 'update', 'install', 'latest-version', 'script-monitor', 'autofix']
description: 'Script monitor that checks the endpoints of the Software Version Enforcement group every hour and runs the Software Version Enforcement [Winget] task as its autofix when a listed application needs an update or an install, or the saved settings need reading again. Creates no tickets.'
tags: ['monitoring', 'software', 'update', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

The **Software Version Enforcement** monitor checks the endpoints in the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group every hour. It decides whether the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task has to run, and runs it as its autofix when it does. Endpoints where every listed application is current are left alone. It doesn't create tickets.

CW RMM monitor scripts can't read custom fields or task parameters. The script reads what the task saved on the endpoint instead: the merged application list, the `InstallationWindow` default, and the result of every application at the last run. When those settings are more than 24 hours old, the monitor runs the task to read them again and to check for new versions. The script doesn't run winget.

### How it works

1. **Check.** Every hour, the script reads the state the task saved under `HKLM\SOFTWARE\ProVal\SoftwareVersionEnforcement`, and the versions in the 64-bit and 32-bit Uninstall registry keys.
2. **Detect.** The first of these that applies decides the output:
   - A task run started less than 3 hours ago and hasn't finished. **Healthy**.
   - The task has never read the settings on this endpoint, or read them more than 24 hours ago. **Action Required**: the task reads them again, checks every application with winget, and updates what is due inside the installation window.
   - The saved state can't be read. **Action Required**: the task saves it again.
   - No applications are listed for the endpoint. **Healthy**.
   - An application needs the task, and the local time is inside the installation window. **Action Required**. An application needs the task when:
     - the last check found an update, or a missing `+` application, and the version hasn't moved up since; or
     - the application was current at the last check, and its version has gone down since; or
     - a `+` application was current at the last check, and has been uninstalled since.
   - An application needs the task, but the local time is outside the installation window. **Healthy**.
   - The only applications that need the task failed, or wait for a restart, less than `RetryHours` ago. **Healthy**.
   - Otherwise. **Healthy**: every listed application is current, or isn't installed where only updates are requested.
3. **Resolve.** After the task runs, it saves the new result of every application, and the next check reports **Healthy** until an application is due again.

The script compares each version in the Uninstall keys with the version saved at the last check. It never compares a registry version with a winget version, so applications whose registry version looks different from their winget version can't make the task run again and again.

| Script Output | Meaning |
| --- | --- |
| `Action Required: The Software Version Enforcement settings were never read on this endpoint, so the task has to read them. Checked at <time>.` | The task hasn't run on the endpoint yet. It runs, reads the lists, and updates the applications that are due. |
| `Action Required: The Software Version Enforcement settings were last read at <time> UTC, so the task has to read them again and check for new versions. Checked at <time>.` | The daily settings read. The task runs, and on endpoints that are current it changes nothing. |
| `Action Required: <n> package(s) need the task: <id> (<installed> -> <target>); ... The local time is inside the installation window (<window>). Checked at <time>.` | An update or an install is due. The task runs. |
| `Action Required: The saved package state could not be read, so the task has to save it again. Reason: <reason> Checked at <time>.` | The task runs and saves the state again. |
| `Healthy: A Software Version Enforcement task run started at <time> UTC and has not finished yet.` | A run is in progress. |
| `Healthy: <n> package(s) wait for the installation window (<window>): <id> (<installed> -> <target>). Checked at <time>.` | Due, outside the installation window. |
| `Healthy: Nothing to do until a retry is due. Waiting for a retry: <id> (<details>, next attempt after <time> UTC). Settings read at <time> UTC.` | Failed or restart-pending applications wait for `RetryHours`. |
| `Healthy: All <n> listed package(s) are up to date, or not installed where only updates are requested (settings read at <time> UTC).` | Nothing to do. |
| `Healthy: No packages are listed for this endpoint (settings read at <time> UTC).` | For example, the endpoint field is `-*`. |
| `Unknown: The Software Version Enforcement check failed. Reason: <reason>` | The script itself failed. Nothing runs. The next check tries again. |

Every `Action Required` output ends with the time of the check. CW RMM raises a custom monitor alert only when the output changes, so the time keeps each hourly output new while an application is due.

**Requirements:** Windows 10 or 11 and PowerShell 5.1. The monitor script itself needs no internet access.

:::note

A change to a list, or to the `InstallationWindow` default, reaches the monitor the next time the task runs, at the latest 24 hours after the previous run. To apply a change on an endpoint straight away, run the task on it with every parameter at its default value.

:::

## Dependencies

- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)
- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)

## Target

This monitor targets the `Software Version Enforcement` device group, which holds the Windows workstations with an application list at the company, site or endpoint level.

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image-2.webp)

## Monitor Setup Path

- **Monitors Path:** `ENDPOINTS` ➞ `Alerts` ➞ `Monitors`
- **Action:** `Create Monitor`

## Monitor Creation

### Description

- **Name:** `Software Version Enforcement`
- **Description:**

```PlainText
Runs every hour on the Software Version Enforcement group. Compares the installed version of every application listed in SVE_Software_List with the result the task saved at its last check, and checks the installation window. When the output contains Action Required, it runs the Software Version Enforcement [Winget] task to update or install the applications that are due, or to read the settings again after 24 hours. Endpoints that are current are left alone.
```

- **Type:** `Script`
- **Severity:** `Others`
- **Family:** `Patch Management`

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image-3.webp)

## Conditions

- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/software-version-enforcement/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Action Required`
- **Escalate ticket on script failure:** `Disabled`
- **Add Automation:** [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)

:::note

Create the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task before the monitor, so it can be selected in **Add Automation**. The monitor runs the task with its default parameter values, so keep `ManualRun` turned off by default on the task.

:::

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image-4.webp)

## Ticket Resolution

- **Automatically Resolve:** `Disabled`

## Monitor Output

- **Output:** `Do not Generate Ticket`

## Changelog

### 2026-12-15

- Initial version of the document