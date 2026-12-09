---
id: '148a3117-79ed-43f3-a8cc-69a1d1299d6f'
slug: /148a3117-79ed-43f3-a8cc-69a1d1299d6f
title: 'OP_Strict_Date'
title_meta: 'OP_Strict_Date'
keywords: ['reboot-prompts', 'reboot', 'strict-date', 'final-prompt', 'company']
description: 'Company-level setting that shows the date on the final prompt as a list limited to the scheduling window instead of a calendar.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Shows the date on the final prompt as a list instead of a calendar. The date and time lists then only offer times inside [OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b), so nothing later can be picked. Leave it empty to use the `StrictDate` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `Disable`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Strict_Date | Company-level setting that shows the date on the final prompt as a list limited to the scheduling window instead of a calendar. | `Company` | `Dropdown` | `String` | `Enable`, `Disable` | Select Enable to offer only dates and times inside the OP_Schedule_Window_Hours window. Leave blank to use the default, Disable, which shows a calendar. |  | `Yes` |

:::note

With `Disable`, the calendar is shown. Its popup only offers dates inside the window, but a later date can be typed into it, and is then moved to the end of the window. The [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#final-prompt-date-selection) document shows both. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
