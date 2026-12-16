---
id: 'ac62adbf-07aa-4bfe-8e37-647d489abe69'
slug: /ac62adbf-07aa-4bfe-8e37-647d489abe69
title: 'SVE_Software_List_Site'
title_meta: 'SVE_Software_List_Site'
keywords: ['software', 'winget', 'update', 'install', 'application-list', 'site', 'override']
description: 'Site-level additions and removals for the SVE_Software_List application list of the Software Version Enforcement solution. Leave it blank to use the company list.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Changes the [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d) application list for the endpoints of a site. Leave it blank to use the company list as it is. [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a) changes the result again for an endpoint.

It uses the same entries as SVE_Software_List. The task reads it after the company list, so an entry for an ID that the company list already has replaces it.

| Example | Result for the site |
|---|---|
| `+Mozilla.Firefox` | Also installs Firefox and keeps it current. |
| `-7zip.7zip` | Stops managing 7-Zip on the site. |
| `Zoom.Zoom=6.5` | Updates Zoom only where it is below 6.5. |
| `-*` | Stops managing every application of the company list on the site. |
| `-*; +Google.Chrome` | Manages only Chrome on the site. |

Filling it in also adds the site's Windows workstations to the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group, even when the company list is blank.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Software_List_Site | Site-level additions and removals for SVE_Software_List (Software Version Enforcement solution). SVE_Software_List_Endpoint changes it for an endpoint. | `Site` | `Text Box` | winget IDs to add, -ID to remove an inherited entry, -* to remove all. Leave blank to use the company list. |  | `Yes` |

## Creation Process

### Step 1

Navigate to `Settings` ➞ `Custom Fields`  

### Step 2

Locate the `Add Field` button on the right-hand side of the screen and click on it.  

## Step 3

The `Add new custom field` dialog box will occur

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

## Completed Custom Field

![Image](../../../static/img/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69/sve_CWRMM3.webp)

## Changelog

### 2026-12-15

- Initial version of the document
