---
id: '6a70396e-c7cc-49d4-9a06-620e2bd462e9'
slug: /6a70396e-c7cc-49d4-9a06-620e2bd462e9
title: 'Autofix - Out of Date Cumulative Update'
title_meta: 'Autofix - Out of Date Cumulative Update'
keywords: ['cumulative', 'update', 'autofix', 'windows', 'reboot', 'reboot-prompts', 'patching']
description: 'Installs the latest Cumulative Update on computers that have not had one installed in the last 75 days, asks workstation users to restart with the Reboot Prompts solution, and checks the result after the restart.'
tags: ['reboot', 'software', 'update', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Purpose

Installs the most recent Cumulative Update (CU) on computers where a CU hasn't been installed in the last 75 days, and reports the result.

The [Latest Cumulative Update Audit](/docs/8f2741e6-ef04-4a1e-804d-f481469e8beb) solution finds the out-of-date computers. Once a week, the [Out of Date Cumulative Update (Autofix)](/docs/5170978d-feb6-455c-8806-20224e27d923) task installs the latest CU on them, where the `Out_of_Date_CU_Autofix` custom fields allow it. Workstations are asked to restart through the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution, while servers manage their own restart. After the restart, the [Out of Date Cumulative Update (Post Reboot Verification)](/docs/34205607-a9c5-463b-9a45-9f7ac02c0d71) task checks that the CU is installed.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **Targets Out-of-Date Computers Only** – Only computers whose latest CU is older than 75 days, as found by the Latest Cumulative Update Audit solution, are patched.
- **Settings at Every Level** – Turn the autofix on for a company, then override it per site or endpoint. Servers are turned on separately.
- **Restart Prompts for Workstations** – After the install, the task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable`, and the Reboot Prompts solution asks the user to restart until the computer restarts.
- **Checked After the Restart** – The verification task confirms the CU after the restart and marks the computer `Installed` or `Failed`.
- **Status on the Endpoint** – `Out_of_Date_CU_Autofix_Result` and `Out_of_Date_CU_Autofix_Date` show the result and the install date.

### Important Caveats & Behavior

- **Reboot Prompts Replaces Reboot Prompter** – The task now sets OP_Enable_Reboot_Prompts instead of the `Prompter_RebootPending` field of the deprecated Reboot Prompter solution. If you set up this solution before, update Row 7d(v){2} of the [Out of Date Cumulative Update (Autofix)](/docs/5170978d-feb6-455c-8806-20224e27d923) task as its document describes.
- **Workstations Are Prompted, Servers Aren't** – Servers keep managing their own restart. A server stays `Reboot Pending` until it restarts.
- **Supported Operating Systems** – Microsoft Windows 10, Windows 11, Windows Server 2016, Windows Server 2019 and Windows Server 2022. Feature builds of Windows 10 and 11 that are out of support aren't patched.
- **Long Installs** – The install step allows up to 2 hours. Schedule the task outside business hours.
- **Needs the Audit Solution** – Without the Latest Cumulative Update Audit solution, no computer joins the [Out of Date CU _ Autofix Required](/docs/7ef49988-2b75-441e-9373-bda734a03ea1) group, and nothing is patched.

## How It Works

1. The Cumulative Update Audit task of the Latest Cumulative Update Audit solution writes `Failed` to the Latest Cumulative Update custom field when the latest CU is older than 75 days. The computer joins the Out of Date CU _ Autofix Required group.
2. Once a week, the Autofix task reads the `Out_of_Date_CU_Autofix` fields at the company, site and endpoint level. When the autofix is turned off for the computer, it stops.
3. Otherwise, it installs the latest available CU. A failed install sets `Out_of_Date_CU_Autofix_Result` to `Failed`.
4. A successful install sets the result to `Reboot Pending` and stores the install date. On workstations, the task sets OP_Enable_Reboot_Prompts to `Enable`, and the Reboot Prompts solution asks the user to restart.
5. The computer joins the [Out of Date CU _ Reboot Pending](/docs/87d623c4-d8e2-4c25-b838-f9c0dee5043d) group. Every day, the Post Reboot Verification task checks whether it has restarted.
6. After the restart, the verification task runs the Cumulative Update Audit again. The result becomes `Installed` when the CU is current, or `Failed` when it isn't, and the computer joins the [Out of Date CU _ Install Failure](/docs/12423bcf-17d9-417e-ad6e-b862dd04f184) group.

## Prerequisites

- The [Latest Cumulative Update Audit](/docs/8f2741e6-ef04-4a1e-804d-f481469e8beb) solution.
- The [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution, to ask workstation users to restart.

## Associated Content

### Solutions

| Name | Purpose |
|---|---|
| [Latest Cumulative Update Audit](/docs/8f2741e6-ef04-4a1e-804d-f481469e8beb) | Finds the computers where a CU hasn't been installed in the last 75 days. |
| [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) | Asks workstation users to restart after the install. |

### Custom Fields

| Name | Level | Type | Purpose |
|---|---|---|---|
| [Out_of_Date_CU_Autofix](/docs/00c4b9c6-ded8-4cde-ba74-47437724d206) | Company | Dropdown | `Enable` turns on the autofix for workstations, and `Servers as well` for servers too. Defaults to `Disable`. |
| [Out_of_Date_CU_Autofix](/docs/7eb4d98b-4199-4f59-a28f-bfdf50f3e36a) | Site | Dropdown | Overrides the company setting for the site: `Disable`, `Disable for Servers`, `Enable for Servers` or `Enable`. |
| [Out_of_Date_CU_Autofix](/docs/a9e84f5a-0afa-44ef-98b7-c5a70f6a25ea) | Endpoint | Dropdown | `Enable` or `Disable` for one endpoint, whatever the company and site settings say. |
| [Out_of_Date_CU_Autofix_Result](/docs/2d24daab-16cb-4b2d-b7e6-0e757b4f2523) | Endpoint | Text | Result of the autofix: `Reboot Pending`, `Installed` or `Failed`. |
| [Out_of_Date_CU_Autofix_Date](/docs/044210c4-14ae-4996-ab9f-009290bf05e4) | Endpoint | Text | Install date of the latest CU installed by the Autofix task. |
| [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) | Endpoint | Dropdown | Set to `Enable` by the Autofix task on workstations, so the Reboot Prompts solution asks the user to restart. Part of the Reboot Prompts solution. |

### Device Groups

| Name | Type | Purpose |
|---|---|---|
| [Out of Date CU _ Autofix Required](/docs/7ef49988-2b75-441e-9373-bda734a03ea1) | Dynamic | Computers where the Latest Cumulative Update field contains `Failed`, because no CU was installed in the past 75 days. |
| [Out of Date CU _ Reboot Pending](/docs/87d623c4-d8e2-4c25-b838-f9c0dee5043d) | Dynamic | Computers where the Autofix task installed a CU and a restart is pending. |
| [Out of Date CU _ Install Failure](/docs/12423bcf-17d9-417e-ad6e-b862dd04f184) | Dynamic | Computers where the CU still wasn't installed after the restart. |

### Tasks

| Name | Purpose |
|---|---|
| [Out of Date Cumulative Update (Autofix)](/docs/5170978d-feb6-455c-8806-20224e27d923) | Installs the latest available CU on the computers where a CU hasn't been installed in the last 75 days. Scheduled weekly. |
| [Out of Date Cumulative Update (Post Reboot Verification)](/docs/34205607-a9c5-463b-9a45-9f7ac02c0d71) | Checks after the restart whether the CU installed by the Autofix task succeeded. Scheduled daily. |

### Custom Table

| Name | Purpose |
|---|---|
| [Windows OS Support Date](/docs/938cd822-f6a3-4ee3-add2-62b407e45622) | Works for CW Automate. |

## Implementation

### Step 1: Implement the Required Solutions

Implement the following solutions first:

- [Solution: Latest Cumulative Update Audit](/docs/8f2741e6-ef04-4a1e-804d-f481469e8beb)
- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)

### Step 2: Create the Custom Fields

- [Custom Field: Company - Out_of_Date_CU_Autofix](/docs/00c4b9c6-ded8-4cde-ba74-47437724d206)
- [Custom Field: Site - Out_of_Date_CU_Autofix](/docs/7eb4d98b-4199-4f59-a28f-bfdf50f3e36a)
- [Custom Field: Endpoint - Out_of_Date_CU_Autofix](/docs/a9e84f5a-0afa-44ef-98b7-c5a70f6a25ea)
- [Custom Field: Endpoint - Out_of_Date_CU_Autofix_Result](/docs/2d24daab-16cb-4b2d-b7e6-0e757b4f2523)
- [Custom Field: Endpoint - Out_of_Date_CU_Autofix_Date](/docs/044210c4-14ae-4996-ab9f-009290bf05e4)

### Step 3: Create the Device Groups

- [Device Group: Out of Date CU _ Autofix Required](/docs/7ef49988-2b75-441e-9373-bda734a03ea1)
- [Device Group: Out of Date CU _ Reboot Pending](/docs/87d623c4-d8e2-4c25-b838-f9c0dee5043d)
- [Device Group: Out of Date CU _ Install Failure](/docs/12423bcf-17d9-417e-ad6e-b862dd04f184)

### Step 4: Create and Schedule the Tasks

- [Task: Out of Date Cumulative Update (Autofix)](/docs/5170978d-feb6-455c-8806-20224e27d923): once a week against the Out of Date CU _ Autofix Required group.
- [Task: Out of Date Cumulative Update (Post Reboot Verification)](/docs/34205607-a9c5-463b-9a45-9f7ac02c0d71): once a day against the Out of Date CU _ Reboot Pending group.

### Step 5: Turn On the Autofix

Set the company-level [Out_of_Date_CU_Autofix](/docs/00c4b9c6-ded8-4cde-ba74-47437724d206) to `Enable` for workstations, or `Servers as well` to include servers. Use the site and endpoint fields for exceptions.

You'll know it worked when `Out_of_Date_CU_Autofix_Result` shows `Reboot Pending` on the patched computers after the weekly run, workstation users get a restart prompt, and the result changes to `Installed` after the restart.

## FAQ

### Q: How do the company, site and endpoint settings combine?

> The endpoint field wins over the site and company fields, and the site field wins over the company field. For example, a company set to `Enable` with one site set to `Disable` patches every workstation except those of that site. The custom field documents list every option.

### Q: How do I include servers?

> Set the company field to `Servers as well`, or the site field to `Enable for Servers` for one site. To exclude the servers of one site from a company set to `Servers as well`, set its site field to `Disable for Servers`.

### Q: Why wasn't a computer patched?

> Check these points in order:
>
> 1. The computer runs a supported operating system and a feature build that's still in support.
> 2. It's in the [Out of Date CU _ Autofix Required](/docs/7ef49988-2b75-441e-9373-bda734a03ea1) group, so the Latest Cumulative Update field contains `Failed`.
> 3. The `Out_of_Date_CU_Autofix` fields allow the autofix for it. Servers need `Servers as well` or `Enable for Servers`.
> 4. It was online when the weekly task ran. The task's script log shows what happened on the computer.

### Q: How are users asked to restart?

> On workstations, the Autofix task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable` after the install. The [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution then prompts the user until the computer restarts, and sets the field back to `Disable`. Its company fields control how often and when the user is prompted.

### Q: Are servers restarted?

> No. Servers manage their own restart, for example through a maintenance window. Until the server restarts, it stays `Reboot Pending`, and the verification task logs `Still reboot pending`.

### Q: I used Reboot Prompter with this solution. What do I change?

> Implement the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution, then change Row 7d(v){2} of the [Out of Date Cumulative Update (Autofix)](/docs/5170978d-feb6-455c-8806-20224e27d923) task to set OP_Enable_Reboot_Prompts to `Enable` instead of setting Prompter_RebootPending to `True`. Then remove the Reboot Prompter content listed in the Reboot Prompts document.

### Q: What do the results mean?

> - `Reboot Pending`: the CU was installed and the computer hasn't restarted yet.
> - `Installed`: the computer restarted and the CU is current.
> - `Failed`: the install failed, or the CU still wasn't current after the restart. The computer joins the [Out of Date CU _ Install Failure](/docs/12423bcf-17d9-417e-ad6e-b862dd04f184) group.

### Q: How do I change the 75-day threshold?

> Change the `Threshold_Days` variable in Row 1 of the Cumulative Update Audit task of the [Latest Cumulative Update Audit](/docs/8f2741e6-ef04-4a1e-804d-f481469e8beb) solution. Computers whose latest CU is older than that number of days are marked `Failed` and patched.

### Q: Does the solution create tickets?

> No. Use the [Out of Date CU _ Install Failure](/docs/12423bcf-17d9-417e-ad6e-b862dd04f184) group to find the computers where the install failed.

## Changelog

### 2026-12-07

- Replaced the deprecated Reboot Prompter solution with the Reboot Prompts solution for workstation restart prompts.
- Rewrote the document in the current solution format and added FAQs.

### 2025-04-10

- Initial version of the document
