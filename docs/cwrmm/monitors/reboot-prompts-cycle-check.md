---
id: 'eb21bed4-fa1e-43be-b45e-f9a1aa769931'
slug: /eb21bed4-fa1e-43be-b45e-f9a1aa769931
title: 'Reboot Prompts - Cycle Check'
title_meta: 'Reboot Prompts - Cycle Check'
keywords: ['reboot', 'restart', 'reboot-prompt', 'monitor', 'autofix', 'strapper']
description: 'Checks every hour whether the reboot prompts need starting, whether the endpoint has restarted, or whether the prompts stopped, and runs the Reboot Prompts - Start and Track task as its autofix. Creates no tickets.'
tags: ['monitoring', 'reboot', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

The **Reboot Prompts - Cycle Check** monitor checks the endpoints in the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group every hour. It decides whether the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task has to run, and runs it as its autofix when it does: to start the prompts, to report that the endpoint has restarted, or to start the prompts again after they stopped without a restart. It doesn't create tickets.

The monitor doesn't read custom fields. It reads what the task and [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) stored on the endpoint, so it needs no configuration of its own.

### How it works

1. **Check.** Every hour, the script reads the start time the task recorded, the last restart time, the scheduled tasks of Invoke-RebootWithPrompt, and the state Invoke-RebootWithPrompt stored. The Strapper module is installed first when it's missing.
2. **Detect.** The first of these that applies decides the output:
   - No start time is recorded, so the prompts haven't been started. **Action Required**: the task starts them.
   - The endpoint restarted after the start time. **Action Required**: the task writes `Completed` to [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) and sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Disable`.
   - The prompt task or the reschedule task of Invoke-RebootWithPrompt exists. **Healthy**: the prompts are running.
   - Invoke-RebootWithPrompt requested a restart after the start time, and the restart delay plus 60 minutes hasn't passed. **Healthy**: the restart is pending. The delay is the larger of the `DelayAfterFinalPrompt` value the prompts started with and 600 seconds.
   - Otherwise. **Action Required**: the prompts stopped without a restart, and the task starts them again.
3. **Resolve.** Once the task sets OP_Enable_Reboot_Prompts to `Disable`, the endpoint leaves the group and the monitor stops checking it. If the group hasn't updated yet at the next check, the task finds the field set to `Disable` and starts nothing.

| Script Output | Meaning |
| --- | --- |
| `Action Required: Reboot prompts have not been started on this machine.` | The prompts need starting. The task runs. |
| `Action Required: The machine restarted at <time>, after reboot prompts started at <time>.` | The request is complete. The task runs to report it and turn the prompts off. |
| `Action Required: Reboot prompts started at <time> stopped without a restart.` | The prompts stopped, for example because their scheduled task was removed. The task runs to start them again. |
| `Action Required: The Strapper module could not be installed or imported, so the reboot prompt state cannot be read.` | The stored state can't be read. The task runs and installs Strapper. |
| `Healthy: Reboot prompts started at <time> are in progress.` | The prompts are running. Nothing to do. |
| `Healthy: Reboot prompts started at <time> requested a restart at <time>, which has not happened yet.` | A restart is pending. Nothing to do, so the reminder on the user's screen isn't interrupted. |

**Requirements:** Windows 10 or 11, PowerShell 5.1, and internet access to install the Strapper module the first time.

## Dependencies

- [Group: Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)
- [Custom Field: OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4)
- [PowerShell: Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)

## Target

This monitor targets the `Reboot Prompts Enabled` device group, which holds the Windows 10 and 11 workstations where OP_Enable_Reboot_Prompts is set to `Enable`.

![Image1](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image1.webp)

## Monitor Setup Path

- **Monitors Path:** `ENDPOINTS` ➞ `Alerts` ➞ `Monitors`
- **Action:** `Create Monitor`

## Monitor Creation

### Description

- **Name:** `Reboot Prompts - Cycle Check`
- **Description:**

```PlainText
Runs every hour on the Reboot Prompts Enabled group and checks whether reboot prompts are running on the endpoint and whether it has restarted since they started. When the output contains Action Required, it runs the Reboot Prompts - Start and Track task to start the prompts, restart a prompt cycle that stopped without a restart, or report a completed restart.
```

- **Type:** `Script`
- **Severity:** `Others`
- **Family:** `Desktop Health`

![Image2](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image2.webp)

## Conditions

- **Run script on:** `Schedule`
- **Repeat every:** `1` `Hour(s)`
- **Script Language:** `PowerShell`
- **Use Generative AI Assist for script creation:** `False`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/monitors/reboot-prompts-cycle-check/script.ps1)

- **Criteria:** `Contains`
- **Operator:** `AND`
- **Script Output:** `Action Required`
- **Escalate ticket on script failure:** `Disabled`
- **Add Automation:** [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)

![Image3](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image3.webp)

:::note

Create the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task before the monitor, so it can be selected in **Add Automation**. The monitor does nothing useful without it.

:::

## Ticket Resolution

- **Automatically Resolve:** `Disabled`

![Image4](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image4.webp)

## Monitor Output

- **Output:** `Do not Generate Ticket`

![Image5](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image5.webp)

## Completed Monitor

![Image6](../../../static/img/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931/image6.webp)

## Changelog

### 2026-12-04

- Initial version of the document
