---
id: '7d2e5a6c-ea40-439a-879b-6996b538dcff'
slug: /7d2e5a6c-ea40-439a-879b-6996b538dcff
title: 'Windows 11 Enablement Package - 26H2 Upgrade'
title_meta: 'Windows 11 Enablement Package - 26H2 Upgrade'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'complex-monitor', 'autofix', 'strapper']
description: 'Complex monitor that checks Windows 11 25H2 endpoints marked compatible every hour and runs the Update Windows 11 25H2 To 26H2 [Enablement Package] task as its autofix when the upgrade is due. Creates no tickets.'
tags: ['monitoring', 'upgrade', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

The **Windows 11 Enablement Package - 26H2 Upgrade** monitor checks the endpoints in the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group every hour. On Windows 11 25H2 endpoints that [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) marks as `Yes`, it decides whether the [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) task has to run, and runs it as its autofix when it does. It doesn't create tickets.

CW RMM monitor scripts can't read custom fields or task parameters. The script reads what the task saved on the endpoint instead: whether [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) allowed the upgrade and the `InstallationWindow` default the last time the task read them, and the result of the last upgrade run. When those settings are more than 24 hours old, the monitor runs the task to read them again.

### How it works

1. **Check.** The monitor only runs its script on endpoints where Windows 11 Compatible is `Yes`. Every hour, the script reads the Windows version from the registry and the `Windows11To26H2CWRMM` table the task keeps on the endpoint. The Strapper module is installed first when it's missing.
2. **Detect.** The first of these that applies decides the output. The script also reads the `Windows11To25H2CWRMM` table of the 25H2 task for the 3-day wait:
   - The endpoint isn't a Windows 11 25H2 workstation, or it runs an LTSC edition. **Healthy**: the upgrade doesn't apply.
   - The last run installed the enablement package and the endpoint hasn't restarted since. **Healthy**: the endpoint is left alone until it restarts, whether the run was manual or started by the monitor.
   - The last upgrade run, whatever its result, was less than 7 days ago. **Healthy**: a failed upgrade is tried again 7 days later.
   - The [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) task installed 25H2 on the endpoint less than 3 days ago, manually or through its monitor. **Healthy**: the upgrade to 26H2 waits 3 days. The wait counts from the 25H2 install, not from the restart that completed it.
   - The task has never read the settings on this endpoint, or read them more than 24 hours ago. **Action Required**: the task reads them again, and only upgrades the endpoint if the upgrade is turned on and the local time is inside the installation window.
   - EP_Enable_Upgrades didn't allow the upgrade when the task last read it. **Healthy**.
   - The local time of the endpoint is outside the installation window the task read last. **Healthy**.
   - Otherwise. **Action Required**: the endpoint is ready, and the task upgrades it.
3. **Resolve.** After the task runs, its result is saved on the endpoint, and the next check reports **Healthy** until a restart completes the upgrade or the 7 days pass. Once the endpoint runs 26H2, the monitor reports that the upgrade doesn't apply.

| Script Output | Meaning |
| --- | --- |
| `Action Required: The endpoint is ready for the upgrade to Windows 11 26H2. The local time <time> is inside the installation window <window>.` | The upgrade is due. The task runs and upgrades the endpoint. |
| `Action Required: The upgrade settings were never read on this endpoint, so the task has to read them again.` | The task hasn't run on the endpoint yet. It runs, reads the settings, and upgrades the endpoint only if the upgrade is due. |
| `Action Required: The upgrade settings were last read at <time>, so the task has to read them again.` | The saved settings are more than 24 hours old. The task runs to read them again. |
| `Action Required: The Strapper module could not be installed or imported, so the upgrade state cannot be read.` | The saved state can't be read. The task runs and installs Strapper. |
| `Healthy: The enablement package for Windows 11 26H2 was installed at <time>, and the endpoint has not restarted since. The endpoint is left alone until it restarts.` | A restart is pending. Nothing to do. |
| `Healthy: The last upgrade run at <time> ended with <result>. The next run can start after <time>.` | The task ran less than 7 days ago. |
| `Healthy: The Update Windows 11 24H2 To 25H2 [Enablement Package] task installed Windows 11 25H2 on this endpoint at <time>. The upgrade to Windows 11 26H2 waits until <time>.` | The endpoint moved to 25H2 less than 3 days ago. |
| `Healthy: EP_Enable_Upgrades does not allow the upgrade to Windows 11 26H2 for this endpoint (settings read at <time>).` | The upgrade isn't turned on for the endpoint. |
| `Healthy: The local time <time> is outside the installation window <window> (settings read at <time>).` | The upgrade waits for the installation window. |
| `Healthy: The upgrade from Windows 11 25H2 to 26H2 does not apply to this endpoint (build <build>, edition <edition>, installation type <type>).` | The endpoint doesn't run Windows 11 25H2, or runs an LTSC edition. |
| `Unknown: The Windows version could not be read from the registry, so the upgrade check was skipped.` | Nothing runs. The next check tries again. |

**Requirements:** Windows 11 25H2, PowerShell 5.1, internet access to install the Strapper module the first time, and the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution scheduled on Windows 11 endpoints.

:::note

A change to EP_Enable_Upgrades or to the `InstallationWindow` default reaches the monitor the next time the task runs, at the latest 24 hours after the previous run. To apply a change on an endpoint straight away, run the task on it with every parameter at its default value.

:::

## Dependencies

- [Group: Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Custom Field: Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf)
- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- [Solution: Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## Target

This monitor targets the `Windows 11 Enablement Package Upgrade` device group, which holds the Windows 11 workstations where an enablement package upgrade is turned on.

![Image1](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image1.webp)

## Monitor Setup Path

- **Monitors Path:** `ENDPOINTS` ➞ `Alerts` ➞ `Monitors`
- **Action:** `Create Monitor`

## Monitor Creation

### Description

- **Name:** `Windows 11 Enablement Package - 26H2 Upgrade`
- **Description:**

```PlainText
Runs every hour on Windows 11 endpoints marked compatible by the Windows 11 Compatible custom field. Checks whether the upgrade from Windows 11 25H2 to 26H2 is turned on, whether the endpoint is inside its installation window, and whether a restart, a recent run or the 3-day wait after a 25H2 install is pending. When the output contains Action Required, it runs the Update Windows 11 25H2 To 26H2 [Enablement Package] task.
```

- **Type:** `Complex`
- **Severity:** `Others`
- **Family:** `Patch Management`

![Image2](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image2.webp)

## Conditions

The conditions are two inner blocks in one outer block, joined by **AND** (**Match ALL conditions at this level**). The script output only counts on endpoints where Windows 11 Compatible is `Yes`.

**Logic:** `Condition 1` `AND` `Condition 2`

### Condition 1: Custom Field

- **Custom Field Type:** `Dropdown`
- **Custom Field Name:** `Windows 11 Compatible`
- **Operator:** `Contains`
- **Logical Operator:** `AND`
- **Expected value:** `Yes`

![Image3](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image3.webp)

### AND

Click **+ Add inner block** below Condition 1 to add Condition 2, and select `AND` for **Match ALL conditions at this level**.

### Condition 2: Script

- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/windows-11-enablement-package-26h2-upgrade/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Action Required`
- **Escalate ticket on script failure:** `False`

![Image4](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image4.webp)

### Add Automation

- **Run Automated Task:** [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)

![Image5](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image5.webp)

:::note

Create the [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) task before the monitor, so it can be selected in **Add Automation**. The monitor runs the task with its default parameter values, so keep `ManualRun` turned off by default on the task.

:::

## Ticket Resolution

- **Automatically Resolve:** `Disabled`

![Image6](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image6.webp)

## Monitor Output

- **Output:** `Do not Generate Ticket`

![Image7](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image7.webp)

## Completed Monitor

![Image8](../../../static/img/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff/image8.webp)

## Changelog

### 2026-12-07

- Initial version of the document
