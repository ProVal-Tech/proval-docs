---
id: 'ad5e673c-8f5f-4431-9710-df812ef83832'
slug: /ad5e673c-8f5f-4431-9710-df812ef83832
title: 'OP_Skip_Weekends'
title_meta: 'OP_Skip_Weekends'
keywords: ['reboot-prompts', 'reboot', 'weekends', 'suppress', 'company']
description: 'Company-level setting that skips reboot prompts on Saturdays and Sundays. Does not apply to a restart the user scheduled on the final prompt.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Skips reboot prompts on Saturdays and Sundays for the company. A prompt due on a weekend is tried again after the prompt interval, until a weekday comes. Leave it empty to use the `SkipWeekends` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `Disable`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907)
- [Custom Field: OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Skip_Weekends | Company-level setting that skips reboot prompts on Saturdays and Sundays. Does not apply to a restart the user scheduled on the final prompt. | `Company` | `Dropdown` | `String` | `Enable`, `Disable` | Select Enable to skip reboot prompts on weekends, or Disable to show them. Leave blank to use the default, Disable. |  | `Yes` |

:::note

A restart the user scheduled on the final prompt still happens at the chosen time, even on a weekend. Restarts from [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) and [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) also wait for a weekday, unless [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) is `Enable`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/ad5e673c-8f5f-4431-9710-df812ef83832/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
