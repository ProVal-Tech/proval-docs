---
id: '7c47cc74-fd29-4b9e-9905-bdd4e225099e'
slug: /7c47cc74-fd29-4b9e-9905-bdd4e225099e
title: 'Software Version Enforcement - Failure'
title_meta: 'Software Version Enforcement - Failure'
keywords: ['software', 'winget', 'update', 'install', 'failure', 'script-monitor', 'ticket']
description: 'Script monitor that creates a ticket when the last Software Version Enforcement [Winget] run on an endpoint failed, with the reason for each application. The ticket closes when a later run does not fail.'
tags: ['monitoring', 'ticketing', 'software', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

The **Software Version Enforcement - Failure** monitor checks the endpoints in the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group every hour and creates a ticket when the last run of the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task failed. It is optional: create it when the partner wants tickets.

It reports on every run of the task, manual runs and the daily settings reads included. A run fails when winget isn't available, when an application can't be checked, or when an update or install fails.

### How it works

1. **Check.** Every hour, the script reads the result of the last run, which the task saved under `HKLM\SOFTWARE\ProVal\SoftwareVersionEnforcement`. CW RMM monitor scripts can't read custom fields, so the script uses this saved copy of [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) and [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9).
2. **Detect.** The output contains **Update Failed** when the last result is `Failed`. The output includes the details of the run, so the ticket shows which applications failed and why.
3. **Resolve.** The output turns **Healthy** and the ticket closes once a later run doesn't fail. The task runs at least once a day on every endpoint of the group, and the main monitor retries a failed application after `RetryHours`.

| Script Output | Meaning |
| --- | --- |
| `Update Failed: The last Software Version Enforcement run on <endpoint> at <time> failed. <details>` | The last run failed. A ticket is created. |
| `Healthy: The last Software Version Enforcement run at <time> ended with <result>.` | The last run didn't fail. |
| `Healthy: The Software Version Enforcement task has not run on this endpoint yet.` | Nothing to report yet. |
| `Healthy: The Software Version Enforcement task has not finished a run on this endpoint yet.` | Nothing to report yet. |
| `Unknown: The Software Version Enforcement result could not be read. Reason: <reason>` | No ticket is created or closed. The next check tries again. |

**Requirements:** Windows 10 or 11 and PowerShell 5.1.

## Dependencies

- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)
- [Monitor: Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92)
- [Custom Field: SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411)
- [Custom Field: SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9)
- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)

## Target

This monitor targets the `Software Version Enforcement` device group, which holds the Windows workstations with an application list at the company, site or endpoint level.

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image-2.webp)

## Monitor Setup Path

- **Monitors Path:** `ENDPOINTS` ➞ `Alerts` ➞ `Monitors`
- **Action:** `Create Monitor`

## Monitor Creation

### Description

- **Name:** `Software Version Enforcement - Failure`
- **Description:**

```PlainText
Runs every hour on the Software Version Enforcement group. Creates a ticket when the last run of the Software Version Enforcement [Winget] task failed, with the reason for each application. The ticket closes when a later run does not fail.
```

- **Type:** `Script`
- **Severity:** `Critical Non-Impact Alerts`
- **Family:** `Patch Management`

![Image](../../../static/img/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e/image.webp)

## Conditions

- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/software-version-enforcement-failure/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Update Failed`
- **Escalate ticket on script failure:** `Disabled`
- **Add Automation:** `None`

![Image](../../../static/img/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e/image-1.webp)

## Ticket Resolution

Turn on **Automatically resolve**, then select `Script` from the dropdown of the block. The resolution block runs the same script and closes the ticket once the output contains `Healthy`.

- **Automatically resolve:** `Enabled`
- **Condition:** `Script`
- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/software-version-enforcement-failure/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Healthy`
- **Escalate ticket on script failure:** `Disabled`

:::note

Paste the same script as in **Conditions**.

:::

## Monitor Output

- **Output:** `Generate Ticket`

## Ticketing

The ticket holds the script output, which names the endpoint, the time of the run, and the result of each application.

**Example ticket body:**

```PlainText
  Alert Family: Patch Management

  Alert Name: Software Version Enforcement - Failure

  Description:
  Update Failed: The last Software Version Enforcement run on DEV-WIN11-01 at 2026-12-15 14:10:22 failed. Failed: Zoom.Zoom (The application is running (0x8A150101)); Installed: Landis.AttendantPro (1.0.7394.19963); Current: 3; Ignored entries: +SyncUploader (Company)
```

**What to do:**

1. Read the details. Each failed application shows the winget result. `winget 1.6 or later is not available to the SYSTEM account` means App Installer is missing or broken on the endpoint.
2. Fix the cause, then run the task on the endpoint with `ManualRun` turned on, or wait for the monitor to try again after `RetryHours`.
3. The ticket closes on its own once a run doesn't fail.

## Changelog

### 2026-12-15

- Initial version of the document
