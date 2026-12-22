---
id: 'a54762e0-a61c-4f8f-8558-3783cafed26f'
slug: /a54762e0-a61c-4f8f-8558-3783cafed26f
title: 'Repair Offline NinjaOne Agents via ImmyBot'
title_meta: 'Repair Offline NinjaOne Agents via ImmyBot'
keywords: ['ninjaone', 'ninja-agent', 'immybot', 'offline', 'repair', 'reinstall', 'immybot-api', 'ninja-api']
description: 'Finds the Windows machines that are offline in NinjaOne but online in ImmyBot, starts an ImmyBot script on each one to repair or reinstall the NinjaOne agent, and saves the result in NinjaOne custom fields.'
tags: ['api', 'custom-fields', 'recovery', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Overview

This automation repairs the NinjaOne agent on Windows machines that NinjaOne reports offline but ImmyBot can still reach. It lists every offline Windows workstation and server in NinjaOne, finds the ImmyBot computer with the same name and, when ImmyBot reports that computer online, starts the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script on it with the NinjaOne agent MSI of the machine's location. That script restarts the agent service, and reinstalls the agent when the service does not stay running.

The automation changes nothing on the device it runs on. It works only through the NinjaOne and ImmyBot APIs:

1. Signs in to NinjaOne and to ImmyBot with the credentials in the API settings custom fields.
2. Loads the ImmyBot script named by **Immy Script ID** from the local or the global ImmyBot script library, and checks that its saved `param()` block has the parameter named by **Immy Script Parameter Name**.
3. Lists every offline Windows workstation and server that the NinjaOne API client can see.
4. Tests the result fields on the first offline machine: writes `Checking` in them and reads them back. When the test fails, nothing is run.
5. For each offline machine:
   - Looks for the ImmyBot computers with the same name, offline computers included, and picks the one that ImmyBot reports online.
   - Reads the installer from [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) of the machine's location. It is read once per location.
   - Starts the ImmyBot script on that ImmyBot computer, with the installer in the script parameter.
   - Saves the result in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) of the offline machine, through the NinjaOne API.

:::note  
Run it on **one** online Windows device, such as a utility server. The offline machines are reached through the APIs, so one run covers every client. The [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task runs it once a day. The automation only starts the ImmyBot runs and does not wait for them: check the output of each run in ImmyBot, and the machine in NinjaOne once its agent is back online.  
:::

## Requirements

- One always-on Windows device, such as a server
- Run As: `System`
- PowerShell 5.1
- HTTPS access from the device to the NinjaOne instance, `login.microsoftonline.com` and the ImmyBot instance
- A NinjaOne API client app for **API Services**, created under **Administration > Apps > API**, with the **Client Credentials** grant type and the **Monitoring** and **Management** scopes. Management is needed to write the result fields.
- A Microsoft Entra ID app registration with a client secret, given API access in ImmyBot
- The [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script saved in ImmyBot, and its script ID
- An installer in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) for each location, set by [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
- The same name for each machine in both tools: the NinjaOne system name must equal the ImmyBot computer name

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| Immy Script ID | String/Text | No | `947` | Numeric ID of the ImmyBot script that repairs the agent, as shown in the address bar when the script is open in ImmyBot. Leave empty to use `947`. |
| Immy Script Parameter Name | String/Text | No | `Installer` | Name of the ImmyBot script parameter that receives the installer, without the `$`. Leave empty to use `Installer`. When the saved script has no parameter with this name but has exactly one parameter, that parameter gets the installer. |

:::note  
Set **Immy Script ID** to the ID that your ImmyBot instance gave the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script when you saved it. The default, `947`, works only when the script has that ID. The parameters are read from the **saved** script, so after you add or rename a parameter in the ImmyBot editor, save the script before the next run.  
![Image1](../../../static/img/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92/image1.webp)
:::

## Sample Run

![Image1](../../../static/img/docs/a54762e0-a61c-4f8f-8558-3783cafed26f/image1.webp)

## Results

Each offline machine gets one of these results. It is written to the activity output and saved in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f).

| Result | Output Tag | Meaning |
| ------ | ---------- | ------- |
| `Script started` | `[PASS]` | The ImmyBot script was started on the online ImmyBot computer. Check its output in ImmyBot. |
| `Offline in ImmyBot` | `[INFO]` | ImmyBot reports every computer with this name offline, so nothing was run. |
| `Not in ImmyBot` | `[INFO]` | No ImmyBot computer has this name. |
| `Skipped` | `[WARNING]` | More than one ImmyBot computer with this name is online, so the automation cannot tell which one is the NinjaOne device, or ImmyBot did not report whether one is online. |
| `No installer` | `[WARNING]` | [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) is empty for the location of the machine. |
| `Error` | `[FAIL]` | An API call failed. The reason is written to the activity output. |

The run succeeds when every offline machine was checked and every result was saved. `Offline in ImmyBot`, `Not in ImmyBot`, `Skipped` and `No installer` are expected results, not failures.

The run is reported as failed when at least one machine got `Error` or its result could not be saved. It also fails, before anything is run, when a script variable or an API settings field is empty or not valid, a sign-in failed, the ImmyBot script cannot be loaded or has no matching parameter, the offline machines cannot be listed, or the test write failed. When the ImmyBot sign-in fails with a known Microsoft Entra ID error, the output says which field to check, for example an Object ID used in place of the Application (client) ID, or an expired client secret.

:::note  
ImmyBot allows 120 API requests a minute, so the automation waits 0.55 seconds before each ImmyBot request. A long list of offline machines takes several minutes.  
:::

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | System | Secure | Read at runtime: client ID of the NinjaOne API client app. |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | System | Secure | Read at runtime: client secret of the NinjaOne API client app. |
| [cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7) | System | Text | Read at runtime: the NinjaOne instance. |
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | System | Secure | Read at runtime: the Microsoft Entra ID domain or tenant ID of the app registration. |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | System | Secure | Read at runtime: the Application (client) ID of the app registration. |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | System | Secure | Read at runtime: the Value of a client secret of the app registration. |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | System | Secure | Read at runtime: the ImmyBot instance. |
| [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) | Location | Text | Read through the API for the location of each offline machine. |
| [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) | Device | Multi-line | Updated through the API with the result of each offline machine. |
| [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) | Device | Text | Updated through the API with the time each offline machine was checked. |

:::note  

- The seven API settings fields are read on the device that runs the automation, so their **Automation** permission must be **Read Only** or **Read/Write**. All seven need a value, or nothing is run.
- [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) is read through the API, so its **API** permission must be **Read Only** or **Read/Write**.
- The two result fields are written through the API while the machine is offline, so they must apply to the offline Windows machines and their **API** permission must be **Read/Write**.

:::

## Dependencies

* [Custom Field: cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88)
* [Custom Field: cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e)
* [Custom Field: cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7)
* [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
* [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
* [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
* [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)
* [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
* [Custom Field: cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f)
* [Custom Field: cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e)
* [ImmyBot Script: Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92)
* [Automation: Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
* [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)
* [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/repair-offline-ninjaone-agents-via-immybot.ps1)

## Output

- Activity Details: one line for each offline machine with its result and the ImmyBot computer ID, then a summary with the number of machines for each result. Client IDs, client secrets, the tenant and every GUID are replaced with `[hidden]` in error messages.
- Custom Fields: [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) on every offline Windows machine
- One ImmyBot script run on each machine with the result `Script started`

## Changelog

### 2026-12-21

- Initial version of the document
