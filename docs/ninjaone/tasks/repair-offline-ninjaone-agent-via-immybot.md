---
id: 'b3dbb76b-b7e5-4e72-88e3-8d7388153e08'
slug: /b3dbb76b-b7e5-4e72-88e3-8d7388153e08
title: 'Repair Offline NinjaOne Agents via ImmyBot'
title_meta: 'Repair Offline NinjaOne Agents via ImmyBot'
keywords: ['ninjaone', 'ninja-agent', 'immybot', 'offline', 'repair', 'scheduled-task', 'schedule']
description: 'Runs the Repair Offline NinjaOne Agents via ImmyBot automation once a day on one primary machine.'
tags: ['recovery', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

This scheduled task runs [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) once a day on **one** primary machine, such as an always-on server. Each run finds the Windows machines that are offline in NinjaOne but online in ImmyBot, starts the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script on each one to repair or reinstall the NinjaOne agent, and saves the result of each machine in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e).

The automation works through the NinjaOne and ImmyBot APIs, so one run on one machine covers every client. Nothing changes on the primary machine itself.

:::note

- **Target one machine only.** Each run already covers every offline machine. More targets would start the ImmyBot script more than once on the same machines.
- **Set Immy Script ID.** Set the **Immy Script ID** parameter of the automation to the ID that your ImmyBot instance gave the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script. The default, `947`, works only when the script has that ID. Leave **Immy Script Parameter Name** at `Installer` unless the script takes the installer in another parameter.
- **Fill the installers first.** The [Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208) task fills [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) for every location. Run [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) once by hand before this task first runs, or every machine gets the result `No installer`.
- **The primary machine must be online.** If it's offline when the task is due, that run doesn't happen. The next run covers the machines that are offline then.
- **Allow enough time.** Each ImmyBot request is spaced 0.55 seconds apart, so a long list of offline machines takes several minutes. Set the timeout of the automation to match.

:::

## Dependencies

- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [ImmyBot Script: Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92)
- [Task: Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208)
- [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
- [Custom Field: cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f)
- [Custom Field: cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Details

| Name       | Description | Allow Groups | Repeats | Recur every | Start At | Ends | Targets | Automations |
| ---------- | ----------- | ------------ | ------- | ----------- | -------- | ---- | ------- | ----------- |
| Repair Offline NinjaOne Agents via ImmyBot | Executes `Repair Offline NinjaOne Agents via ImmyBot` once a day on one primary machine. | `Yes` | `Daily` | `1 day(s)` | `12/22/2026 10:00 AM` | `Never` | One always-on Windows device, such as a server (the primary machine) | `Repair Offline NinjaOne Agents via ImmyBot` |

### Automation Parameters

| Automation | Run As | Immy Script ID | Immy Script Parameter Name |
| ---------- | ------ | -------------- | -------------------------- |
| Repair Offline NinjaOne Agents via ImmyBot | `System` | `947` | `Installer` |

## Task Creation

[Task Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/tasks/repair-ninja-agent.toml)

## Changelog

### 2026-12-21

- Initial version of the document
