---
id: '6bd5c64a-50da-4679-9ab1-dd1b5382fed8'
slug: /6bd5c64a-50da-4679-9ab1-dd1b5382fed8
title: 'OP_Enable_Reboot_Prompts'
title_meta: 'OP_Enable_Reboot_Prompts'
keywords: ['reboot-prompts', 'reboot', 'enable', 'endpoint', 'monitor', 'autofix']
description: 'Endpoint-level switch for the Reboot Prompts solution. Enable starts reboot prompts on this endpoint through the Reboot Prompts monitor and task, which set it back to Disable after the endpoint restarts.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Turns on the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution for the endpoint. When it's `Enable`, the endpoint joins the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group, and the [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) monitor starts the prompts at its next check.

The [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task sets the field back to `Disable` once the endpoint has restarted, and the endpoint leaves the group.

| Option | What happens |
|---|---|
| `Enable` | The user is prompted to restart until the endpoint restarts. |
| `Disable` | No new prompts start. This is the default value. |

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Group: Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31)
- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Enable_Reboot_Prompts | Endpoint-level switch for the Reboot Prompts solution. Enable starts reboot prompts on this endpoint through the Reboot Prompts monitor and task, which set it back to Disable after the endpoint restarts. | `Endpoint` | `Dropdown` | `String` | `Enable`, `Disable` | Select Enable to prompt the user to reboot this endpoint. Other solutions, such as an update installation with the reboot suppressed, can set this field to Enable. It returns to Disable on its own after the restart. | `Disable` | `Yes` |

:::note

Other solutions turn the prompts on by setting this field to `Enable`, for example with a **Set Custom Field** row in a task that installs updates with the reboot suppressed. See [Turning On Prompts From Another Solution](/docs/134a5ffb-0162-459f-b261-a1f0824e0863#turning-on-prompts-from-another-solution).

Setting the field to `Disable` stops new prompts from starting, but a prompt cycle that's already running keeps prompting until the endpoint restarts.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
