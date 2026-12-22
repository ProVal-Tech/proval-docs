---
id: '8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e'
slug: /8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e
title: 'cPVAL Ninja Agent Repair Started'
title_meta: 'cPVAL Ninja Agent Repair Started'
keywords: ['ninjaone', 'ninja-agent', 'immybot', 'offline', 'repair', 'timestamp']
description: 'Stores the date and time Repair Offline NinjaOne Agents via ImmyBot last checked the machine, written through the NinjaOne API while the machine is offline.'
tags: ['custom-fields', 'recovery']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Stores the date and time that [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) last checked the machine, in UTC, in the form `yyyy-MM-dd HH:mm:ss UTC`. The machine is offline in NinjaOne at that time, so the automation writes the field through the NinjaOne API.

The field is written for every result, not only when the ImmyBot script was started, so read it together with [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f): the status says what happened, and this field says when.

:::note  

- Each run rewrites the field on every offline Windows machine. It is not cleared when the machine comes back online.
- The field must apply to the offline Windows machines and its **API** permission must be **Read/Write**. Technicians can only read it.
- The automation also works with a **Date** or **Date and Time** field of the same name: at the start of each run it tests which form the field takes, and writes the time as a date when the field is a date field.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Ninja Agent Repair Started` | `cpvalNinjaAgentRepairStarted` | `2026-12-22 10:00:05 UTC` | `Device` | `Text` | `No` | | | `No` | `Repair Ninja Agent` (Windows Systems role) |

## Dependencies

- [Custom Field: cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ninja-agent-repair-started.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e/image1.webp)

## Changelog

### 2026-12-21

- Initial version of the document
