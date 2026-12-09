---
id: 'b5383c2a-5e35-4394-b2bf-cdc264712eb3'
slug: /b5383c2a-5e35-4394-b2bf-cdc264712eb3
title: 'Windows 11 Enablement Package Upgrade'
title_meta: 'Windows 11 Enablement Package Upgrade'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'dynamic-group']
description: 'Dynamic group of Windows 11 workstations where EP_Enable_Upgrades allows an enablement package upgrade at the company, site or endpoint level. Targeted by the Windows 11 Enablement Package monitors.'
tags: ['dynamic-groups', 'upgrade', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Target group for the monitors of the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution. Includes every Windows 11 workstation where an enablement package upgrade is turned on by [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4), [EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2) or [EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb), and not turned off at a more specific level.

The group follows the same order as the tasks: the endpoint field wins over the site field, and the site field wins over the company field. A blank field passes the decision to the next level.

The group holds every Windows 11 version. The monitor scripts check the version themselves, so each upgrade monitor only acts on the endpoints its upgrade applies to.

## Dependencies

- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [Monitor: Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e)
- [Monitor: Windows 11 Enablement Package - 26H2 Upgrade](/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff)
- [Monitor: Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## Group Setup Location

- **Group Path:** `ENDPOINTS` ➞ `Groups`
- **Group Type:** `Dynamic Group`

## Group Summary

- **Group Name:** `Windows 11 Enablement Package Upgrade`
- **Category:** `Patching`
- **Description:** `Windows 11 workstations where EP_Enable_Upgrades, EP_Enable_Upgrades_Site or EP_Enable_Upgrades_Endpoint turns on an enablement package upgrade. The Windows 11 Enablement Package monitors run against this group.`

![Image1](../../../static/img/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3/image1.webp)

## Criteria

The group is defined by the following **criteria blocks**, joined by an **OR**. Each block uses **AND** logic between its conditions.

In each block, the upgrade values are the six options other than `Disable`: `25H2 Only`, `25H2 Only with Tickets`, `26H2 Only`, `26H2 Only with Tickets`, `25H2 and 26H2` and `25H2 and 26H2 with Tickets`.

| Block | Criteria Name | Operator | Value(s) |
|-------|---------------|----------|----------|
| 1 | EP_Enable_Upgrades | Contains any of | The six upgrade values |
| 1 | EP_Enable_Upgrades_Site | Does Not Contain any of | `Disable` |
| 1 | EP_Enable_Upgrades_Endpoint | Does Not Contain any of | `Disable` |
| 1 | OS Type | Contains any of | `Windows` |
| 1 | Endpoint Type | Does Not Contain any of | `Server` |
| 1 | OS Product | Contains any of | `11` |
| 2 | EP_Enable_Upgrades_Site | Contains any of | The six upgrade values |
| 2 | EP_Enable_Upgrades_Endpoint | Does Not Contain any of | `Disable` |
| 2 | OS Type | Contains any of | `Windows` |
| 2 | Endpoint Type | Does Not Contain any of | `Server` |
| 2 | OS Product | Contains any of | `11` |
| 3 | EP_Enable_Upgrades_Endpoint | Contains any of | The six upgrade values |
| 3 | OS Type | Contains any of | `Windows` |
| 3 | Endpoint Type | Does Not Contain any of | `Server` |
| 3 | OS Product | Contains any of | `11` |

- **Block 1:** Windows 11 workstations where the upgrades are turned on at the company level, and not turned off at the site or endpoint level.
- **Block 2:** Windows 11 workstations where the upgrades are turned on at the site level, and not turned off at the endpoint level.
- **Block 3:** Windows 11 workstations where the upgrades are turned on at the endpoint level.

**Logic:**
An endpoint matches the group if it meets **ALL** criteria in **Block 1**, **OR** **ALL** criteria in **Block 2**, **OR** **ALL** criteria in **Block 3**.

![Image2](../../../static/img/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3/image2.webp)

## Completed Group

![Image3](../../../static/img/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3/image3.webp)

## Changelog

### 2026-12-07

- Initial version of the document
