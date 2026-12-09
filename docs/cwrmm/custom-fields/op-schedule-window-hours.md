---
id: 'ef76591a-b43d-4f56-ba0f-a57e7c413d2b'
slug: /ef76591a-b43d-4f56-ba0f-a57e7c413d2b
title: 'OP_Schedule_Window_Hours'
title_meta: 'OP_Schedule_Window_Hours'
keywords: ['reboot-prompts', 'reboot', 'schedule-window', 'final-prompt', 'company']
description: 'Company-level number of hours ahead the user can schedule the restart on the final prompt.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many hours ahead the user can schedule the restart on the final prompt, counted from when the prompt opens. The built-in final prompt message shows it through `%ScheduleWindowHours%`. Leave it empty to use the `ScheduleWindowHours` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `48`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Strict_Date](/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f)
- [Custom Field: OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Schedule_Window_Hours | Company-level number of hours ahead the user can schedule the restart on the final prompt. | `Company` | `Text Box` | Enter a whole number from 1 to 720. Leave blank to use the default of 48. |  | `Yes` |

:::note

Enter a whole number from 1 to 720. A later time typed into the calendar is moved to the end of the window. To offer only times inside the window, set [OP_Strict_Date](/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f) to `Enable`. A custom [OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf) should use `%ScheduleWindowHours%`, or it keeps whatever number it was written with. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
