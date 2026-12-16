---
id: '53ced266-5f55-441f-91d7-7110e46b919d'
slug: /53ced266-5f55-441f-91d7-7110e46b919d
title: 'SVE_Software_List'
title_meta: 'SVE_Software_List'
keywords: ['software', 'winget', 'update', 'install', 'application-list', 'company']
description: 'Company-level list of the winget package IDs that the Software Version Enforcement solution keeps at their latest or minimum version on the endpoints of the company. Prefix an ID with + to install it where it is missing.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Lists the applications that the [Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7) solution manages on the endpoints of a company. Filling it in adds the company's Windows workstations to the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group, and the [Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92) monitor then keeps the listed applications current.

[SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) changes the list for a site, and [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a) changes it for an endpoint. The task reads the company list first, then the site list, then the endpoint list, and a later entry for the same ID replaces the earlier one.

Separate the entries with semicolons, commas or spaces, and use winget package IDs. To find one, run `winget search <name>` on any PC.

| Entry | What happens |
|---|---|
| `Publisher.App` | Keeps the application at the latest version where it is installed. Endpoints without it are left alone. |
| `+Publisher.App` | Same, and also installs the application machine-wide where it is missing. |
| `Publisher.App=1.2.3` | Minimum version. Updates the application to the latest version only where it is below 1.2.3. Works with `+` too. Never downgrades. |
| `-Publisher.App` | In the site or endpoint field: removes an entry inherited from a higher level. |
| `-*` | In the site or endpoint field: removes every inherited entry. Entries after it in the same field still apply. |

**Example:** `+Google.Chrome; 7zip.7zip; Notepad++.Notepad++` installs Chrome everywhere and keeps it current, and keeps 7-Zip and Notepad++ current where they are installed.

Entries that aren't winget IDs, such as `SyncUploader`, are skipped and listed under `Ignored entries` in [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9). The field holds 300 characters and must not contain an apostrophe. Put extra applications in the site field when it is full.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Software_List | Applications that the Software Version Enforcement solution keeps current on the endpoints of this company, as winget package IDs. SVE_Software_List_Site and SVE_Software_List_Endpoint change it. | `Company` | `Text Box` | winget IDs separated by semicolons. + installs where missing, =1.2.3 sets a minimum version. Example: +Google.Chrome; 7zip.7zip |  | `Yes` |

:::note

A change reaches an endpoint the next time the task runs, at the latest 24 hours after its previous run. To apply it straight away, run the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task on the endpoint with every parameter at its default value.

:::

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

![Image](../../../static/img/docs/53ced266-5f55-441f-91d7-7110e46b919d/sve_CWRMM4.webp)

## Changelog

### 2026-12-15

- Initial version of the document
