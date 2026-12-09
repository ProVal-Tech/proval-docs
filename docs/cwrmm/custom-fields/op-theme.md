---
id: '4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be'
slug: /4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be
title: 'OP_Theme'
title_meta: 'OP_Theme'
keywords: ['reboot-prompts', 'reboot', 'theme', 'dark', 'light', 'company']
description: 'Company-level color theme of the reboot prompts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the color theme of the reboot prompts for the company: `Dark` or `Light`. Leave it empty to use the `Theme` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `Dark`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Theme | Company-level color theme of the reboot prompts. | `Company` | `Dropdown` | `String` | `Dark`, `Light` | Select Dark or Light. Leave blank to use Dark. |  | `Yes` |

:::note

A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
