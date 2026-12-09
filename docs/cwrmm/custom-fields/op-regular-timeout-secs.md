---
id: 'c1dc9f32-e33c-42aa-9318-ec331879b11a'
slug: /c1dc9f32-e33c-42aa-9318-ec331879b11a
title: 'OP_Regular_Timeout_Secs'
title_meta: 'OP_Regular_Timeout_Secs'
keywords: ['reboot-prompts', 'reboot', 'timeout', 'regular-prompt', 'company']
description: 'Company-level number of seconds a regular reboot prompt stays open before it counts as missed.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many seconds a regular reboot prompt stays open. A prompt that closes without an answer counts as a postponement. Leave it empty to use the `RegularPromptTimeout` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `600`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Regular_Timeout_Secs | Company-level number of seconds a regular reboot prompt stays open before it counts as missed. | `Company` | `Text Box` | Enter a whole number from 1 to 99999. Leave blank to use the default of 600. |  | `Yes` |

:::note

Enter a whole number from 1 to 99999. The first prompt is shown while the task runs, so raise the expected time of the task's first PowerShell row, 1800 seconds, if you raise this value. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/c1dc9f32-e33c-42aa-9318-ec331879b11a/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
