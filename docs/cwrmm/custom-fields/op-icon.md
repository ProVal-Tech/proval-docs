---
id: '8f2ad018-46cf-4012-b873-f9085c9c3bd3'
slug: /8f2ad018-46cf-4012-b873-f9085c9c3bd3
title: 'OP_Icon'
title_meta: 'OP_Icon'
keywords: ['reboot-prompts', 'reboot', 'icon', 'branding', 'company']
description: 'Company-level icon shown in the title bar of the reboot prompts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the icon shown in the title bar of every reboot prompt for the company. Enter a URL, a local path or a UNC path to a PNG, JPEG, GIF, BMP, WebP, ICO or SVG image. Leave it empty to use the `Icon` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Show_Icon_On_Taskbar](/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc)
- [Custom Field: OP_Header_Image](/docs/ff39e515-6ea0-467f-b8fc-def73e3751a6)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Icon | Company-level icon shown in the title bar of the reboot prompts. | `Company` | `Text Box` | Enter a URL, local path or UNC path to the image. Leave blank for no icon. |  | `Yes` |

:::note

Invoke-RebootWithPrompt copies the image to the endpoint as SYSTEM, so the user doesn't need access to the source. When the source can't be reached, the copy from an earlier run is used. To show the icon on the taskbar as well, set [OP_Show_Icon_On_Taskbar](/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc) to `Enable` and use an `.ico` or `.png` image.

The value reaches the script inside single quotes, so type a single quote twice, for example `Dont`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
