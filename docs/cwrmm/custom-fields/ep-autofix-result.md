---
id: '975f31e2-be47-4ccf-be35-1f5654b2798a'
slug: /975f31e2-be47-4ccf-be35-1f5654b2798a
title: 'EP_Autofix_Result'
title_meta: 'EP_Autofix_Result'
keywords: ['enablement-package', 'windows-11', 'upgrade', 'result', 'status', 'endpoint']
description: 'Endpoint-level result of the last run of the Windows 11 enablement package upgrade tasks: Success, Reboot Pending or Failed. Written by the tasks.'
tags: ['upgrade', 'windows', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Holds the result of the last upgrade run on the endpoint. Written by the [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) and [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) tasks, together with [EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b) and [EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411).

The field changes only when a task runs the upgrade, manual runs included. A run that is skipped, because the upgrade isn't turned on or the endpoint is outside its installation window, leaves it as it is.

| Result | Meaning | What to do |
|---|---|---|
| `Success` | The endpoint already ran the target version or later. Nothing was changed. | Nothing. |
| `Reboot Pending` | The enablement package was installed. The upgrade completes at the next restart. | Nothing, unless the endpoint must restart now. With `EP_Reboot_Option` set to `Reboot`, it restarts on its own after the delay. |
| `Failed` | The endpoint didn't qualify, or the install failed. Nothing was changed. | Read the task's script log. The monitors try again 7 days after the failed run, and a ticket is created when `EP_Enable_Upgrades` ends in `with Tickets`. |

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Custom Field: EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b)
- [Custom Field: EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411)
- [View: Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| EP_Autofix_Result | Endpoint-level result of the last run of the Windows 11 enablement package upgrade tasks: Success, Reboot Pending or Failed. Written by the tasks. | `Endpoint` | `Text Box` | Filled in by the Update Windows 11 [Enablement Package] tasks. Do not edit. |  | `Yes` |

:::note

`Reboot Pending` stays in the field after the endpoint restarts, until a task runs the upgrade again. Check the endpoint's operating system to confirm the new version.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/975f31e2-be47-4ccf-be35-1f5654b2798a/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
