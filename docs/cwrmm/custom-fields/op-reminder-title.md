---
id: 'dcb0f61c-647d-4484-aa6d-31d69c6da5b5'
slug: /dcb0f61c-647d-4484-aa6d-31d69c6da5b5
title: 'OP_Reminder_Title'
title_meta: 'OP_Reminder_Title'
keywords: ['reboot-prompts', 'reboot', 'reminder', 'title', 'company']
description: 'Company-level title of the reminder shown before the restart starts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the title of the reminder shown before the restart: 10 minutes before a time the user scheduled, straight away when that time is closer, and after the final prompt times out. When neither the field nor the parameter is set, users see the built-in title in English or Dutch. Leave it empty to use the `ReminderPromptTitle` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Reminder_Message](/docs/ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Reminder_Title | Company-level title of the reminder shown before the restart starts. | `Company` | `Text Box` | Enter the title. Type a single quote twice. Leave blank to use the built-in English or Dutch title. |  | `Yes` |

:::note

The title can use the substitution variables listed in the [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#substitution-variables) document, such as `%MinutesUntilReboot%`.

The value reaches the script inside single quotes, so type a single quote twice, for example `Dont`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/dcb0f61c-647d-4484-aa6d-31d69c6da5b5/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
