---
id: 'f728529c-2ab3-45c2-a2a9-f61992430f00'
slug: /f728529c-2ab3-45c2-a2a9-f61992430f00
title: 'OP_Delay_After_Final_Secs'
title_meta: 'OP_Delay_After_Final_Secs'
keywords: ['reboot-prompts', 'reboot', 'delay', 'final-prompt', 'forced-restart', 'company']
description: 'Company-level number of seconds between the final prompt timing out and the forced restart. A reminder shows the restart time during this period.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Sets how many seconds pass between the final prompt timing out and the restart. A reminder shows the user the restart time for that period, so they can save their work. `0` restarts the endpoint as soon as the final prompt times out. Leave it empty to use the `DelayAfterFinalPrompt` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `900`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841)
- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| OP_Delay_After_Final_Secs | Company-level number of seconds between the final prompt timing out and the forced restart. A reminder shows the restart time during this period. | `Company` | `Text Box` | Enter a whole number from 0 to 99999. 0 restarts as soon as the final prompt times out. Leave blank to use the default of 900. |  | `Yes` |

:::note

Enter a whole number from 0 to 99999. The [monitor](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) waits for this delay plus 60 minutes after a restart is requested, so the pending restart isn't interrupted. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/f728529c-2ab3-45c2-a2a9-f61992430f00/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
