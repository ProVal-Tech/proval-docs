---
id: 'b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907'
slug: /b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907
title: 'OP_Suppress_Time_Window'
title_meta: 'OP_Suppress_Time_Window'
keywords: ['reboot-prompts', 'reboot', 'suppress', 'business-hours', 'company']
description: 'Company-level time window in which no reboot prompts are shown. Does not apply to a restart the user scheduled on the final prompt.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets a daily time window in which no reboot prompts are shown for the company, in 24-hour `HHmm-HHmm` format. The window can cross midnight, so `1800-0800` keeps prompts inside 8:00 AM to 6:00 PM. A prompt due inside the window is tried again after the prompt interval. Leave it empty to use the `SuppressPopupTimeWindows` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832)
- [Custom Field: OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Suppress_Time_Window | Company-level time window in which no reboot prompts are shown. Does not apply to a restart the user scheduled on the final prompt. | `Company` | `Text Box` | Enter the window in 24-hour HHmm-HHmm format, for example 1800-0900. Leave blank to allow prompts at any time. |  | `Yes` |

:::note

A restart the user scheduled on the final prompt still happens at the chosen time. Restarts from [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) and [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) also wait for the window to end, unless [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) is `Enable`.

Enter exactly four digits, a dash and four digits. Anything else is ignored. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
