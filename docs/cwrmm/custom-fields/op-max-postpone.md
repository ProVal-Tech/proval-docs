---
id: '6eadee07-9850-4dee-8a3f-96f3623f6853'
slug: /6eadee07-9850-4dee-8a3f-96f3623f6853
title: 'OP_Max_Postpone'
title_meta: 'OP_Max_Postpone'
keywords: ['reboot-prompts', 'reboot', 'postpone', 'prompt-count', 'company']
description: 'Company-level total number of reboot prompts, including the final prompt where the user schedules the restart.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the total number of reboot prompts for the company, including the final prompt where the user schedules the restart. The prompts before the final one can be postponed, so `4` gives three prompts the user can postpone, then the final prompt. Leave it empty to use the `MaxPostpone` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `4`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Interval_Minutes](/docs/1b092582-a7e4-4b8e-8380-8b77a74e6c21)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Max_Postpone | Company-level total number of reboot prompts, including the final prompt where the user schedules the restart. | `Company` | `Text Box` | Enter a whole number from 0 to 9999. Leave blank to use the default of 4: three prompts the user can postpone, then the final prompt. |  | `Yes` |

:::note

Enter a whole number from 0 to 9999. Anything else is ignored, and the task parameter is used. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/6eadee07-9850-4dee-8a3f-96f3623f6853/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
