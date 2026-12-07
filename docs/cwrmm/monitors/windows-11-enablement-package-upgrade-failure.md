---
id: '3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd'
slug: /3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd
title: 'Windows 11 Enablement Package - Upgrade Failure'
title_meta: 'Windows 11 Enablement Package - Upgrade Failure'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'failure', 'complex-monitor', 'ticket']
description: 'Complex monitor that creates a ticket when the last Windows 11 enablement package upgrade on an endpoint failed and EP_Enable_Upgrades ends in with Tickets. The ticket closes when a later run succeeds.'
tags: ['monitoring', 'ticketing', 'upgrade', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

The **Windows 11 Enablement Package - Upgrade Failure** monitor checks the endpoints in the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group every hour and creates a ticket when the last enablement package upgrade failed. Tickets are only created for endpoints where [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4), or its site or endpoint override, ends in `with Tickets`, for example `25H2 and 26H2 with Tickets`.

It reports on the runs of the [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) and [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) tasks, manual runs included. A run that was skipped, because the upgrade isn't turned on or the endpoint was outside its installation window, never creates a ticket.

### How it works

1. **Check.** The monitor only runs its script on endpoints where [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) is `Yes`. Every hour, the script reads the Windows version and the table of the upgrade that applies to it:
   - Windows 11 24H2: the `Windows11To25H2CWRMM` table of the 24H2 To 25H2 task.
   - Windows 11 25H2: the `Windows11To26H2CWRMM` table of the 25H2 To 26H2 task.
2. **Detect.** The output contains **Upgrade Failed** when the last run of that task failed, and EP_Enable_Upgrades ended in `with Tickets` when the task last read it. CW RMM monitor scripts can't read custom fields, so the task saves that choice on the endpoint. The output includes the failure message, so the ticket shows the reason.
3. **Resolve.** The output turns **Healthy** and the ticket closes when a later run of the task succeeds, when the endpoint moves to a newer version, or when the task reads an EP_Enable_Upgrades value without `with Tickets`. The upgrade monitor runs the task again 7 days after the failed run.

| Script Output | Meaning |
| --- | --- |
| `Upgrade Failed: The upgrade of <endpoint> from Windows 11 <version> to <version> failed at <time> (<Standard or ManualRun> run). <failure message> The next attempt can start after <time>.` | The last upgrade failed and tickets are turned on. A ticket is created. |
| `Healthy: The last upgrade from Windows 11 <version> to <version> did not fail (result <result>).` | The last upgrade didn't fail, or none has run. |
| `Healthy: The last upgrade from Windows 11 <version> to <version> failed at <time>, but EP_Enable_Upgrades did not end in with Tickets when the task last read it.` | The upgrade failed, but tickets are turned off for the endpoint. |
| `Healthy: No enablement package upgrade applies to this endpoint (build <build>, edition <edition>, installation type <type>).` | The endpoint doesn't run Windows 11 24H2 or 25H2, or runs an LTSC edition. |
| `Unknown: ...` | The Windows version or the Strapper module can't be read. No ticket is created, and the next check tries again. |

**Requirements:** Windows 11 24H2 or 25H2, PowerShell 5.1, internet access to install the Strapper module the first time, and the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution scheduled on Windows 11 endpoints.

## Dependencies

- [Group: Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Custom Field: Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf)
- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## Target

This monitor targets the `Windows 11 Enablement Package Upgrade` device group, which holds the Windows 11 workstations where an enablement package upgrade is turned on.

![Image1](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image1.webp)

## Monitor Setup Path

- **Monitors Path:** `ENDPOINTS` ➞ `Alerts` ➞ `Monitors`
- **Action:** `Create Monitor`

## Monitor Creation

### Description

- **Name:** `Windows 11 Enablement Package - Upgrade Failure`
- **Description:**

```PlainText
Runs every hour on Windows 11 endpoints marked compatible by the Windows 11 Compatible custom field. Creates a ticket when the last enablement package upgrade on the endpoint failed and EP_Enable_Upgrades ends in with Tickets. The ticket closes when a later run succeeds, the endpoint moves to a newer version, or tickets are turned off.
```

- **Type:** `Complex`
- **Severity:** `Critical Non-Impact Alerts`
- **Family:** `Patch Management`

![Image2](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image2.webp)

## Conditions

The conditions are two inner blocks in one outer block, joined by **AND** (**Match ALL conditions at this level**). The script output only counts on endpoints where Windows 11 Compatible is `Yes`.

**Logic:** `Condition 1` `AND` `Condition 2`

### Condition 1: Custom Field

- **Custom Field Type:** `Dropdown`
- **Custom Field Name:** `Windows 11 Compatible`
- **Operator:** `Contains`
- **Logical Operator:** `AND`
- **Expected value:** `Yes`

![Image3](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image3.webp)

### AND

Click **+ Add inner block** below Condition 1 to add Condition 2, and select `AND` for **Match ALL conditions at this level**.

### Condition 2: Script

- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/windows-11-enablement-package-upgrade-failure/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Upgrade Failed`
- **Escalate ticket on script failure:** `False`

![Image4](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image4.webp)

### Add Automation

- **Run Automated Task:** `None`

## Ticket Resolution

Turn on **Automatically resolve**, then select `Script` from the dropdown of the block. The resolution block runs the same script as Condition 2 and closes the ticket once the output contains `Healthy`.

- **Automatically resolve:** `Enabled`
- **Condition:** `Script`
- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/windows-11-enablement-package-upgrade-failure/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Healthy`
- **Escalate ticket on script failure:** `False`

![Image5](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image5.webp)

:::note

Paste the same script as in Condition 2. The script reports `Healthy` once a later run of the upgrade task succeeds, the endpoint moves to a newer version, or the task reads an EP_Enable_Upgrades value without `with Tickets`.

:::

## Monitor Output

- **Output:** `Generate Ticket`

![Image6](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image6.webp)

## Completed Monitor

![Image7](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image7.webp)

## Ticketing

The ticket holds the script output, which names the endpoint, the upgrade, the run that failed and the reason.

**Example ticket subject:**

```PlainText
  Windows 11 Enablement Package - Upgrade Failure on DevWin11Admin (DevWin11Admin) at Site ProVal - Development / Priority - Medium
```

**Example ticket body:**

```PlainText
  Alert Family: Patch Management

  Alert Name: Windows 11 Enablement Package - Upgrade Failure

  This issue observed at 2026-12-07 16:24:44

  Company Name: ProVal - Development

  Site Name: ProVal - Development

  Resource Name: DevWin11Admin (DevWin11Admin)

  Description:
  Upgrade Failed: The upgrade of DevWin11Admin from Windows 11 24H2 to 25H2 failed at 2026-12-07 16:19:44 (Standard run). Failure: Build 26100.4652 is older than the required 26100.5074. Install KB5064081 or any later cumulative update for Windows 11 version 24H2, then run this script again. The next attempt can start after 2026-12-14 16:19:44.
```

**What to do:**

1. Read the failure message. Most failures name the fix, such as a missing monthly update or a safeguard hold.
2. Fix the cause, then run the upgrade task on the endpoint with `ManualRun` turned on, or wait for the monitor to try again after the date in the ticket.
3. The ticket closes on its own once a run succeeds.

**Example Ticket:**

![Image8](../../../static/img/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd/image8.webp)

## Changelog

### 2026-12-07

- Initial version of the document
