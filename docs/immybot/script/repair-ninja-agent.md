---
id: '4c41ad32-8657-4e83-bf6e-e9e5072f4a92'
slug: /4c41ad32-8657-4e83-bf6e-e9e5072f4a92
title: 'Repair Ninja Agent'
title_meta: 'Repair Ninja Agent'
keywords: ['immybot', 'ninjaone', 'ninja-agent', 'repair', 'reinstall', 'msi']
description: 'ImmyBot script that repairs the NinjaOne agent on a machine, and reinstalls it from the given MSI when its service does not stay running.'
tags: ['installation', 'recovery', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Description

This ImmyBot script repairs the NinjaOne agent on a machine. The NinjaOne automation [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) starts it through the ImmyBot API on the Windows machines that are offline in NinjaOne but online in ImmyBot, and passes it the NinjaOne agent MSI of the machine's location from [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6).

The script gets `Repair-NinjaAgent.ps1` from the ProVal content repository, checks that it is the published and signed version, and runs it with the installer. `Repair-NinjaAgent.ps1` restarts the `NinjaRMMAgent` service and watches it for up to 5 minutes. When the service does not stay running, the agent is uninstalled and installed again from the MSI. When the service does not exist, the agent is installed.


## Parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `Installer` | String | Yes | The NinjaOne agent MSI, as an http(s) URL, a local path or a UNC path. A URL is downloaded only when the agent has to be installed or reinstalled. When the script runs as System, a UNC path must be readable by the computer account. |

:::note  

- Keep the `Installer` parameter in the `param()` block, and save the script. [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) reads the parameters of the **saved** script, so it does not see unsaved changes in the ImmyBot editor.
- After saving, note the script ID shown in the address bar, and set it as the **Immy Script ID** of the [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task.  
![Image1](../../../static/img/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92/image1.webp)

:::

## Script Settings

| Setting | Value |
| ------- | ----- |
| Name | `Repair Ninja Agent` |
| Type | `Task` |
| Execution Context | `System` |
| Language | `PowerShell` |

## Requirements

- Windows PowerShell 5.1, run as System
- HTTPS access to `contentrepo.net` on every run, for the thumbprint list, the SHA256 and the script
- HTTPS access to the PowerShell Gallery on the first run on a machine, because `Repair-NinjaAgent.ps1` installs the Strapper module when it is missing

## Output

- Script output in ImmyBot: the log of the run
- Log file: `C:\ProgramData\_Automation\Script\Repair-NinjaAgent\Repair-NinjaAgent-log.txt`
- Error log: `C:\ProgramData\_Automation\Script\Repair-NinjaAgent\Repair-NinjaAgent-error.txt` (only when the repair failed)

## Dependencies

- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
- [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Script Creation

[Script Configuration](https://github.com/ProVal-Tech/immybot/blob/main/scripts/repair-ninja-agent.ps1)

Follow the [Script Creation Guide](/docs/c2975ff8-5569-488f-b737-398e3156a182) to add the script to ImmyBot.

## Changelog

### 2026-12-21

- Initial version of the document
