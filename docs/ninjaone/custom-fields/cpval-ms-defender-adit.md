---
id: 'af087ab4-6617-4649-a4f8-f572f37d4c46'
slug: /af087ab4-6617-4649-a4f8-f572f37d4c46
title: 'cPVAL MS Defender Audit'
title_meta: 'cPVAL MS Defender Audit'
keywords: ['microsoft', 'defender', 'audit', 'custom-field', 'wysiwyg']
description: 'Stores the Microsoft Defender audit result of a Windows device.'
tags: ['auditing', 'custom-fields', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Summary

This custom field stores the result of the [Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684) automation as a table. Each run replaces the previous result.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL MS Defender Audit `| `cpvalMsDefenderAudit` | -- | `Device` | `WYSIWYG` | `False` | - | - | False | `Microsoft Defender` |

## Dependencies

- [Automation: Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684)
- [Audit Report: Microsoft Defender Audit Report](/docs/7e64fd93-e983-467f-9c52-93d442035773)
- [Solution: Microsoft Defender Audit - Ninja](/docs/8bc6652b-71b3-41d3-8c49-7389b13df5fa)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ms-defender-audit.toml)

## Sample Screenshot

![Sample Screenshot](../../../static/img/docs/af087ab4-6617-4649-a4f8-f572f37d4c46/customfield.webp)

## Changelog

### 2027-01-01

- Initial version of the document