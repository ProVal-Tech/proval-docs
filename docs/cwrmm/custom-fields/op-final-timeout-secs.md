---
id: 'c465623a-d457-40b7-86af-435b8999f841'
slug: /c465623a-d457-40b7-86af-435b8999f841
title: 'OP_Final_Timeout_Secs'
title_meta: 'OP_Final_Timeout_Secs'
keywords: ['reboot-prompts', 'reboot', 'timeout', 'final-prompt', 'company']
description: 'Company-level number of seconds the final prompt stays open before the restart is scheduled without the user.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many seconds the final prompt stays open for the user to schedule the restart. When it closes without an answer, a reminder shows the restart time, and the endpoint restarts [OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00) seconds later. Leave it empty to use the `FinalPromptTimeout` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `900`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00)
- [Custom Field: OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Final_Timeout_Secs | Company-level number of seconds the final prompt stays open before the restart is scheduled without the user. | `Company` | `Text Box` | Enter a whole number from 1 to 99999. Leave blank to use the default of 900. |  | `Yes` |

:::note

Enter a whole number from 1 to 99999. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/c465623a-d457-40b7-86af-435b8999f841/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
