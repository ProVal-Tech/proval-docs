---
id: 'b810e730-fa76-4648-a8ac-e101d1d340de'
slug: /b810e730-fa76-4648-a8ac-e101d1d340de
title: 'ProVal Production - Install Datto RMM Agent [Windows, Mac]'
title_meta: 'ProVal Production - Install Datto RMM Agent [Windows, Mac]'
keywords: ['datto-rmm', 'datto', 'agent', 'internal-monitor', 'deployment', 'installation', 'macos', 'windows', 'edf']
description: 'This internal monitor detects online Windows and macOS computers where Datto RMM agent deployment is turned on for the client and the agent is not installed, and runs the Install Datto RMM Agent [Windows, Mac] script on them.'
tags: ['datto', 'deployment', 'installation', 'macos', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Summary

This internal monitor detects Windows and macOS computers that should have the Datto RMM agent but don't. It runs the [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) script on them through its alert template. The monitor runs every hour.

A computer is detected when all of these are true:

- It contacted Automate in the last 15 minutes.
- Neither the location-level nor the computer-level `Exclude - Install Datto RMM Agent` EDF is checked.
- A valid platform is set in the client-level `Datto RMM - Platform` EDF or as its Additional Field Default.
- A valid Site ID is set in the location-level `Datto RMM - Site ID` EDF, or, when that is empty, in the client-level one.
- Deployment is turned on for its operating system, and the agent is missing from the software inventory:

  | Operating system | Client-level EDF | Agent not installed when |
  | ---------------- | ---------------- | ------------------------ |
  | Windows workstation | `Datto RMM Agent - Deploy Windows` is `Workstations and Servers` or `Workstations Only` | No software named `Datto RMM` and no `CagService` service |
  | Windows server | `Datto RMM Agent - Deploy Windows` is `Workstations and Servers` or `Servers Only` | No software named `Datto RMM` and no `CagService` service |
  | macOS | `Datto RMM Agent - Deploy Mac` is checked | No software named `AEM Agent` |

- The script has not run on it in the last 23 hours.

The last condition limits retries. A computer the script has just run on leaves the monitor. If the installation failed, the computer is detected again about a day later and the script runs again, so a failed installation is retried once a day instead of every hour.

Computers with a missing or invalid platform or Site ID are not detected. Use the [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) dataview to review the results of the script.

## Dependencies

- [Script: Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16)
- [Dataview: Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145)
- [Solution: Deploy Datto RMM Agent (ConnectWise Automate)](/docs/fdfd5b69-12ca-4cdf-ae68-f423257bbcc4)

## Target

Global

## Alert Template

`△ Custom - Execute Script - Install Datto RMM Agent`

The alert template runs the script without user parameters. Set the platform, the Site IDs, and the deployment EDFs before turning on the monitor. See [Implementation](/docs/fdfd5b69-12ca-4cdf-ae68-f423257bbcc4#implementation) in the solution.

## Ticketing

None. The alert template only runs the script. The result of each run is recorded in the computer-level `Datto RMM Agent - Install Status` EDF.

## Changelog

### 2026-12-03

- Initial version of the document