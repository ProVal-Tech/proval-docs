---
id: '889a43c6-0f9f-4e53-972c-c72d99e0e2dc'
slug: /889a43c6-0f9f-4e53-972c-c72d99e0e2dc
title: 'OP_Show_Icon_On_Taskbar'
title_meta: 'OP_Show_Icon_On_Taskbar'
keywords: ['reboot-prompts', 'reboot', 'taskbar', 'icon', 'branding', 'company']
description: 'Company-level setting that shows the OP_Icon image as the taskbar icon of the reboot prompts instead of the OmniPrompt icon.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Shows the [OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3) image as the taskbar icon of every reboot prompt, in place of the OmniPrompt icon. Leave it empty to use the `ShowIconOnTaskbar` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `Disable`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Show_Icon_On_Taskbar | Company-level setting that shows the OP_Icon image as the taskbar icon of the reboot prompts instead of the OmniPrompt icon. | `Company` | `Dropdown` | `String` | `Enable`, `Disable` | Select Enable to show the icon on the taskbar. The image must be an .ico or .png file. Leave blank to use the default, Disable. |  | `Yes` |

:::note

Has no effect without [OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3). The image must be an `.ico` or `.png` file. With any other type, the OmniPrompt icon is kept.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
