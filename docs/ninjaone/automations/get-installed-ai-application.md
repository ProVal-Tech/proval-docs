---
id: 'a9c4a45f-c174-406d-a369-325f3decc6dc'
slug: /a9c4a45f-c174-406d-a369-325f3decc6dc
title: 'Get - Installed AI Applications'
title_meta: 'Get - Installed AI Applications'
keywords: ['ai', 'artificial intelligence', 'copilot', 'chatgpt', 'claude', 'gemini', 'browser extensions', 'inventory', 'audit']
description: 'Detects installed AI applications, AI browser extensions and built-in browser AI features on Windows devices and stores the results in NinjaOne custom fields.'
tags: ['auditing', 'software', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-14
---

## Overview

- **This automation detects AI applications, AI command-line tools, AI browser extensions and built-in browser AI features on Windows devices. It checks the system and user uninstall registry keys, Appx packages, Claude Code native installs, global npm packages, and the browser extensions of every user profile in Google Chrome, Microsoft Edge, Brave, Vivaldi, Opera and Mozilla Firefox. For each installed browser, it also reports the built-in AI features, such as Copilot in Microsoft Edge and Gemini in Chrome, together with the policy status that controls each one. The results are stored in the cPVAL AI Applications Audit and cPVAL AI Applications Details custom fields, so you can see which devices have AI software and which browser AI features are not managed by policy.**

:::note  
The automation only reads the device and changes nothing on it. It shows as failed only when a custom field cannot be updated; finding AI software does not fail the run. Schedule it in a policy, for example weekly, to keep the custom fields current.
:::

## Requirements

- Windows 10 or later, or Windows Server 2016 or later; workstations and servers
- Run As: `System`
- Architecture: `64-bit`
- PowerShell 5.1
- Internet access to `contentrepo.net` and the PowerShell Gallery to load the Strapper module
- The custom fields listed below, with Automations set to `Read/Write`

## Sample Run

![Image1](../../../static/img/docs/a9c4a45f-c174-406d-a369-325f3decc6dc/Script-sample-run.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45) | `Device`, `Location`, `Organization`, `System` | WYSIWYG | Table of every detected item with its version, publisher, install date, data source and scan time. |
| [cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0) | `Device`, `Location`, `Organization`, `System` | Multi-line | Names of the detected items, one per line, sorted and without duplicates; empty when nothing is found. |4

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `Keywords` | string/text | No | Unchecked | Optional comma separated list of keywords that replaces the default keyword list. |

## Dependencies

* [Custom Field: cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45)
* [Custom Field: cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0)
* [Solution: Get - Installed AI Applications - NinjaOne](/docs/12c916cc-9d42-4268-a653-4659da8d6cfb)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/get-installed-ai-application.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL AI Applications Audit](/docs/dca4a48c-525c-4ec5-ab92-6587218aed45)
- Custom Field: [cPVAL AI Applications Details](/docs/245b8f39-1a05-468b-bb1f-fe33875fdaa0)
- JSON file on the device: `C:\ProgramData\_Automation\Script\Get-InstalledAIApplications\Get-InstalledAIApplications.json`

## Changelog

### 2026-12-14

- Initial version of the document