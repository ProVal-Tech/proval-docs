---
id: '667cf179-676e-4008-835c-0aaa8db865ea'
slug: /667cf179-676e-4008-835c-0aaa8db865ea
title: 'Software Version Enforcement'
title_meta: 'Software Version Enforcement'
keywords: ['software', 'winget', 'update', 'install', 'dynamic-group']
description: 'Dynamic group of Windows workstations with an application list in SVE_Software_List at the company, site or endpoint level. Targeted by the Software Version Enforcement monitors.'
tags: ['dynamic-groups', 'software', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Target group for the monitors of the [Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7) solution. Includes every Windows workstation where [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d), [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) or [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a) holds a value.

An endpoint whose site or endpoint field removes every entry with `-*` stays in the group. The task finds an empty list there, and the monitor reports `Healthy: No packages are listed for this endpoint`.

## Dependencies

- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Monitor: Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92)
- [Monitor: Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e)
- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)

## Group Setup Location

- **Group Path:** `ENDPOINTS` ➞ `Groups`
- **Group Type:** `Dynamic Group`

## Group Summary

- **Group Name:** `Software Version Enforcement`
- **Category:** `Patching`
- **Description:** `Windows workstations with an application list in SVE_Software_List, SVE_Software_List_Site or SVE_Software_List_Endpoint. The Software Version Enforcement monitors run against this group.`

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image.webp)

## Group Criteria

The group is defined by the following **criteria blocks**, joined by an **OR**. Each block uses **AND** logic between its conditions.

| Block | Criteria Name | Operator | Value(s) |
|-------|---------------|----------|----------|
| 1 | SVE_Software_List | Is Blank | `False` |
| 1 | OS Type | Contains any of | `Windows` |
| 1 | Endpoint Type | Does Not Contain any of | `Server` |
| 2 | SVE_Software_List_Site | Is Blank | `False` |
| 2 | OS Type | Contains any of | `Windows` |
| 2 | Endpoint Type | Does Not Contain any of | `Server` |
| 3 | SVE_Software_List_Endpoint | Is Blank | `False` |
| 3 | OS Type | Contains any of | `Windows` |
| 3 | Endpoint Type | Does Not Contain any of | `Server` |

- **Block 1:** Windows workstations of a company with an application list.
- **Block 2:** Windows workstations of a site with an application list.
- **Block 3:** Windows workstations with an application list of their own.

**Logic:**
An endpoint matches the group if it meets **ALL** criteria in **Block 1**, **OR** **ALL** criteria in **Block 2**, **OR** **ALL** criteria in **Block 3**.

:::note

To include servers, remove the `Endpoint Type` rows. winget is often missing on Windows Server, and those endpoints report `Failed` until App Installer is installed.

:::

## Completed Group

![Image](../../../static/img/docs/667cf179-676e-4008-835c-0aaa8db865ea/image-1.webp)

## Changelog

### 2026-12-15

- Initial version of the document
