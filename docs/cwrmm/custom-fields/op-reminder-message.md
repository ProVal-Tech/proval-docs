---
id: 'ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029'
slug: /ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029
title: 'OP_Reminder_Message'
title_meta: 'OP_Reminder_Message'
keywords: ['reboot-prompts', 'reboot', 'reminder', 'message', 'company']
description: 'Company-level message of the reminder shown before the restart starts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the message of the reminder shown before the restart. When neither the field nor the parameter is set, users see the built-in message in English or Dutch. Leave it empty to use the `ReminderPromptMessage` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Reminder_Title](/docs/dcb0f61c-647d-4484-aa6d-31d69c6da5b5)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Reminder_Message | Company-level message of the reminder shown before the restart starts. | `Company` | `Text Area` | Enter the message, which can use variables such as %ScheduledRebootTime% and %MinutesUntilReboot%. Press Enter or type \n for a line break. Type a single quote twice. Leave blank to use the built-in English or Dutch message. |  | `Yes` |

:::note

Press Enter or type `\n` for a line break. Use `%ScheduledRebootTime%` for the restart time, shown in the format set by [OP_Time_Format](/docs/50a29e4b-08cd-44bd-b991-febee076cc39), and `%MinutesUntilReboot%` for the minutes left. The [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#substitution-variables) document lists every variable.

The value reaches the script inside single quotes, so type a single quote twice, for example `Dont`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
