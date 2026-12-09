---
id: 'e3bebe91-2998-430b-ba38-5ea55ca2fad7'
slug: /e3bebe91-2998-430b-ba38-5ea55ca2fad7
title: 'Shadow Copy Audit'
title_meta: 'Shadow Copy Audit'
keywords: ['shadow-copy', 'vss', 'volume-shadow-copy', 'restore-points', 'audit-report', 'knowledge-base', 'csv']
description: 'This knowledge article lists every volume that holds Volume Shadow Copies on all Windows machines, with the shadow copy count and the oldest and latest shadow copy dates.'
tags: ['backup', 'storage', 'auditing', 'report', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Summary

The report lists every volume that holds Volume Shadow Copies on each Windows device, with the number of shadow copies and the dates of the oldest and latest one. Use it to confirm that shadow copies are being created across clients and to find devices whose latest shadow copy is old. The [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) automation collects the data on each Windows device.

## Requirements

:::note  
The Knowledge Base articles need the **NinjaOne Documentation** app enabled in NinjaOne, as shown below. If your NinjaOne does not have it, set **Report Output** to **Local CSV Files** in the report automation. The report then creates only the CSV files, on the device that runs it.  
:::

![NinjaOne Documentation app enabled](../../../static/img/docs/e9f703e4-a9cc-4bf2-9272-b26f41a16294/ninjaone-documentation-enabled.webp)

The [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) custom field must have its **API** permission set to **Read Only** or **Read/Write**. Otherwise the report shows no rows.

## Where to Find the Report

| Report | Knowledge Base Article | CSV File |
| ------ | ---------------------- | -------- |
| Global | **Global Knowledge Base** > `Dataviews` > `Shadow Copy` > `Shadow Copy Audit` | `C:\ProgramData\_Automation\Report\Shadow Copy\Shadow Copy Audit.csv` |
| Organization | **Organization Knowledge Base** > `Dataviews` > `Shadow Copy` > `Shadow Copy Audit` | `C:\ProgramData\_Automation\Report\Shadow Copy\Organization_Level_Reports\Shadow Copy Audit_<Organization>.csv` |

:::note  
The articles and CSV files are replaced every time the report runs. CSV files are saved on the device that runs the report automation. An article that grows too large is split into `- Part 1`, `- Part 2` and so on.  
:::

## Report Columns

| Column Name | Appears In | Description |
| ----------- | ---------- | ----------- |
| Organization | Both | The organization the device belongs to. |
| Location | Both | The location the device belongs to. |
| Device | Both | The device name. |
| Drive | Both | The volume that holds the shadow copies, for example `C:`. A mount point shows its path, and a volume without a drive letter or mount path shows its volume GUID path. |
| SizeGB | Both | The total size of the drive in GB. `N/A` for a volume without a drive letter. |
| FreeSpaceGB | Both | The free space on the drive in GB. `N/A` for a volume without a drive letter. |
| ShadowCopyCount | Both | The number of shadow copies on the volume. |
| OldestShadowCopy | Both | When the oldest shadow copy was created, in the device's local time. |
| LatestShadowCopy | Both | When the latest shadow copy was created, in the device's local time. |
| ScriptLastRuntime | Both | When the [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) automation last collected the data, in the device's local time. |

:::note  
A device without shadow copies appears as a single row with `No Shadow Copy Found` in the `Drive` column. A device whose last collection failed shows `An error occurred:` followed by the error in the `Drive` column. Devices where the automation has never run are not listed.  
:::

## Report Settings

Values used in the [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation to build this report.

| Script Variable | Value |
| --------------- | ----- |
| Report Output | Knowledge Base Articles and Local CSV Files |
| Custom Field Name | cpvalShadowCopyAudit |
| Report Scope | All Organizations and Global |
| Organization KB Article Name | Shadow Copy Audit |
| Organization KB Folder Name | Dataviews/Shadow Copy |
| Organization Additional Columns | Location, Device, LastContact, OS |
| Organization Exclude Columns | |
| Global KB Article Name | Shadow Copy Audit |
| Global KB Folder Name | Dataviews/Shadow Copy |
| Global Additional Columns | Organization, Location, Device, LastContact, OS |
| Global Exclude Columns | |
| Local Folder Name | Shadow Copy |
| Local File Name | Shadow Copy Audit |
| Filter | |
| Device Category | All |
| Multipart | True |
| Instance Url | The NinjaOne instance of the partner, for example us2.ninjarmm.com |

![Report Setting](../../../static/img/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7/image-4.webp)

## Dependencies

* [Automation: WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687)
* [Automation: Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91)
* [Custom Field: cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e)
* [Solution: Shadow Copy Statistics - NinjaOne](/docs/444f9b43-bed0-4b67-8530-d18410bf8591)

## Global Article Sample Screenshot

![Global Article](../../../static/img/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7/image-5.webp)

## Organization Article Sample Screenshot

![Organization Article](../../../static/img/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7/image-6.webp)

## CSV Folder Sample Screenshot

The global CSV file, and the `Organization_Level_Reports` folder with one CSV file per organization.

![CSV Folder](../../../static/img/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7/image-3.webp)

## Changelog

### 2026-12-08

- Initial version of the document
