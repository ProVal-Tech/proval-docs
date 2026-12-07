---
id: 'eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4'
slug: /eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4
title: 'EP_Enable_Upgrades'
title_meta: 'EP_Enable_Upgrades'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'company', 'tickets']
description: 'Company-level switch of the Windows 11 Enablement Package Upgrade solution. Chooses which enablement package upgrades run and whether a failed upgrade creates a ticket.'
tags: ['upgrade', 'windows', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Turns on the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution for the endpoints of a company. It chooses which upgrades run and whether a failed upgrade creates a ticket.

[EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2) overrides it for a site, and [EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb) overrides both for an endpoint. The most specific field that holds a value wins.

| Option | What happens |
|---|---|
| `Disable` | No upgrades run. This is the default value. |
| `25H2 Only` | Windows 11 24H2 endpoints are upgraded to 25H2. |
| `25H2 Only with Tickets` | Same as `25H2 Only`, and a failed upgrade creates a ticket. |
| `26H2 Only` | Windows 11 25H2 endpoints are upgraded to 26H2. 24H2 endpoints aren't upgraded. |
| `26H2 Only with Tickets` | Same as `26H2 Only`, and a failed upgrade creates a ticket. |
| `25H2 and 26H2` | Windows 11 24H2 endpoints are upgraded to 25H2, then to 26H2 at least 3 days later. 25H2 endpoints are upgraded to 26H2. |
| `25H2 and 26H2 with Tickets` | Same as `25H2 and 26H2`, and a failed upgrade creates a ticket. |

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [Group: Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Monitor: Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|---|---|
| EP_Enable_Upgrades | Company-level switch of the Windows 11 Enablement Package Upgrade solution. 25H2 Only upgrades Windows 11 24H2 endpoints to 25H2, 26H2 Only upgrades Windows 11 25H2 endpoints to 26H2, and 25H2 and 26H2 does both, one after the other. The with Tickets values also create a ticket when an upgrade fails. Disable blocks both upgrades. EP_Enable_Upgrades_Site and EP_Enable_Upgrades_Endpoint override it. | `Company` | `Dropdown` | `String` | `Disable`, `25H2 Only`, `25H2 Only with Tickets`, `26H2 Only`, `26H2 Only with Tickets`, `25H2 and 26H2`, `25H2 and 26H2 with Tickets` | Select which enablement package upgrades run on the endpoints of this company, and whether a failed upgrade creates a ticket. Defaults to Disable. | `Disable` | `Yes` |

:::note

The tasks read this field when they run. The monitors use what the tasks saved on the endpoint, which they refresh at least every 24 hours. Turning an upgrade on can therefore take up to a day to reach an endpoint. To apply it straight away, run the upgrade task on the endpoint with every parameter at its default value. Turning an upgrade off applies at the next task run, because the task always reads the field before it upgrades.

:::

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
