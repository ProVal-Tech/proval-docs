---
id: '3865bbbc-9623-4489-999e-14415a966ec8'
slug: /3865bbbc-9623-4489-999e-14415a966ec8
title: 'EP_Reboot_Option_Site'
title_meta: 'EP_Reboot_Option_Site'
keywords: ['enablement-package', 'windows-11', 'reboot', 'restart', 'site', 'override']
description: 'Site-level override of EP_Reboot_Option for the Windows 11 Enablement Package Upgrade solution. Leave it blank to use the company setting.'
tags: ['upgrade', 'reboot', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Overrides [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) for the endpoints of a site. Leave it blank to use the company setting. [EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09) overrides it for an endpoint.

The options are the same as those of EP_Reboot_Option. For example, set it to `Reboot Prompts` for an office where users must choose when their computer restarts.

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Custom Field: EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed)
- [Custom Field: EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| EP_Reboot_Option_Site | Site-level override of EP_Reboot_Option for the endpoints of this site (Windows 11 Enablement Package Upgrade solution). EP_Reboot_Option_Endpoint overrides it. | `Site` | `Dropdown` | `String` | `Reboot`, `No Reboot`, `Reboot Prompts` | Select a value to override the company setting for this site. Leave blank to use the company setting. |  | `Yes` |

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/3865bbbc-9623-4489-999e-14415a966ec8/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
