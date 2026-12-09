---
id: 'dd631701-8ff8-43bc-9e46-8f7e797be3c4'
slug: /dd631701-8ff8-43bc-9e46-8f7e797be3c4
title: 'OP_Reboot_Prompt_Status'
title_meta: 'OP_Reboot_Prompt_Status'
keywords: ['reboot-prompts', 'reboot', 'status', 'log', 'endpoint', 'parse']
description: 'Endpoint-level result of the last Reboot Prompts task run: the run time, the status (Initiated, InProgress, Completed, Disabled, Failed or Unknown) and a short log. Written by the task.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Written by the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task every time it runs. Holds the run time, the status and a short log, for example:

```PlainText
2026-12-04 07:30:12 | Initiated | Reboot prompts started at 2026-12-04 07:29:58. Prompts sent: 1 of 4. Next check: 2026-12-04 11:30.
```

The field is only updated when the task runs: when the [monitor](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) starts it to start the prompts, after a restart or after the prompts stopped, or when you run it by hand. While the prompts are running, run the task by hand to update the field. It only reports their progress and starts nothing.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)
- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Reboot_Prompt_Status | Endpoint-level result of the last Reboot Prompts task run: the run time, the status (Initiated, InProgress, Completed, Disabled, Failed or Unknown) and a short log. Written by the task. | `Endpoint` | `Text Area` | Filled in by the Reboot Prompts task. Do not edit. |  | `Yes` |

:::note

The task cuts the text at 999 characters, the most a text area field accepts from a task.

:::

## Statuses

| Status | Meaning | What to do |
|---|---|---|
| `Initiated` | The run started Invoke-RebootWithPrompt, and the prompts are running or a restart was requested. | Nothing. |
| `InProgress` | The prompts were already running, or a restart was already requested. Nothing was started. | Nothing. |
| `Completed` | The endpoint restarted after the prompts started. The task set [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Disable`. | Nothing. |
| `Disabled` | OP_Enable_Reboot_Prompts isn't set to `Enable`, so nothing was started. Seen when the task runs by hand, or just after a completed request. | Set the field to `Enable` to start the prompts. |
| `Failed` | The prompts couldn't be started. The log says why. | See [Common Log Texts](#common-log-texts). The monitor tries again at its next check. |
| `Unknown` | The second script of the task couldn't read the result of the first. | Check the task's script log. |

## Common Log Texts

| Text | What to do |
|---|---|
| `The run stopped before Invoke-RebootWithPrompt finished` | The first script stopped early, for example because the download or the signature check failed. The task's script log shows why. |
| `Invoke-RebootWithPrompt did not write its log` | Security software most likely stopped the script. Allow PowerShell scripts in `C:\ProgramData\_Automation`. |
| `Invoke-RebootWithPrompt exited with code` | The script stopped with an error, which follows in the text. |
| `finished without starting a prompt cycle or requesting a restart` | Check the warnings and errors in the text, and the log in `C:\ProgramData\_Automation\Script\Invoke-RebootWithPrompt`. |
| `Prompt attempt ... failed` | The prompt didn't appear, usually because security software blocked SilentLauncher or OmniPrompt in `C:\ProgramData\_Automation\App`. The prompts are tried again at the next interval. |
| `requested a restart at ..., which has not happened yet` | A restart is pending. Nothing to do. |

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
