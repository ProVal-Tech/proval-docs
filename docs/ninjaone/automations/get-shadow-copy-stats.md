---
id: '2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d'
slug: /2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d
title: 'Get Shadow Copy Stats'
title_meta: 'Get Shadow Copy Stats'
keywords: ['shadow-copy', 'vss', 'shadow-storage', 'volume-shadow-copy', 'audit', 'wysiwyg', 'ninjaone']
description: 'Collects shadow storage usage, shadow storage limit, shadow copy count and shadow copy dates for each local fixed drive, and stores them as an HTML table in a WYSIWYG custom field.'
tags: ['backup', 'storage', 'auditing', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Overview

Collects Volume Shadow Copy statistics for each local fixed drive that has a drive letter: the drive's capacity and free space, how much shadow storage it uses, the maximum size of its shadow storage, the number of shadow copies, and the creation dates of the oldest and latest shadow copy. The results are stored as an HTML table in the [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) custom field.

Use it to check which drives have shadow storage configured and how close each one is to its shadow storage limit. To list every volume that holds shadow copies, including mount points and volumes without a drive letter, use [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) instead.

:::note
By default, only drives with shadow storage configured are listed. Check `ShowAllVolumes` to list every local fixed drive with a drive letter. If no drive has shadow storage configured, the field shows a single `No volumes with shadow copy storage configured` row and the automation still succeeds. The automation shows as failed only when the data cannot be collected or the custom field cannot be updated.
:::

## Requirements

- Windows workstations and servers
- Run As: `System`
- PowerShell 5.1
- The Volume Shadow Copy service must not be disabled

## Sample Run

- Navigate to Automation > Script

  ![Image](../../../static/img/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d/image.webp)

- Search for `Audit Shadow Copies Statistics` and click on it

  ![Image](../../../static/img/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d/image-1.webp)

- Run script as System and click Run. If needed to audit shadow copies for all volume then check the box `Show All Volumes`

  ![Image](../../../static/img/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d/image-2.webp)

- Click on Run

![Image](../../../static/img/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d/image-3.webp)

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `ShowAllVolumes` | Checkbox | No | Unchecked | Also lists fixed drives that have no shadow storage configured. For those drives, `ShadowUsedSpaceGB`, `ShadowMaxSpaceGB`, `OldestShadowCopy` and `LatestShadowCopy` are blank and `ShadowCopyCount` is `0`. |

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) | Device | WYSIWYG | Lists shadow storage usage, shadow storage limit, shadow copy count and shadow copy dates for each local fixed drive. |

## Dependencies

* [Custom Field: cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/get-shadow-copy-stats.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe)

The activity details show a table with the drive letter, capacity, free space, shadow storage used and maximum, shadow copy count and the oldest and latest shadow copy dates, followed by `Shadow copy statistics written to the custom field 'cpvalShadowCopyStats'.`

When there is no data to list, or the automation fails, the custom field shows a single row with a message in the `DriveLetter` column:

| Message | Meaning |
| ------- | ------- |
| `No volumes with shadow copy storage configured` | No fixed drive has shadow storage configured, and `ShowAllVolumes` is unchecked. The automation succeeds. |
| `An error occurred: <error message>` | The automation failed. The same message appears in the activity details. |

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `Failed to query Win32_Volume`. | Windows Management Instrumentation (WMI) did not respond on the device. | Check that the Windows Management Instrumentation service is running, then run the automation again. |
| The activity shows `No fixed volumes with a drive letter were found on the computer`. | The device has no local fixed drive with a drive letter. | Check the drives in Disk Management. The automation reads only local fixed drives that have a drive letter. |
| The activity shows `Failed to query Win32_ShadowStorage` or `Failed to query Win32_ShadowCopy`. | The Volume Shadow Copy service is disabled or not responding. | Set the Volume Shadow Copy service startup type to `Manual`, then run the automation again. |
| The activity shows `Ninja-Property-Set is not available`. | The script was run outside NinjaOne. | Run it as a NinjaOne automation. |
| The activity shows `Failed to write the custom field 'cpvalShadowCopyStats'`. | The custom field does not exist, or its Automations permission is not Read/Write. | Create the [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) custom field with Automations set to Read/Write. |
| The activity shows `exceeds the NinjaOne WYSIWYG limit of 200000 characters`. | The table is too long for a WYSIWYG field. The field shows this error instead of the table. | Contact the ProVal team. |
| The activity shows `Unable to write the error to the custom field`. | Neither the table nor the error could be written. The field keeps its previous value. | Check that the custom field exists and that its Automations permission is Read/Write. |

## Changelog

### 2026-12-08

- Initial version of the document
