---
id: '016b96aa-2868-4565-bf2d-a3b9802b6a0e'
slug: /016b96aa-2868-4565-bf2d-a3b9802b6a0e
title: 'cPVAL Shadow Copy Audit'
title_meta: 'cPVAL Shadow Copy Audit'
keywords: ['shadow-copy', 'vss', 'volume-shadow-copy', 'restore-points', 'audit', 'wysiwyg', 'custom-field']
description: 'Lists every volume that holds Volume Shadow Copies, with the shadow copy count and the oldest and latest shadow copy dates.'
tags: ['backup', 'storage', 'auditing', 'custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Summary

Lists every volume on the device that currently holds Volume Shadow Copies, with the number of shadow copies and the creation dates of the oldest and latest one. Drives with a drive letter also show their size and free space. Use it to confirm that shadow copies are being created and to see how far back the restore points go. The [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) automation fills this field.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Shadow Copy Audit | cpvalShadowCopyAudit | HTML table | `Device` | `WYSIWYG` | `False` | - | - | `No` | Shadow Copy |

Set the custom field's Automations permission to `Read/Write`.

## Table Columns

The field holds a table with one row per volume that has at least one shadow copy.

| Column | Description |
| ------ | ----------- |
| Organization | The NinjaOne organization of the device. |
| Location | The NinjaOne location of the device. |
| Device | The computer name. |
| Drive | The volume that holds the shadow copies, for example `C:`. A mount point shows its path in capitals, for example `D:\MOUNT`. A volume with no drive letter or mount path shows its volume GUID path. On a status row, this column holds the message. |
| SizeGB | The total size of the drive in GB, rounded to two decimals. `N/A` for a volume without a drive letter. |
| FreeSpaceGB | The free space on the drive in GB, rounded to two decimals. `N/A` for a volume without a drive letter. |
| ShadowCopyCount | The number of shadow copies on the volume. |
| OldestShadowCopy | When the oldest shadow copy was created, as `yyyy-MM-dd HH:mm:ss` in the device's local time. `N/A` if the date cannot be read. |
| LatestShadowCopy | When the latest shadow copy was created, as `yyyy-MM-dd HH:mm:ss` in the device's local time. `N/A` if the date cannot be read. |
| ScriptLastRuntime | When the automation last ran, as `yyyy-MM-dd HH:mm:ss` in the device's local time. |

When the field cannot list any volume, it shows a single status row instead:

| Drive column shows | Meaning |
| ------------------ | ------- |
| `No Shadow Copy Found` | The device has no shadow copies. |
| `An error occurred: <error message>` | The last run of the automation failed. |

## Dependencies

* [Automation: Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-shadow-copy-audit.toml)

## Sample Screenshot

![Image](../../../static/img/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e/image.webp)

## Changelog

### 2026-12-08

- Initial version of the document
