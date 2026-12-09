---
id: 'f10bfe10-b26c-4831-b8bf-788a358b797c'
slug: /f10bfe10-b26c-4831-b8bf-788a358b797c
title: 'Shadow Copy Stats'
title_meta: 'Shadow Copy Stats'
keywords: ['shadow-copy', 'vss', 'shadow-storage', 'volume-shadow-copy', 'audit-report', 'knowledge-base', 'csv']
description: 'This knowledge article lists the shadow storage usage, shadow storage limit, shadow copy count and shadow copy dates of each local fixed drive on all Windows machines.'
tags: ['backup', 'storage', 'auditing', 'report', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Summary

The report lists the Volume Shadow Copy statistics of each local fixed drive on each Windows device: the drive's capacity and free space, the shadow storage it uses and its limit, the number of shadow copies, and the dates of the oldest and latest one. Use it to find drives where shadow storage is not configured or is close to its limit. The [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) automation collects the data on each Windows device.

## Requirements

:::note  
The Knowledge Base articles need the **NinjaOne Documentation** app enabled in NinjaOne, as shown below. If your NinjaOne does not have it, set **Report Output** to **Local CSV Files** in the report automation. The report then creates only the CSV files, on the device that runs it.  
:::

![NinjaOne Documentation app enabled](../../../static/img/docs/e9f703e4-a9cc-4bf2-9272-b26f41a16294/ninjaone-documentation-enabled.webp)

The [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) custom field must have its **API** permission set to **Read Only** or **Read/Write**. Otherwise the report shows no rows.

## Where to Find the Report

| Report | Knowledge Base Article | CSV File |
| ------ | ---------------------- | -------- |
| Global | **Global Knowledge Base** > `Dataviews` > `Shadow Copy` > `Shadow Copy Stats` | `C:\ProgramData\_Automation\Report\Shadow Copy\Shadow Copy Stats.csv` |
| Organization | **Organization Knowledge Base** > `Dataviews` > `Shadow Copy` > `Shadow Copy Stats` | `C:\ProgramData\_Automation\Report\Shadow Copy\Organization_Level_Reports\Shadow Copy Stats_<Organization>.csv` |

:::note  
The articles and CSV files are replaced every time the report runs. CSV files are saved on the device that runs the report automation. An article that grows too large is split into `- Part 1`, `- Part 2` and so on.  
:::

## Report Columns

| Column Name | Appears In | Description |
| ----------- | ---------- | ----------- |
| Organization | Both | The organization the device belongs to. |
| Location | Both | The location the device belongs to. |
| Device | Both | The device name. |
| DriveLetter | Both | The drive letter, for example `C:`. |
| CapacityGB | Both | The total size of the drive in GB. |
| FreeSpaceGB | Both | The free space on the drive in GB. |
| ShadowUsedSpaceGB | Both | The shadow storage used by the drive's shadow copies, in GB. The shadow storage can be on a different drive. Blank when the drive has no shadow storage configured. |
| ShadowMaxSpaceGB | Both | The maximum size of the drive's shadow storage, in GB. Blank when the drive has no shadow storage configured. |
| ShadowCopyCount | Both | The number of shadow copies of the drive. |
| OldestShadowCopy | Both | When the oldest shadow copy was created, in the device's local time. Blank when there are no shadow copies. |
| LatestShadowCopy | Both | When the latest shadow copy was created, in the device's local time. Blank when there are no shadow copies. |
| ScriptLastRuntime | Both | When the [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) automation last collected the data, in the device's local time. |

:::note  
By default, only drives with shadow storage configured are listed. A device with no such drive appears as a single row with `No volumes with shadow copy storage configured` in the `DriveLetter` column. A device whose last collection failed shows `An error occurred:` followed by the error in the `DriveLetter` column. Devices where the automation has never run are not listed.  
:::

## Report Settings

Values used in the [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation to build this report.

| Script Variable | Value |
| --------------- | ----- |
| Report Output | Knowledge Base Articles and Local CSV Files |
| Custom Field Name | cpvalShadowCopyStats |
| Report Scope | All Organizations and Global |
| Organization KB Article Name | Shadow Copy Stats |
| Organization KB Folder Name | Dataviews/Shadow Copy |
| Organization Additional Columns | Location, Device, LastContact, OS |
| Organization Exclude Columns | |
| Global KB Article Name | Shadow Copy Stats |
| Global KB Folder Name | Dataviews/Shadow Copy |
| Global Additional Columns | Organization, Location, Device, LastContact, OS |
| Global Exclude Columns | |
| Local Folder Name | Shadow Copy |
| Local File Name | Shadow Copy Stats |
| Filter | |
| Device Category | All |
| Multipart | True |
| Instance Url | The NinjaOne instance of the partner, for example us2.ninjarmm.com |

![Report Settings](../../../static/img/docs/f10bfe10-b26c-4831-b8bf-788a358b797c/image-4.webp)

## Dependencies

* [Automation: WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687)
* [Automation: Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d)
* [Custom Field: cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe)
* [Solution: Shadow Copy Statistics - NinjaOne](/docs/444f9b43-bed0-4b67-8530-d18410bf8591)

## Global Article Sample Screenshot

![Global Article](../../../static/img/docs/f10bfe10-b26c-4831-b8bf-788a358b797c/image-5.webp)

## Organization Article Sample Screenshot

![Organization Article](../../../static/img/docs/f10bfe10-b26c-4831-b8bf-788a358b797c/image-6.webp)

## CSV Folder Sample Screenshot

The global CSV file, and the `Organization_Level_Reports` folder with one CSV file per organization.

![CSV Folder](../../../static/img/docs/f10bfe10-b26c-4831-b8bf-788a358b797c/image-3.webp)

## Changelog

### 2026-12-08

- Initial version of the document
