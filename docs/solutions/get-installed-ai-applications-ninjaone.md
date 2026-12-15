---
id: '12c916cc-9d42-4268-a653-4659da8d6cfb'
slug: /12c916cc-9d42-4268-a653-4659da8d6cfb
title: 'Get-Installed-AI-Applications-NinjaOne'
title_meta: 'Get-Installed-AI-Applications-NinjaOne'
keywords: ['ai', 'artificial intelligence', 'ai applications', 'copilot', 'chatgpt', 'claude', 'gemini', 'browser extensions', 'inventory', 'audit', 'ninjaone']
description: 'Finds the AI applications, AI browser extensions and built-in browser AI features on Windows devices and shows them in NinjaOne custom fields.'
tags: ['auditing', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-14
---

## Purpose

This solution shows which AI software is on your Windows devices. Staff often install AI apps, AI browser extensions and AI command-line tools without IT knowing, and modern browsers now ship with their own AI features turned on. This solution finds them all, so you can see where AI tools are in use and decide what to allow, remove or turn off by policy.

The [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc) automation scans each device and writes what it finds to two custom fields. [cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45) holds a full table with the details of each item, and [cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0) holds just the names, for quick filtering and searching.

**Platform:** `NinjaOne`

### Key Capabilities

- **Finds installed AI apps** – Checks the programs installed for the whole device and for each user, and Microsoft Store apps, for well-known AI tools such as ChatGPT, Claude, Copilot, Gemini, Ollama, LM Studio and Cursor.
- **Finds AI command-line tools** – Detects Claude Code, OpenAI Codex, Gemini CLI and similar tools installed for any user, including installs that don't appear in the installed programs list.
- **Finds AI browser extensions** – Checks every user profile in Google Chrome, Microsoft Edge, Brave, Vivaldi, Opera and Mozilla Firefox, and records the user, browser profile and extension ID for each extension.
- **Reports built-in browser AI features** – Lists features such as Copilot in Microsoft Edge, Gemini in Chrome, Leo AI in Brave, the AI features in Firefox and Aria in Opera, and, where the browser offers a policy for the feature, shows whether that policy has turned it off.
- **Finds downloaded AI models** – Reports any Gemini Nano model that Google Chrome has downloaded to a user's profile.
- **Two views of the results** – A detailed table for review and reporting, and a list of names that is easy to filter and search.
- **Changes no settings** – The scan only reads the device. It changes no settings and removes nothing. The only things it adds are its results file and the supporting PowerShell module it needs.

### Important Caveats & Behavior

- **Built-in browser features show on almost every device** – Microsoft Edge is part of Windows, so Copilot in Microsoft Edge and the on-device AI model in Microsoft Edge are listed on nearly every device. The policy status in the table tells you whether they are turned off. The names list is therefore rarely empty.
- **Matching is by name** – Software is found by matching its name against a list of AI keywords, so an unrelated program with a matching word can be listed. For example, CrowdStrike Falcon Sensor matches the keyword Falcon. Review the results before acting on them.
- **Finding AI software does not fail the automation** – The automation shows as failed only when it cannot finish, for example when the supporting module cannot be downloaded, the results file cannot be saved or a custom field cannot be updated. Use the cPVAL AI Applications Details field, not the automation result, to find devices with AI software.
- **Results appear after the next sync** – NinjaOne updates the custom fields after the device's next sync, usually within a few minutes of the run.
- **Results are a snapshot** – The fields show what was found at the last run. Schedule the automation so the results stay current.
- **Very long lists are shortened** – If a device has more results than a field can hold, the last results are left out and a final line says how many are shown. The full list is always kept on the device in `C:\ProgramData\_Automation\Script\Get-InstalledAIApplications\Get-InstalledAIApplications.json`.
- **Internet access is needed** – Each run loads a supporting PowerShell module from `contentrepo.net` and the PowerShell Gallery. A device without this access cannot complete the scan, and the automation shows as failed.

## How It Works

1. A policy schedule, or a technician, starts the Get - Installed AI Applications automation on a Windows device. It runs as System.
2. The automation checks the installed programs, Microsoft Store apps, AI command-line tools and the browser extensions of every user profile.
3. For each installed browser, it reports the built-in AI features and the policy setting that controls each one.
4. It writes a table of everything it found to cPVAL AI Applications Audit and the names to cPVAL AI Applications Details. It also keeps a copy of the results on the device.
5. The activity log shows the results and whether each custom field was updated.

## Prerequisites

- Windows 10 or later, or Windows Server 2016 or later
- PowerShell 5.1
- Outbound internet access to `contentrepo.net` and the PowerShell Gallery
- NinjaOne permissions to create global custom fields, add automations and edit policies

## Associated Content

### Custom Fields

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45) | `Device` | `WYSIWYG` | Stores a table of every AI item found on the device, with its version, publisher or policy status, install date, where it was found and when the scan ran. |
| [cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0) | `Device` | `Multi-line` | Stores the names of the AI items found on the device, one per line. Empty when nothing is found. |

### Automation

| Name | Purpose |
|---|---|
| [Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc) | Scans the device for AI applications, AI command-line tools, AI browser extensions and built-in browser AI features, and updates both custom fields. Runs on a policy schedule or on demand. |

## Implementation

### Step 1: Create the custom fields

Create both custom fields as global custom fields with the Device scope. Set Automations to Read/Write on both, and Technician to Read Only so technicians can see them on the device page. Set API to Read Only on cPVAL AI Applications Audit if you want to include it in reports. Put both fields on a custom field tab, for example cPVAL AI Applications, so they show together.

- [Custom Field: cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45)
- [Custom Field: cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0)

### Step 2: Add the automation

Import the automation from the ProVal - Content Community into your automation library. Set Run As to System and Architecture to 64-bit. No script variables are needed.

- [Automation: Get - Installed AI Applications](/docs/a9c4a45f-c174-406d-a369-325f3decc6dc)

### Step 3: Schedule the automation

Add the automation as a scheduled automation to the policies of the Windows devices you want to audit. Running it once a week is usually enough. You can also run it on demand from a device.

### Step 4: Test on one device

Run the automation on a test device. The activity log should show a table of the items found, a PASS line for each custom field and a final Success line.

You'll know it worked when, a few minutes after the run, the device's custom field tab shows the table in cPVAL AI Applications Audit and the names in cPVAL AI Applications Details.

## FAQ

### Q: The automation shows Success, but the custom fields are empty. What should I check?

> The automation wrote the values, but NinjaOne isn't showing them yet. Check these in order:
>
> 1. Wait a few minutes and refresh the device page. The fields update after the device's next sync.
> 2. If the fields were created just before the run, run the automation again. A device may not know about brand-new fields right away.
> 3. Make sure Technician is set to Read Only on both fields. A field set to None doesn't show on the device page.
> 4. Make sure both fields are global custom fields with the Device scope.
> 5. Make sure Automations is set to Read/Write on both fields.

### Q: Why is Copilot in Microsoft Edge listed on every device?

> Microsoft Edge is part of Windows, so its built-in AI features are listed whenever Edge is installed. The publisher column shows the policy status. When a policy turns the feature off, it shows Disabled together with the policy name and value. When no policy is set, it shows Not configured, which means users can use the feature.

### Q: Why did the automation fail?

> It fails only when it cannot finish. The last lines of the activity log give the reason. The most common causes are:
>
> - A custom field could not be updated. The log shows a FAIL line with the field name and the reason, usually a field name that doesn't match or Automations not being set to Read/Write.
> - The supporting module could not be downloaded, because the device can't reach `contentrepo.net` or the PowerShell Gallery.
> - The automation is not set to run as System.

### Q: A program that isn't AI software is listed. Why?

> Programs are found by matching their names against a list of AI keywords, so a program with a matching word is listed too. For example, CrowdStrike Falcon Sensor matches the keyword Falcon. The keyword list can be replaced by adding a script variable named Keywords to the automation, holding your own comma-separated list.

### Q: How do I see which devices have AI software across all clients?

> Add the cPVAL AI Applications Details field as a column in the device list, or filter devices on that field. For a report of the full tables, include cPVAL AI Applications Audit in a custom field report, with API set to Read Only on the field.

### Q: Does the automation change or remove anything on the device?

> No. It only reads the device, changes no settings and removes nothing. It saves its results file and installs the supporting PowerShell module it needs. To remove AI software or turn off browser AI features, use your normal software removal process or browser policies.

## Changelog

### 2026-12-14

- Initial version of the document