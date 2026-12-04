---
id: '50a29e4b-08cd-44bd-b991-febee076cc39'
slug: /50a29e4b-08cd-44bd-b991-febee076cc39
title: 'OP_Time_Format'
title_meta: 'OP_Time_Format'
keywords: ['reboot-prompts', 'reboot', 'time-format', '12-hour', '24-hour', 'company']
description: 'Company-level clock format of the date and time picker on the final prompt and of the restart time on the reminder.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the clock format of the date and time picker on the final prompt, and of the restart time on the reminder. Leave it empty to use the `TimeFormat` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `24Hour`.

| Option | Clock |
|---|---|
| `24Hour` | 24-hour time, for example `14:30`. |
| `12Hour` | 12-hour time, for example `2:30 PM`. |
| `Auto` | The time format of the logged-in user in Windows. 24-hour time when it can't be read. |

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Time_Format | Company-level clock format of the date and time picker on the final prompt and of the restart time on the reminder. | `Company` | `Dropdown` | `String` | `24Hour`, `12Hour`, `Auto` | Select 24Hour, 12Hour, or Auto to follow the time format of the logged-in user. Leave blank to use 24Hour. |  | `Yes` |

:::note

A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/50a29e4b-08cd-44bd-b991-febee076cc39/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
