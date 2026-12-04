---
id: '1b092582-a7e4-4b8e-8380-8b77a74e6c21'
slug: /1b092582-a7e4-4b8e-8380-8b77a74e6c21
title: 'OP_Interval_Minutes'
title_meta: 'OP_Interval_Minutes'
keywords: ['reboot-prompts', 'reboot', 'interval', 'minutes', 'company']
description: 'Company-level number of minutes between reboot prompts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the number of minutes between reboot prompts for the company. A prompt that was skipped, because the endpoint was locked, nobody was logged in or prompts were suppressed, is tried again after the same interval. Leave it empty to use the `IntervalMinutes` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `240`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Max_Postpone](/docs/6eadee07-9850-4dee-8a3f-96f3623f6853)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Interval_Minutes | Company-level number of minutes between reboot prompts. | `Company` | `Text Box` | Enter a whole number from 1 to 99999. Leave blank to use the default of 240. |  | `Yes` |

:::note

Enter a whole number from 1 to 99999. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/1b092582-a7e4-4b8e-8380-8b77a74e6c21/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
