---
id: '444f9b43-bed0-4b67-8530-d18410bf8591'
slug: /444f9b43-bed0-4b67-8530-d18410bf8591
title: 'Shadow Copy Statistics - NinjaOne'
title_meta: 'Shadow Copy Statistics - NinjaOne'
keywords: ['shadow-copy', 'vss', 'volume-shadow-copy', 'shadow-storage', 'restore-points', 'audit-report', 'ninjaone']
description: 'Collects Volume Shadow Copy and shadow storage statistics from Windows devices into WYSIWYG custom fields, with optional organization and global reports as Knowledge Base articles and CSV files.'
tags: ['backup', 'storage', 'auditing', 'report', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-08
---

## Purpose

This solution collects Volume Shadow Copy statistics from Windows servers and workstations. It shows which volumes hold shadow copies, how many there are, when the oldest and latest were created, and how much shadow storage each drive uses compared with its limit. The results are stored in two WYSIWYG custom fields on each device and can be published as organization and global reports.

Use it to confirm that shadow copies are being created, to see how far back the restore points go, and to find drives whose shadow storage is close to its limit. It is the NinjaOne version of the ConnectWise Automate solution [Windows - Shadow Copy - Statistics](/docs/f6f9a30f-1310-4f65-8daa-3609e9f8510f).

**Platform:** `NinjaRMM`

## How It Works

**Collect:** Two automations run on Windows devices:

- [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) lists every volume that holds shadow copies and stores the list in [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e).
- [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) collects the shadow storage usage and limit of each local fixed drive and stores it in [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe).

**Report (optional):** The [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation runs on one device and turns each custom field into organization and global Knowledge Base articles and CSV files.

The two automations answer different questions, so run both:

| | Audit Shadow Copies Complete Statistics | Get Shadow Copy Stats |
| :--- | :--- | :--- |
| Volumes listed | Every volume with at least one shadow copy, including mount points and volumes without a drive letter | Local fixed drives with a drive letter that have shadow storage configured. Every local fixed drive when `ShowAllVolumes` is checked. |
| Drive size and free space | Yes. `N/A` for volumes without a drive letter. | Yes |
| Shadow storage used and maximum | No | Yes |
| Shadow copy count, oldest and latest | Yes | Yes |
| Custom field | [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) | [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) |

---

## Associated Content

### Custom Fields

| Name | Default | Example | Level | Managed By | Function |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) | *(blank)* | *HTML table* | Device | Automation | Stores the volumes that hold shadow copies, with the shadow copy count and the oldest and latest shadow copy dates. Filled by [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91). |
| [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) | *(blank)* | *HTML table* | Device | Automation | Stores the shadow storage usage, shadow storage limit, shadow copy count and shadow copy dates of each local fixed drive. Filled by [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d). |
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | *(blank)* | `8GIo0Y646lsxWXj5HBO6RcUoKY7` | System | Manual | Optional. Only needed for the reports. Identifies the API application the report automation signs in as. |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | *(blank)* | `67h5w58GIo0Y646lsxWXj5...` | System | Manual | Optional. Only needed for the reports. Authenticates that API application. |

### Automations

| Name | Function |
| :--- | :--- |
| [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91) | Lists every volume that holds shadow copies and stores the list in [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) as an HTML table. |
| [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d) | Collects the shadow storage statistics of each local fixed drive and stores them in [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) as an HTML table. |
| [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) | Optional. Builds the Knowledge Base articles and CSV files from both custom fields. |

### Audit Reports

| Name | Function |
| :--- | :--- |
| [Shadow Copy Audit](/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7) | Lists every volume that holds shadow copies on each Windows device, with the shadow copy count and the oldest and latest shadow copy dates. Built from [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e). |
| [Shadow Copy Stats](/docs/f10bfe10-b26c-4831-b8bf-788a358b797c) | Lists the shadow storage usage and limit, shadow copy count and shadow copy dates of each local fixed drive. Built from [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe). |

---

## Implementation

### Step 1: Create the Custom Fields

- [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e)
- [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe)

Set the **Automations** permission of both fields to **Read/Write**. If the reports will be used, also set their **API** permission to **Read Only** or **Read/Write**.

### Step 2: Create the Automations

- [Audit Shadow Copies Complete Statistics](/docs/6e23601f-130e-4895-8539-4e435f1e3a91)
- [Get Shadow Copy Stats](/docs/2e9f1e86-8cf9-4df1-8768-ae6cb935eb3d)

Set **Run As** to `System` for both.

### Step 3: Schedule the Data Collection

Run both automations every 24 hours on Windows servers and workstations, for example as scheduled automations in the Windows server and workstation policies. Leave `ShowAllVolumes` unchecked on **Get Shadow Copy Stats** unless drives without shadow storage should also be listed.

After the first run, open a device and check that both custom fields show a table.

### Step 4 (Optional): Set Up the Reports

Skip this step if the partner does not need reports. The data is still collected and kept on each device in the [cPVAL Shadow Copy Audit](/docs/016b96aa-2868-4565-bf2d-a3b9802b6a0e) and [cPVAL Shadow Copy Stats](/docs/f4442092-9230-47f4-b73e-2046a83bbffe) custom fields.

1. **API application and credentials:** Create the NinjaOne API application and fill the [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) and [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) fields, as described in [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687). If they are already set up for another ProVal reporting solution, reuse them.
2. **Report automation:** Create the [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation, if it does not exist yet.
3. **Schedule:** Create one schedule per report against **one** device, such as a server that is always online. Run them after the shadow copy data collection. Use the values listed in the **Report Settings** section of each Audit Report:
   * [Audit - Shadow Copy Audit](/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7)
   * [Audit - Shadow Copy Stats](/docs/f10bfe10-b26c-4831-b8bf-788a358b797c)

:::note  
Knowledge Base articles need the **NinjaOne Documentation** app. Without it, set **Report Output** to **Local CSV Files** to create only the CSV files on the device that runs the report.  
:::

## FAQs

**Q. Do I need both automations?**  
**A:** Yes, if you need the full picture. **Audit Shadow Copies Complete Statistics** covers every volume that holds shadow copies, including mount points. **Get Shadow Copy Stats** is the only one that shows how much shadow storage each drive uses and its limit.

**Q. Does the solution create, change or delete shadow copies?**  
**A:** No. Both automations only read shadow copy information and write it to the custom fields.

**Q. Why does a device show `No Shadow Copy Found` or `No volumes with shadow copy storage configured`?**  
**A:** The device has no shadow copies, or no drive has shadow storage configured. Shadow copies are usually not turned on for that device. The automations still succeed.

**Q. Why do Size and Free Space show `N/A` in cPVAL Shadow Copy Audit?**  
**A:** The volume has no drive letter, for example a mount point. Size and free space are only read for lettered drives.

**Q. Do I need the reports?**  
**A:** No. They are optional. Without them, the shadow copy statistics are still collected and kept on each device in its custom fields.

**Q. What do I need for the Knowledge Base articles?**  
**A:** The **NinjaOne Documentation** app, an API application with its credentials in [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) and [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e), API access on both custom fields, and the [WYSIWYG Custom Field Report - Organization and Global KB](/docs/67df14cd-3c20-4a40-bb7a-80caae242687) automation. Without the Documentation app, the report can create CSV files only.

**Q. How current are the reports?**  
**A:** They show the data from the last collection on each device. Schedule the reports after the shadow copy data collection so they pick up the latest data.

**Q. Where are the CSV files saved?**  
**A:** On the device that runs the report automation, under `C:\ProgramData\_Automation\Report\Shadow Copy\`. The exact paths are listed in the [Audit - Shadow Copy Audit](/docs/e3bebe91-2998-430b-ba38-5ea55ca2fad7) and [Audit - Shadow Copy Stats](/docs/f10bfe10-b26c-4831-b8bf-788a358b797c) reports.

---

## Changelog

### 2026-12-08

- Initial version of the document
