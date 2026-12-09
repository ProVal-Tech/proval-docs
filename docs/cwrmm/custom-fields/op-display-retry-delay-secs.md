---
id: 'fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3'
slug: /fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3
title: 'OP_Display_Retry_Delay_Secs'
title_meta: 'OP_Display_Retry_Delay_Secs'
keywords: ['reboot-prompts', 'reboot', 'retry', 'delay', 'company']
description: 'Company-level number of seconds between attempts to display a reboot prompt.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many seconds to wait between attempts to display a reboot prompt. Leave it empty to use the `PromptDisplayRetryDelay` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `30`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Display_Retry_Count](/docs/ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Display_Retry_Delay_Secs | Company-level number of seconds between attempts to display a reboot prompt. | `Company` | `Text Box` | Enter a whole number from 0 to 600. Leave blank to use the default of 30. |  | `Yes` |

:::note

Enter a whole number from 0 to 600. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
