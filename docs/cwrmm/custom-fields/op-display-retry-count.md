---
id: 'ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4'
slug: /ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4
title: 'OP_Display_Retry_Count'
title_meta: 'OP_Display_Retry_Count'
keywords: ['reboot-prompts', 'reboot', 'retry', 'prompt-display', 'company']
description: 'Company-level number of extra attempts when a reboot prompt fails to display.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many extra attempts are made when a reboot prompt fails to appear, for example because security software blocked it. When every attempt fails, the prompt is tried again at the next interval. Leave it empty to use the `PromptDisplayRetryCount` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `1`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Display_Retry_Delay_Secs](/docs/fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Display_Retry_Count | Company-level number of extra attempts when a reboot prompt fails to display. | `Company` | `Text Box` | Enter a whole number from 0 to 5. Leave blank to use the default of 1. |  | `Yes` |

:::note

A prompt that failed to appear never uses up a postponement. Enter a whole number from 0 to 5. Each attempt can take the prompt timeout plus about two minutes, so raise the expected time of the task's first PowerShell row, 1800 seconds, if you raise this value. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
