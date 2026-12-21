---
id: 'b7b6c2a7-06c5-499a-8d8e-19efb62c494f'
slug: /b7b6c2a7-06c5-499a-8d8e-19efb62c494f
title: 'cPVAL Ninja Agent Repair Status'
title_meta: 'cPVAL Ninja Agent Repair Status'
keywords: ['ninjaone', 'ninja-agent', 'immybot', 'offline', 'repair', 'status']
description: 'Stores the result of the last Repair Offline NinjaOne Agents via ImmyBot run for the machine, written through the NinjaOne API while the machine is offline.'
tags: ['custom-fields', 'recovery']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Stores the result of the last [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) run for the machine. The machine is offline in NinjaOne at that time, so the automation writes the field through the NinjaOne API. Each run rewrites it on every offline Windows machine, together with [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e), which holds when the machine was checked.

| Value | Meaning |
| ----- | ------- |
| `Script started` | The [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script was started on the machine. Check its output in ImmyBot to see whether the repair worked. |
| `Offline in ImmyBot` | ImmyBot reports every computer with the machine's name offline, so nothing was run. |
| `Not in ImmyBot` | No ImmyBot computer has the machine's name. |
| `Skipped` | More than one ImmyBot computer with the machine's name is online, or ImmyBot did not report whether one is online, so nothing was run. |
| `No installer` | [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) is empty for the machine's location, so nothing was run. |
| `Error` | An API call failed. The reason is in the activity output of the automation. |
| `Checking` | Written for a moment on the first offline machine, when the automation tests that it can save the results. The real result replaces it. If it stays, the test or the run failed: check the activity output of the automation. |

:::note  

- Only the result is saved here. The details, such as the ImmyBot computer ID or the reason for an error, are in the activity output of the automation.
- The field is not cleared when the machine comes back online. Read it together with the online status of the machine and [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e).
- The field must apply to the offline Windows machines and its **API** permission must be **Read/Write**. Technicians can only read it.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Ninja Agent Repair Status` | `cpvalNinjaAgentRepairStatus` | `Script started` | `Device` | `Multi-line` | `No` | | | `No` | `Repair Ninja Agent` (Windows Systems role) |

## Dependencies

- [Custom Field: cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ninja-agent-repair-status.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f/image1.webp)

## Changelog

### 2026-12-21

- Initial version of the document
