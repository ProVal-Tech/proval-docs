---
id: '8bc6652b-71b3-41d3-8c49-7389b13df5fa'
slug: /8bc6652b-71b3-41d3-8c49-7389b13df5fa
title: 'Microsoft Defender Audit - Ninja'
title_meta: 'Microsoft Defender Audit - Ninja'
keywords: ['microsoft', 'defender', 'antivirus', 'endpoint', 'audit', 'report']
description: 'Audits Microsoft Defender on Windows devices and reports the results in NinjaOne.'
tags: ['auditing', 'report', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Purpose

This solution shows which Microsoft Defender product is on each Windows device, which versions it has, and whether it is running.

The automation checks the device and saves the result to a custom field. The report collects the results from all devices in one place.

**Platform:** `NinjaOne`

### Key Capabilities

- **Product check** – Shows if the device has Defender Antivirus only, or is onboarded to Defender for Endpoint or Defender for Business.
- **Version check** – Shows the platform, service, engine and security intelligence versions.
- **Health check** – Shows the service status, running mode and last scan dates.
- **Reporting** – Creates one report for all organizations and one for each organization.

### Important Caveats & Behavior

- **Defender for Servers needs a check** – This product name is based on a folder on the device. Confirm the plan in Azure.
- **Old results are replaced** – Each run replaces the previous result in the custom field.
- **No changes to Defender** – The automation only reads information.

## How It Works

1. The [Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684) automation runs on each Windows device.
2. It saves the result to the [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46) custom field.
3. The [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation runs on one device and reads the custom field from all devices.
4. It creates the [Microsoft Defender Audit Report](/docs/7e64fd93-e983-467f-9c52-93d442035773) as Knowledge Base articles and CSV files.

## Prerequisites

- For the report: a NinjaOne API application with the `Monitoring` and `Management` scopes.
- For Knowledge Base articles: the **NinjaOne Documentation** app.

## Associated Content

### Custom Fields

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46) | Device | WYSIWYG | Stores the audit result. |
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | System | Secure | Stores the API Client ID. Needed for the report only. |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | System | Secure | Stores the API Client Secret. Needed for the report only. |

### Automations

| Name | Purpose |
|---|---|
| [Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684) | Checks Defender on the device and updates the custom field. |
| [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) | Creates the report from the custom field. |

### Report

| Name | Purpose |
|---|---|
| [Microsoft Defender Audit Report](/docs/7e64fd93-e983-467f-9c52-93d442035773) | Shows the Defender details of all audited devices. |

## Implementation

### Step 1: Create the custom field

Create the custom field below. Set **Automations** to `Read/Write` and **API** to `Read Only`.

- [Custom Field: cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46)

### Step 2: Create the audit automation

Import the automation below. Set **Run As** to `System` and **Architecture** to `64-bit`.

- [Automation: Microsoft Defender Audit - Ninja](/docs/dc7c73ed-0457-4914-b72c-17246ed86684)

### Step 3: Test on one device

Run the automation on one Windows device. Check that the custom field shows a table.

### Step 4: Schedule the audit

Schedule the automation to run daily on Windows workstations and servers.

### Step 5: Set up the API credentials

Create the API application and save its Client ID and Client Secret in the fields below. Skip this step if another ProVal report already uses them.

- [Custom Field: cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88)
- [Custom Field: cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e)

### Step 6: Schedule the report

Schedule the report automation on **one** Windows device that is always online. Set it to run after the audit. Use the values in the **Report Settings** section of the report document.

- [Automation: WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687)
- [Audit Report: Microsoft Defender Audit Report](/docs/7e64fd93-e983-467f-9c52-93d442035773)

You'll know it worked when the **Microsoft Defender Audit** article appears in the Global Knowledge Base and lists your devices.

## FAQ

### Q: Does this change any Defender settings?

> No. It only reads information.

### Q: Why is the custom field empty?

> Check these items:
>
> 1. The automation ran on the device without an error.
> 2. The field name is exactly `cpvalMsDefenderAudit`.
> 3. **Automations** is set to `Read/Write` on the field.
> 4. Wait a few minutes and refresh the page.

### Q: Why is a device missing from the report?

> The custom field on that device is empty. Run the audit on the device, then run the report again.

### Q: Why are the version columns blank?

> Defender is turned off or could not be read. This often happens when another antivirus is installed. If there is a **Query Error** column, it shows the reason.

### Q: Running Mode shows `Passive Mode`. Is this a problem?

> Not always. Defender uses this mode when another antivirus is the main one. Check that the other antivirus is working.

## Changelog

### 2027-01-01

- Initial version of the document