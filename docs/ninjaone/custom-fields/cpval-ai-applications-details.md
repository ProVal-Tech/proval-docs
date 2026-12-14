---
id: '245b8f39-1a05-468b-bb1f-fe33875fdaa0'
slug: /245b8f39-1a05-468b-bb1f-fe33875fdaa0
title: 'cPVAL AI Applications Details'
title_meta: 'cpval-ai-applications-details'
keywords: ['ai', 'ai applications', 'custom field', 'multi-line', 'audit', 'copilot', 'browser extensions']
description: 'Device multi-line custom field that stores the names of the AI applications, AI browser extensions and built-in browser AI features found by the Get - Installed AI Applications automation.'
tags: ['auditing', 'software', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-14
---

## Summary

The cPVAL AI Applications Details custom field stores the names of the items found by the [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc) automation, one name per line, sorted and without duplicates. It covers AI applications, AI command-line tools, AI browser extensions and built-in browser AI features. The field is cleared when nothing is detected, so it can be used to filter devices that have AI software. The full details of each item are in the [cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45) custom field. The automation needs Automations set to Read/Write on this field.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL AI Applications Details` | `cpvalAiApplicationsDetails` | Copilot in Microsoft Edge (one name per line) | `Device`, `Location`, `Organization`, `System` | Multi-line | False | -- | -- | True | AI Applications |

## Dependencies

- [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc)
- [Solution: Get - Installed AI Applications](/docs/12c916cc-9d42-4268-a653-4659da8d6cfb)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ai-applications-details.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0/detail-cf.webp)

## Changelog

### 2026-12-14

- Initial version of the document