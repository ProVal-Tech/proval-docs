---
id: '384f5044-5801-469b-be2d-6ad5b576fc31'
slug: /384f5044-5801-469b-be2d-6ad5b576fc31
title: 'Reboot Prompts Enabled'
title_meta: 'Reboot Prompts Enabled'
keywords: ['reboot', 'reboot-prompt', 'dynamic-group', 'workstations', 'windows-10', 'windows-11']
description: 'Dynamic group of Windows 10 and 11 workstations where OP_Enable_Reboot_Prompts is set to Enable. Targeted by the Reboot Prompts - Cycle Check monitor.'
tags: ['dynamic-groups', 'reboot', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Target group for the [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) monitor. Includes every Windows 10 and 11 workstation where [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) is set to `Enable`.

An endpoint joins the group when the field is set to `Enable`, by a technician or by another solution. It leaves the group when the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task sets the field back to `Disable` after the endpoint restarts. Servers and other operating systems are left out, because [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) supports Windows 10 and 11 only.

## Dependencies

- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)
- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)
- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)

## Group Setup Location

- **Group Path:** `ENDPOINTS` ➞ `Groups`
- **Group Type:** `Dynamic Group`

## Group Summary

- **Group Name:** `Reboot Prompts Enabled`
- **Category:** `Custom`
- **Description:** `Windows 10 and 11 endpoints where OP_Enable_Reboot_Prompts is set to Enable. The Reboot Prompts - Cycle Check monitor runs against this group. An endpoint leaves the group when the Reboot Prompts - Start and Track task sets the field back to Disable after the endpoint restarts.`

![Image1](../../../static/img/docs/384f5044-5801-469b-be2d-6ad5b576fc31/image1.webp)

## Criteria

The group is defined by a single **criteria block**.

| Block | Criteria Name | Operator | Value(s) |
|-------|---------------|----------|----------|
| 1 | OP_Enable_Reboot_Prompts | Contains any of | `Enable` |
| 1 | OS Type | Contains any of | `Windows` |
| 1 | Endpoint Type | Does Not Contain any of | `Server` |
| 1 | OS Product | Contains any of | `10`, `11` |

- **Block 1:** Targets Windows endpoints where [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) is set to `Enable`, leaving out servers and keeping only Windows 10 and Windows 11.

**Logic:**
An endpoint matches the group when it meets **ALL** the criteria in **Block 1**.

![Image2](../../../static/img/docs/384f5044-5801-469b-be2d-6ad5b576fc31/image2.webp)

## Completed Group

![Image3](../../../static/img/docs/384f5044-5801-469b-be2d-6ad5b576fc31/image3.webp)

## Changelog

### 2026-12-04

- Initial version of the document
