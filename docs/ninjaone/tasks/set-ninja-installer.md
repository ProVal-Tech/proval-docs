---
id: 'ff131748-ab58-4843-ada5-dfb0b5b6f208'
slug: /ff131748-ab58-4843-ada5-dfb0b5b6f208
title: 'Set Ninja Installer'
title_meta: 'Set Ninja Installer'
keywords: ['ninjaone', 'ninja-agent', 'installer', 'msi', 'location', 'scheduled-task', 'schedule']
description: 'Runs the Set NinjaOne Installer automation once a week on one primary machine.'
tags: ['installation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

This scheduled task runs [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) once a week on **one** primary machine, such as an always-on server. Each run creates the NinjaOne agent installer (Windows MSI) of every location through the NinjaOne API and saves its URL in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6). [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) reads that field to reinstall the agent on offline machines, so a location added in NinjaOne gets its installer within a week.

The automation works through the NinjaOne API, so one run on one machine covers every organization and location. Nothing changes on the primary machine itself.

:::note

- **Target one machine only.** Each run already covers every location.
- **Run it once by hand after setup.** The first scheduled run is on Monday, so run [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) once by hand before [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) first runs.
- **Every value is replaced.** Each run creates a new installer for every location and replaces the value in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6), including a path entered by hand.
- **The primary machine must be online.** If it's offline when the task is due, that run doesn't happen, and the locations keep the installers of the previous run.

:::

## Dependencies

- [Automation: Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
- [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Details

| Name       | Description | Allow Groups | Repeats | Recur every | Start At | Ends | Targets | Automations |
| ---------- | ----------- | ------------ | ------- | ----------- | -------- | ---- | ------- | ----------- |
| Set Ninja Installer | Executes `Set NinjaOne Installer` once a week on one primary machine. | `Yes` | `Weekly` (Monday) | `1 week(s)` | `12/28/2026 09:00 AM` | `Never` | One always-on Windows device, such as a server (the primary machine) | `Set NinjaOne Installer` (Run As `System`, no parameters) |

## Task Creation

[Task Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/tasks/set-ninja-installer.toml)

## Changelog

### 2026-12-21

- Initial version of the document
