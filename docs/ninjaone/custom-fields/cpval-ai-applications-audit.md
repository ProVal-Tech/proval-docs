---
id: 'dca4a48c-525c-4ec5-ab92-6587218aed45'
slug: /dca4a48c-525c-4ec5-ab92-6587218aed45
title: 'cPVAL AI Applications Audit'
title_meta: 'cPVAL AI Applications Audit'
keywords: ['ai', 'ai applications', 'custom field', 'wysiwyg', 'audit', 'copilot', 'browser extensions']
description: 'Device WYSIWYG custom field that stores the table of AI applications, AI browser extensions and built-in browser AI features found by the Get - Installed AI Applications automation.'
tags: ['auditing', 'software', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-14
---

## Summary

The cPVAL AI Applications Audit custom field stores the results of the [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc) automation as an HTML table. Each row is one detected AI application, AI command-line tool, AI browser extension or built-in browser AI feature, with its version, publisher, install date, data source and scan time. When nothing is detected, a single row named No AI applications detected is written, so the device still shows when it was last audited. The automation needs Automations set to Read/Write on this field, and API access must be Read Only or Read/Write for the WYSIWYG Custom Field Report - Organization and Global KB automation to read it.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL AI Applications Audit` | `cpvalAiApplicationsAudit` | `HTML table with the columns AIApplicationName, AIApplicationVersion, AIApplicationPublisher, AIApplicationInstallDate, DataSource and DataCollectionTime` | `Device`, `Location`, `Organization`, `System` | WYSIWYG | False | -- | -- | True | AI Applications |

## Dependencies

- [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc)
- [Solution: Get - Installed AI Applications](/docs/12c916cc-9d42-4268-a653-4659da8d6cfb)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ai-applications-audit.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/dca4a48c-525c-4ec5-ab92-6587218aed45/Audit-cf.webp)

## Changelog

### 2026-12-14

- Initial version of the document