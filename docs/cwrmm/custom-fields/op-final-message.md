---
id: 'cf9921b2-e220-4a77-85dd-6b62636a7abf'
slug: /cf9921b2-e220-4a77-85dd-6b62636a7abf
title: 'OP_Final_Message'
title_meta: 'OP_Final_Message'
keywords: ['reboot-prompts', 'reboot', 'message', 'final-prompt', 'company']
description: 'Company-level message of the final prompt, where the user schedules the restart.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the message of the final prompt, where the user schedules the restart. When neither the field nor the parameter is set, users see the built-in message in English, or in Dutch when their display language is Dutch. Leave it empty to use the `FinalPromptMessage` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Title](/docs/9340ad17-2c80-40e3-8182-5e94aaeba04d)
- [Custom Field: OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Final_Message | Company-level message of the final prompt, where the user schedules the restart. | `Company` | `Text Area` | Enter the message, which can use variables such as %ScheduleWindowHours% and %FinalTimeoutMinutes%. Press Enter or type \n for a line break. Type a single quote twice. Leave blank to use the built-in English or Dutch message. |  | `Yes` |

:::note

Press Enter or type `\n` for a line break. Use `%ScheduleWindowHours%` for the scheduling window and `%FinalTimeoutMinutes%` for the time left, so the message stays right when [OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b) or [OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841) change. The [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#substitution-variables) document lists every variable.

The value reaches the script inside single quotes, so type a single quote twice, for example `Dont`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
