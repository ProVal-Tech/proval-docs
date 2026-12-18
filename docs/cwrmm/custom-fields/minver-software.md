---
id: 'f69f6274-fbe2-4822-9021-4f04f0fba44c'
slug: /f69f6274-fbe2-4822-9021-4f04f0fba44c
title: 'MinVer_<Software>'
title_meta: 'MinVer_<Software>'
keywords: ['software', 'version', 'minimum-version', 'compliance', 'audit', 'custom-fields', 'cw-rmm']
description: 'Endpoint-level custom field, one per software, populated by the Software Minimum Version Audit task copy of that software. Stores ''Compliant'', ''Below Minimum'', ''Review'', or ''Not Installed'' with the lowest installed version and the minimum version.'
tags: ['software', 'audit', 'compliance', 'custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Summary

Endpoint-level custom field populated by the [Task: Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) copy of a software. Create one for each software checked, named `MinVer_<Software>` with underscores instead of spaces, such as `MinVer_Google_Chrome` or `MinVer_Zoom_Workplace`.

The value starts with the status, `Compliant`, `Below Minimum`, `Review`, or `Not Installed`, followed by the lowest installed version and the minimum version, so dynamic groups and monitors match it with `Contains any of` or `Contains`.

## Dependencies

- [Solution: Software Minimum Version Audit (ConnectWise RMM)](/docs/153e4669-bc2b-49e3-9d2f-a6d9376d8bce)
- [Task: Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6)

## Details

**Custom Fields Path:** `SETTINGS` ➞ `Custom Fields`

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| `MinVer_<Software>` | Result of the Software Minimum Version Audit for `<Software>`: 'Compliant', 'Below Minimum', 'Review', or 'Not Installed', with the lowest installed version and the minimum version. | Endpoint | Text Box | Populated by the Software Minimum Version Audit - `<Software>` task. Do not edit. |  | `No` |

Example for Google Chrome:

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| MinVer_Google_Chrome | Result of the Software Minimum Version Audit for Google Chrome: 'Compliant', 'Below Minimum', 'Review', or 'Not Installed', with the lowest installed version and the minimum version. | Endpoint | Text Box | Populated by the Software Minimum Version Audit - Google Chrome task. Do not edit. |  | `No` |

## Values

| Value | Meaning |
| ----- | ------- |
| `Compliant: 131.0.6778.86 (Minimum 131.0.0)` | The lowest installed version is equal to or higher than the minimum version. |
| `Below Minimum: 128.0.6613.120 (Minimum 131.0.0, 2 installs)` | The lowest installed version is lower than the minimum version. `2 installs` appears when the software is installed more than once, such as machine-wide and for a user. |
| `Review: No readable version for Contoso Agent (Minimum 5.2)` | A matching Programs and Features entry has no readable version, and no other install is below the minimum. Check the endpoint. |
| `Not Installed` | No Programs and Features entry matches the software name. Software installed for one user only is found only while that user is signed in. |

The custom field keeps its previous value when the task fails.

## Completed Custom Field

![Image](../../../static/img/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c/image.webp)

## Changelog

### 2026-12-17

- Initial version of the document
