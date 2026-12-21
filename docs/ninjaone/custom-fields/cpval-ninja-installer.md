---
id: 'a2b88e11-6dd9-4c3e-bb43-ab0262af56f6'
slug: /a2b88e11-6dd9-4c3e-bb43-ab0262af56f6
title: 'cPVAL Ninja Installer'
title_meta: 'cPVAL Ninja Installer'
keywords: ['ninjaone', 'ninja-agent', 'installer', 'msi', 'location', 'repair']
description: 'Location custom field that holds the NinjaOne agent Windows MSI installer of the location, used to reinstall the agent on offline Windows machines.'
tags: ['custom-fields', 'installation']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Holds the NinjaOne agent installer (Windows MSI) of the location. [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) creates the installer of every location through the NinjaOne API and saves its URL here. [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) reads it through the API for the location of each offline machine, and passes it to the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script, which reinstalls the agent from it when the agent service does not stay running.

The field can also hold a local or UNC path to the MSI that the ImmyBot script can reach on the machine. When the script runs as System, a UNC path must be readable by the computer account. A machine whose location has no installer gets the result `No installer` in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f).

:::warning  
Treat the value as sensitive: anyone with the installer URL can add a device to this location. The automations never write it to their activity output.  
:::

:::note  

- [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) creates a new installer and replaces the value for **every** location each time it runs, including a path entered by hand.
- Automations do not read the field directly, so its **Automation** permission is **None**. It is read and written through the API, so its **API** permission must be **Read/Write**.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Ninja Installer` | `cpvalNinjaInstaller` | `https://example.com/NinjaOneAgent-x86.msi` | `Location` | `Text` | `No` | | | `Yes` | `Repair Ninja Agent` |

## Dependencies

- [Automation: Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [ImmyBot Script: Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92)
- [Task: Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ninja-installer.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6/image1.webp)

## Changelog

### 2026-12-21

- Initial version of the document
