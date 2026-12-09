---
id: '2c611046-ab7d-4f84-a4c7-bd30cb2155d2'
slug: /2c611046-ab7d-4f84-a4c7-bd30cb2155d2
title: 'EP_Enable_Upgrades_Site'
title_meta: 'EP_Enable_Upgrades_Site'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'site', 'override']
description: 'Site-level override of EP_Enable_Upgrades for the Windows 11 Enablement Package Upgrade solution. Leave it blank to use the company setting.'
tags: ['upgrade', 'windows', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Overrides [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) for the endpoints of a site. Leave it blank to use the company setting. [EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb) overrides it for an endpoint.

The options are the same as those of EP_Enable_Upgrades. For example, set it to `Disable` to keep a site out of the upgrades its company receives, or to `25H2 Only` to upgrade a single site of a company that has the upgrades turned off.

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [Group: Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| EP_Enable_Upgrades_Site | Site-level override of EP_Enable_Upgrades for the endpoints of this site (Windows 11 Enablement Package Upgrade solution). EP_Enable_Upgrades_Endpoint overrides it. | `Site` | `Dropdown` | `String` | `Disable`, `25H2 Only`, `25H2 Only with Tickets`, `26H2 Only`, `26H2 Only with Tickets`, `25H2 and 26H2`, `25H2 and 26H2 with Tickets` | Select a value to override the company setting for this site. Leave blank to use the company setting. |  | `Yes` |

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
