---
id: 'c466e476-292e-4b5a-8483-717e34614e5a'
slug: /c466e476-292e-4b5a-8483-717e34614e5a
title: 'SVE_Software_List_Endpoint'
title_meta: 'SVE_Software_List_Endpoint'
keywords: ['software', 'winget', 'update', 'install', 'application-list', 'endpoint', 'override']
description: 'Endpoint-level additions and removals for the SVE_Software_List application list of the Software Version Enforcement solution. Leave it blank to use the company and site lists.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Changes the application list for one endpoint, after [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d) and [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69). Leave it blank to use the company and site lists as they are.

It uses the same entries as SVE_Software_List. The task reads it last, so it has the final say for the endpoint.

| Example | Result for the endpoint |
|---|---|
| `+Notepad++.Notepad++` | Also installs Notepad++ and keeps it current. |
| `-Google.Chrome` | Stops managing Chrome on the endpoint. |
| `-*` | Keeps the endpoint out of the solution. The monitor reports `Healthy: No packages are listed for this endpoint`. |
| `-*; +Google.Chrome` | Manages only Chrome on the endpoint, for example on a kiosk. |

Filling it in also adds the endpoint to the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group, even when the company and site lists are blank. Use it to pilot the solution on a few endpoints.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Software_List_Endpoint | Endpoint-level additions and removals for SVE_Software_List and SVE_Software_List_Site (Software Version Enforcement solution). | `Endpoint` | `Text Box` | winget IDs to add, -ID to remove an inherited entry, -* to remove all. Leave blank to use the company and site lists. |  | `Yes` |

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

![Image](../../../static/img/docs/c466e476-292e-4b5a-8483-717e34614e5a/sve_cwrmm2.webp)

## Changelog

### 2026-12-15

- Initial version of the document
