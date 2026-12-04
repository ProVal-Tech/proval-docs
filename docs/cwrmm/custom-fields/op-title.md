---
id: '9340ad17-2c80-40e3-8182-5e94aaeba04d'
slug: /9340ad17-2c80-40e3-8182-5e94aaeba04d
title: 'OP_Title'
title_meta: 'OP_Title'
keywords: ['reboot-prompts', 'reboot', 'title', 'prompt-text', 'company']
description: 'Company-level title of the regular and final reboot prompts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets the title of the regular and final reboot prompts for the company. When neither the field nor the parameter is set, users see the built-in title in English, or in Dutch when their display language is Dutch. Leave it empty to use the `Title` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which is empty by default.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Regular_Message](/docs/b5edef55-3d47-4389-9575-b67078161fc4)
- [Custom Field: OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Title | Company-level title of the regular and final reboot prompts. | `Company` | `Text Box` | Enter the title, which can use variables such as %ComputerName%. Type a single quote twice. Leave blank to use the built-in English or Dutch title. |  | `Yes` |

:::note

The title can use the substitution variables listed in the [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#substitution-variables) document, such as `%ComputerName%`. Custom text is shown as-is in every language.

The value reaches the script inside single quotes, so type a single quote twice, for example `Dont`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/9340ad17-2c80-40e3-8182-5e94aaeba04d/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
