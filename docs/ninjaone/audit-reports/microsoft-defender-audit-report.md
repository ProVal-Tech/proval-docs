---
id: '7e64fd93-e983-467f-9c52-93d442035773'
slug: /7e64fd93-e983-467f-9c52-93d442035773
title: 'Microsoft Defender Audit Report'
title_meta: 'Microsoft Defender Audit Report'
keywords: ['microsoft', 'defender', 'antivirus', 'endpoint', 'audit', 'report']
description: 'Shows the Microsoft Defender product, versions and status of all audited Windows devices.'
tags: ['auditing', 'report', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Summary

Shows the Microsoft Defender product, versions, last scans and service status of Windows servers and workstations. Use this report to find devices where Defender is off, out of date or not onboarded. The [Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684) automation collects the data and stores it in the [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46) custom field.

## Requirements

:::Important
The Knowledge Base articles need the **NinjaOne Documentation** app enabled in NinjaOne, as shown below. If your NinjaOne does not have it, set **Report Output** to **Local CSV Files** in the report automation. The report then creates only the CSV files, on the device that runs it.
:::

![NinjaOne Documentation app enabled](../../../static/img/docs/e9f703e4-a9cc-4bf2-9272-b26f41a16294/ninjaone-documentation-enabled.webp)

## Where to Find the Report

| Report | Knowledge Base Article | CSV File |
| ------ | ---------------------- | -------- |
| Global | **Global Knowledge Base** > `Dataviews` > `Defender Audit` > `Microsoft Defender Audit` | `C:\ProgramData\_Automation\Report\Defender Audit\MS Defender Audit.csv` |
| Organization | **Organization Knowledge Base** > `Dataviews` > `Defender Audit` > `Microsoft Defender Audit` | `C:\ProgramData\_Automation\Report\Defender Audit\Organization_Level_Reports\MS Defender Audit_<Organization>.csv` |

:::Important
The articles and CSV files are replaced every time the report runs. CSV files are saved on the device that runs the report automation. An article that grows too large is split into `- Part 1`, `- Part 2` and so on.
:::

## Report Columns

| Column Name | Appears In | Description |
| ----------- | ---------- | ----------- |
| Organization | Global only | The organization the device belongs to. |
| Location | Both | The location the device belongs to. |
| Device | Both | The device name. |
| LastContact | Both | Date and time the device last contacted NinjaOne. |
| LastUser | Both | The last user who logged in. |
| DeviceType | Both | The type of device, such as `Laptop`, `Desktop` or `Virtual Server`. |
| OS | Both | The operating system. |
| OSBuild | Both | The operating system build number. |
| Manufacturer | Both | The device manufacturer. |
| Model | Both | The device model. |
| Defender Audit | Both | `Product, License Plan, Onboarding Status, Managed By, Running Mode, Platform Version, Service Version, Engine Version, Security Intelligence Version, Security Intelligence Updated, Last Quick Scan, Last Full Scan, Antivirus Service, Endpoint Sensor Service, Data Collection Time, Query Error` |

## Report Settings

Values used in the [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation to build this report.

| Script Variable | Value |
| --------------- | ----- |
| Report Output | Knowledge Base Articles and Local CSV Files |
| Custom Field Name | `cpvalMsDefenderAudit` |
| Report Scope | All Organizations and Global |
| Organization Names | All organizations |
| Organization KB Article Name | Microsoft Defender Audit |
| Organization KB Folder Name | Dataviews/Defender Audit |
| Organization Additional Columns | Location, Device, LastContact, LastUser, DeviceType, OS, OSBuild, Manufacturer, Model |
| Organization Exclude Columns | Leave Blank |
| Global KB Article Name | Microsoft Defender Audit |
| Global KB Folder Name | Dataviews/Defender Audit |
| Global Additional Columns | Location, Device, LastContact, LastUser, DeviceType, OS, OSBuild, Manufacturer, Model |
| Global Exclude Columns | Leave Blank |
| Local Folder Name | Defender Audit |
| Local File Name | MS Defender Audit |
| Filter | Leave Blank |
| Device Category | All |
| Multipart | `True` |
| Instance URL | The NinjaOne instance of the partner, for example `us2.ninjarmm.com` |

![Report Settings](../../../static/img/docs/7e64fd93-e983-467f-9c52-93d442035773/sample-run.webp)

## Dependencies

- [Automation: WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687)
- [Automation: Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684)
- [Custom Field: cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46)
- [Solution: Microsoft Defender Audit - Ninja](/docs/8bc6652b-71b3-41d3-8c49-7389b13df5fa)

## Global Article Sample Screenshot

![Global Article](../../../static/img/docs/7e64fd93-e983-467f-9c52-93d442035773/global.webp)

## Organization Article Sample Screenshot

![Organization Article](../../../static/img/docs/7e64fd93-e983-467f-9c52-93d442035773/org.webp)

## CSV Folder Sample Screenshot

The global CSV file, and the `Organization_Level_Reports` folder with one CSV file per organization.

![CSV Folder](../../../static/img/docs/7e64fd93-e983-467f-9c52-93d442035773/details.webp)

## Changelog

### 2027-01-01

- Initial version of the document.