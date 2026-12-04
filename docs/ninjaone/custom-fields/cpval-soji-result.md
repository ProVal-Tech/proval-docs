---
id: '0d8c8069-8883-4135-b322-da61e1a932e0'
slug: /0d8c8069-8883-4135-b322-da61e1a932e0
title: 'cPVAL Soji Result'
title_meta: 'cPVAL Soji Result'
keywords: ['soji', 'sojigo', 'disk-cleanup', 'drive-space', 'cleanup-result']
description: 'Shows the result of the last Soji or SojiGo disk cleanup on the device: when it ran, how many files were removed and how much space was freed.'
tags: ['custom-fields', 'disk', 'disk-cleanup', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Summary

Shows the result of the last disk cleanup on the device: when it ran, how many files were removed and how much space was freed. The [SojiGo (Disk Cleanup Utility)](/docs/1e293384-a9e1-4d51-96e7-815b555e58e6) and [Soji (Disk Cleanup Utility)](/docs/ef289b50-fe18-4114-93d0-680437f7c480) automations write it at the end of each run, and the [Disk Cleanup](/docs/41011192-bcb7-4acc-b4f1-61486b7998f1) task shows it to the end user as a toast notification.

The field holds one of these values. The time is the device's local time.

```plaintext
Soji last run (12/03/2026 08:00) - Results: Removed 56103 files, returned 14.44 GB to the device.
Soji last run (12/03/2026 08:00) - Results: No summary CSV found, check Soji logs for details.
```

The second value means the cleanup saved no summary report, so the result is unknown. For SojiGo, make sure `--csv` is in the arguments.

:::note

- Each run replaces the previous value.
- The field is script-managed and read only for technicians.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Soji Result | cpvalSojiResult | `Soji last run (12/03/2026 08:00) - Results: Removed 56103 files, returned 14.44 GB to the device.` | `Device` | Text | No | | | No | SojiGO Disk Cleanup |

## Dependencies

- [Automation: SojiGo (Disk Cleanup Utility)](/docs/1e293384-a9e1-4d51-96e7-815b555e58e6)
- [Task: Disk Cleanup](/docs/41011192-bcb7-4acc-b4f1-61486b7998f1)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-soji-result.toml)

## Sample Screenshot

![cPVAL Soji Result](../../../static/img/docs/0d8c8069-8883-4135-b322-da61e1a932e0/image1.webp)

## Changelog

### 2026-12-03

- Updated the document to the new custom field template.
- Added the SojiGo (Disk Cleanup Utility) automation, which also writes this field.

### 2025-06-19

- Initial version of the document
