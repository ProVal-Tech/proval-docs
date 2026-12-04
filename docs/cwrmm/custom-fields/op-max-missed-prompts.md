---
id: '571c4224-fb5f-4df6-8d4b-98d5bd67bd53'
slug: /571c4224-fb5f-4df6-8d4b-98d5bd67bd53
title: 'OP_Max_Missed_Prompts'
title_meta: 'OP_Max_Missed_Prompts'
keywords: ['reboot-prompts', 'reboot', 'missed-prompts', 'forced-restart', 'company']
description: 'Company-level number of prompt attempts in a row that can be missed because the endpoint was locked or nobody was logged in, before the restart is forced without a prompt.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many prompts in a row can be missed, because the endpoint was locked or nobody was logged in, before the restart is forced without a prompt. `0` never forces it. The count starts again as soon as a user is found at an unlocked desktop. Leave it empty to use the `MaxMissedPromptsBeforeForce` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `0`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1)
- [Custom Field: OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Max_Missed_Prompts | Company-level number of prompt attempts in a row that can be missed because the endpoint was locked or nobody was logged in, before the restart is forced without a prompt. | `Company` | `Text Box` | Enter a whole number from 0 to 999. 0 never forces the restart. Leave blank to use the default of 0. |  | `Yes` |

:::note

A prompt that failed to appear doesn't count as missed. The forced restart waits while an installation is running, and inside suppressed times unless [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) is `Enable`.

Enter a whole number from 0 to 999. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
