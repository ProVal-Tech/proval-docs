---
id: '4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1'
slug: /4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1
title: 'OP_Reboot_If_Not_Logged_In'
title_meta: 'OP_Reboot_If_Not_Logged_In'
keywords: ['reboot-prompts', 'reboot', 'unattended', 'no-user', 'company']
description: 'Company-level setting that restarts an endpoint without a prompt when no user is logged in, unless an installation is in progress.'
tags: ['reboot', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Restarts an endpoint without a prompt when nobody is logged in, instead of waiting for a user. The restart waits while an installation is running, such as Windows Update, an MSI installer, a BITS transfer or winget. Leave it empty to use the `IfNotLoggedIn` parameter of the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task, which defaults to `Disable`.

## Dependencies

- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)
- [Custom Field: OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af)
- [Custom Field: OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| OP_Reboot_If_Not_Logged_In | Company-level setting that restarts an endpoint without a prompt when no user is logged in, unless an installation is in progress. | `Company` | `Dropdown` | `String` | `Enable`, `Disable` | Select Enable to restart endpoints that have no logged-in user without prompting, or Disable to wait for a user. Leave blank to use the default, Disable. |  | `Yes` |

:::note

Inside [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907) or on a weekend with [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832), the restart waits unless [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) is `Enable`. A change applies to the next prompt cycle. To apply it to prompts that are already running, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1/image1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
