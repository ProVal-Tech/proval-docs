---
id: 'c232c944-a67e-487e-8fc4-d988650e531e'
slug: /c232c944-a67e-487e-8fc4-d988650e531e
title: 'Set NinjaOne Installer'
title_meta: 'Set NinjaOne Installer'
keywords: ['ninjaone', 'ninja-agent', 'installer', 'msi', 'location', 'ninja-api', 'repair']
description: 'Creates the NinjaOne agent Windows MSI installer of every location through the NinjaOne API and saves its URL in the location custom field cPVAL Ninja Installer.'
tags: ['api', 'custom-fields', 'installation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Overview

This automation creates the NinjaOne agent installer (Windows MSI) of every location in NinjaOne and saves its URL in the location custom field [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6). [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) reads that field to reinstall the agent on the offline machines of each location.

The automation signs in to NinjaOne, lists every organization the API client can see, and for each location of each organization:

1. Creates the Windows MSI installer of the location.
2. Saves the installer URL in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6), replacing any value already in the field.

When one location fails, the others are still updated, and the failed location keeps the value it had.

:::note  
Run it on **one** online Windows device, such as a utility server. That device only hosts the run, and one run covers every organization and location the API client can see. The [Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208) task runs it once a week. Run it once by hand after setup, so every location has an installer before [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) runs for the first time.  
:::

## Requirements

- One always-on Windows device, such as a server
- Run As: `System`
- PowerShell 5.1
- HTTPS access from the device to the NinjaOne instance
- A NinjaOne API client app for **API Services (machine-to-machine)**, created under **Administration > Apps > API > Client App IDs**, with the **Client Credentials** grant type and the **Monitoring** and **Management** scopes. Management is needed to create the installers and write the location field. The app used by [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) can be used here too.
- The app's credentials in [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) and [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e), and the instance in [cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7)

## Sample Run

![Image1](../../../static/img/docs/c232c944-a67e-487e-8fc4-d988650e531e/image1.webp)

## Scenarios

- **Installer saved:** the installer of the location was created and saved. The line for the location is tagged `[PASS]`.
- **Location failed:** the installer could not be created or saved. The line is tagged `[FAIL]` with the reason, and the location keeps its previous value. The other locations are still updated, and the run is then reported as failed.
- **Organization failed:** the locations of the organization could not be listed. The line is tagged `[FAIL]`, the other organizations are still updated, and the run is then reported as failed.
- **Setup problem:** an API settings field is empty or not valid, the NinjaOne sign-in failed, or the organizations could not be listed. The run stops before anything is changed. When the sign-in error is about the scope, the output also says that the API client app needs the Monitoring and Management scopes.
- **No locations:** the API client sees no location. The run succeeds and nothing is changed.

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | System | Secure | Read at runtime: client ID of the NinjaOne API client app. |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | System | Secure | Read at runtime: client secret of the NinjaOne API client app. |
| [cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7) | System | Text | Read at runtime: the NinjaOne instance the API requests go to. |
| [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) | Location | Text | Updated through the API with the Windows MSI installer URL of each location. |

:::note  

- The three API settings fields are read on the device that runs the automation, so their **Automation** permission must be **Read Only** or **Read/Write**. All three need a value, or nothing is changed.
- [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) is written through the API, so its **API** permission must be **Read/Write**.

:::

## Dependencies

* [Custom Field: cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88)
* [Custom Field: cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e)
* [Custom Field: cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7)
* [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
* [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
* [Task: Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208)
* [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/set-ninjaone-installer.ps1)

## Output

- Activity Details: one line for each location, tagged `[PASS]` or `[FAIL]`, then a summary with the number of organizations, locations, installers saved and failures
- Custom Field: [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) on every location


## Changelog

### 2026-12-21

- Initial version of the document
