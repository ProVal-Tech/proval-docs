---
id: '6e23601f-130e-4895-8539-4e435f1e3a91'
slug: /6e23601f-130e-4895-8539-4e435f1e3a91
title: 'Audit Shadow Copies Complete Statistics'
title_meta: 'Audit Shadow Copies Complete Statistics'
keywords: ['shadow-copy', 'vss', 'volume-shadow-copy', 'restore-points', 'audit', 'wysiwyg', 'ninjaone']
description: 'Lists every volume that holds Volume Shadow Copies, with the shadow copy count and the oldest and latest shadow copy dates, and stores the list as an HTML table in a WYSIWYG custom field.'
tags: ['backup', 'storage', 'auditing', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Overview

Lists every volume on the device that currently holds Volume Shadow Copies, with the number of shadow copies and the creation dates of the oldest and latest one. Drives with a drive letter also show their size and free space. The list is stored as an HTML table in the [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) custom field. This is the NinjaOne version of the ConnectWise Automate script [Shadow Copy - Audit Complete Statistics [DV]](/docs/9d69d33c-688e-4c02-adfe-cef7c8ecd766).

Use it to confirm that shadow copies are being created and to see how far back the restore points go on each volume. To see how much shadow storage each drive uses and its size limit, use [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) instead.

:::note
Only volumes with at least one shadow copy are listed. Volumes without a drive letter, such as mount points, are included, and their size and free space show `N/A`. If the device has no shadow copies, the field shows a single `No Shadow Copy Found` row and the automation still succeeds. The automation shows as failed only when the data cannot be collected or the custom field cannot be updated.
:::

## Requirements

- Windows workstations and servers
- Run As: `System`
- PowerShell 5.1
- The Volume Shadow Copy service must not be disabled

## Sample Run

- Navigate to Automation > Script

  ![Image](../../../static/img/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d/image.webp)

- Search for `Audit Shadow Copies Complete Statistics` and click on it

  ![Image](../../../static/img/docs/6e23601f-130e-4895-8539-4e435f1e3a91/image.webp)

- Run script as System and click Run.

  ![Image](../../../static/img/docs/6e23601f-130e-4895-8539-4e435f1e3a91/image-1.webp)

- Click on Run

  ![Image](../../../static/img/docs/6e23601f-130e-4895-8539-4e435f1e3a91/image-2.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) | Device | WYSIWYG | Lists every volume that holds shadow copies, with the shadow copy count and the oldest and latest shadow copy dates. |

## Dependencies

* [Custom Field: cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/audit-shadow-copies-complete-statistics.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e)

The activity details show a table with the drive, size, free space, shadow copy count and the oldest and latest shadow copy dates, followed by `Shadow copy audit written to the custom field 'cpvalShadowCopyAudit'.`

When there is no data to list, or the automation fails, the custom field shows a single row with a message in the `Drive` column:

| Message | Meaning |
| ------- | ------- |
| `No Shadow Copy Found` | The device has no shadow copies. The automation succeeds. |
| `An error occurred: <error message>` | The automation failed. The same message appears in the activity details. |

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `Failed to query Win32_Volume`. | Windows Management Instrumentation (WMI) did not respond on the device. | Check that the Windows Management Instrumentation service is running, then run the automation again. |
| The activity shows `Failed to query Win32_ShadowCopy`. | The Volume Shadow Copy service is disabled or not responding. | Set the Volume Shadow Copy service startup type to `Manual`, then run the automation again. |
| The activity shows `Failed to query Win32_LogicalDisk for drive`. | The size and free space of a lettered drive could not be read. | Check that the drive is online in Disk Management, then run the automation again. |
| The activity shows `Ninja-Property-Set is not available`. | The script was run outside NinjaOne. | Run it as a NinjaOne automation. |
| The activity shows `Failed to write the custom field 'cpvalShadowCopyAudit'`. | The custom field does not exist, or its Automations permission is not Read/Write. | Create the [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) custom field with Automations set to Read/Write. |
| The activity shows `exceeds the NinjaOne WYSIWYG limit of 200000 characters`. | The table is too long for a WYSIWYG field. The field shows this error instead of the table. | Contact the ProVal team. |
| The activity shows `Unable to write the error to the custom field`. | Neither the table nor the error could be written. The field keeps its previous value. | Check that the custom field exists and that its Automations permission is Read/Write. |

## Changelog

### 2026-12-08

- Initial version of the document
