---
id: 'f4442092-9230-47f4-b73e-2046a83bbffe'
slug: /f4442092-9230-47f4-b73e-2046a83bbffe
title: 'cPVAL Shadow Copy Stats'
title_meta: 'cPVAL Shadow Copy Stats'
keywords: ['shadow-copy', 'vss', 'shadow-storage', 'volume-shadow-copy', 'audit', 'wysiwyg', 'custom-field']
description: 'Lists shadow storage usage, shadow storage limit, shadow copy count and shadow copy dates for each local fixed drive.'
tags: ['backup', 'storage', 'auditing', 'custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Summary

Lists Volume Shadow Copy statistics for each local fixed drive that has a drive letter: the drive's capacity and free space, how much shadow storage it uses, the maximum size of its shadow storage, the number of shadow copies, and the oldest and latest shadow copy dates. Use it to check which drives have shadow storage configured and how close each one is to its limit. The [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) automation fills this field.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Shadow Copy Stats | cpvalShadowCopyStats | HTML table | `Device` | `WYSIWYG` | `False` | - | - | `No` | Shadow Copy |

Set the custom field's Automations permission to `Read/Write`.

## Table Columns

The field holds a table with one row per local fixed drive that has shadow storage configured. When the automation runs with `ShowAllVolumes` checked, every local fixed drive with a drive letter is listed.

| Column | Description |
| ------ | ----------- |
| Organization | The NinjaOne organization of the device. |
| Location | The NinjaOne location of the device. |
| Device | The computer name. |
| DriveLetter | The drive letter, for example `C:`. On a status row, this column holds the message. |
| CapacityGB | The total size of the drive in GB, rounded to two decimals. |
| FreeSpaceGB | The free space on the drive in GB, rounded to two decimals. |
| ShadowUsedSpaceGB | The shadow storage used by the drive's shadow copies, in GB. The shadow storage can be on a different drive. Blank when the drive has no shadow storage configured. |
| ShadowMaxSpaceGB | The maximum size of the drive's shadow storage, in GB. Blank when the drive has no shadow storage configured. |
| ShadowCopyCount | The number of shadow copies of the drive. `0` when there are none. |
| OldestShadowCopy | When the oldest shadow copy was created, as `yyyy-MM-dd HH:mm:ss` in the device's local time. Blank when there are no shadow copies. |
| LatestShadowCopy | When the latest shadow copy was created, as `yyyy-MM-dd HH:mm:ss` in the device's local time. Blank when there are no shadow copies. |
| ScriptLastRuntime | When the automation last ran, as `yyyy-MM-dd HH:mm:ss` in the device's local time. |

When the field cannot list any drive, it shows a single status row instead:

| DriveLetter column shows | Meaning |
| ------------------------ | ------- |
| `No volumes with shadow copy storage configured` | No fixed drive has shadow storage configured. |
| `An error occurred: <error message>` | The last run of the automation failed. |

## Dependencies

* [Automation: Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-shadow-copy-stats.toml)

## Sample Screenshot

![Image](../../../static/img/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e/image.webp)

## Changelog

### 2026-12-08

- Initial version of the document
