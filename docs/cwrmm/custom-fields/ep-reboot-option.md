---
id: 'bb03ef03-bcac-4220-85d6-8a8c0133f2ed'
slug: /bb03ef03-bcac-4220-85d6-8a8c0133f2ed
title: 'EP_Reboot_Option'
title_meta: 'EP_Reboot_Option'
keywords: ['enablement-package', 'windows-11', 'reboot', 'restart', 'reboot-prompts', 'company']
description: 'Company-level restart setting of the Windows 11 Enablement Package Upgrade solution: restart after the install, leave the endpoint running, or ask the user to restart with Reboot Prompts.'
tags: ['upgrade', 'reboot', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Chooses what happens after the enablement package installs on the endpoints of a company. The upgrade completes at the next restart.

[EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8) overrides it for a site, and [EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09) overrides both for an endpoint. The most specific field that holds a value wins.

| Option | What happens |
|---|---|
| `Reboot` | The endpoint restarts `RebootDelaySeconds` after the install, 120 seconds by default. Signed-in users see a restart warning during the delay. This is the default value. |
| `No Reboot` | The endpoint keeps running. The upgrade completes at its next restart, whatever starts it. |
| `Reboot Prompts` | The endpoint keeps running, and the task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable`, so the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution asks the user to restart. |

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)
- [Custom Field: EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8)
- [Custom Field: EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09)
- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| EP_Reboot_Option | Company-level restart setting of the Windows 11 Enablement Package Upgrade solution. Reboot restarts the endpoint after the install, No Reboot leaves it running until its next restart, and Reboot Prompts leaves it running and asks the user to restart through the Reboot Prompts solution. EP_Reboot_Option_Site and EP_Reboot_Option_Endpoint override it. | `Company` | `Dropdown` | `String` | `Reboot`, `No Reboot`, `Reboot Prompts` | Select what happens after the enablement package installs on the endpoints of this company. Defaults to Reboot. | `Reboot` | `Yes` |

:::warning

`No Reboot` and `Reboot Prompts` only stop the task from restarting the endpoint. Windows Update, patch policies and users can still restart it, and any restart completes the upgrade.

`Reboot Prompts` needs the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution. Without it, the option works like `No Reboot`.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
