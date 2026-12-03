---
id: 'fdfd5b69-12ca-4cdf-ae68-f423257bbcc4'
slug: /fdfd5b69-12ca-4cdf-ae68-f423257bbcc4
title: 'Deploy Datto RMM Agent (ConnectWise Automate)'
title_meta: 'Deploy Datto RMM Agent (ConnectWise Automate)'
keywords: ['datto-rmm', 'datto', 'centrastage', 'aem-agent', 'agent', 'deployment', 'installation', 'migration', 'macos', 'windows', 'edf']
description: 'Installs the Datto RMM agent on Windows and macOS computers from ConnectWise Automate. Client-level EDFs turn deployment on per client and operating system, location-level and computer-level EDFs exclude computers, and a dataview shows the result of every installation.'
tags: ['datto', 'deployment', 'installation', 'macos', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Purpose

This solution installs the Datto RMM agent on Windows and macOS computers managed by ConnectWise Automate, for example when a client moves to Datto RMM or uses both platforms. Each Automate client is linked to its Datto RMM site, and deployment is turned on per client and per operating system.

The [Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de) internal monitor finds online computers that should have the agent but don't. Its alert template runs the [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) script on them, which downloads the installer for the client's Datto RMM site and installs it silently. The [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) dataview shows the result for every computer.

**Platform:** `ConnectWise Automate`

### Key Capabilities

- **Windows and macOS** – One script installs the agent on Windows workstations, Windows servers, and Macs.
- **Deployment per client and operating system** – Turn deployment on for Windows workstations, Windows servers, Macs, or any combination, client by client.
- **Several Datto RMM sites per client** – A location can use its own Datto RMM site instead of the client's.
- **Exclusions** – Exclude a whole location or a single computer.
- **Limited retries** – A computer where the installation failed is tried again once a day, not every hour.
- **Status report** – The dataview lists every computer the script has run on, with the status and the date, and every computer that already had the agent before deployment started.

### Important Caveats & Behavior

- **Installation only** – The solution does not upgrade the agent. A computer that already has the agent, in any version, is left unchanged. The Datto RMM agent updates itself from the Datto RMM platform.
- **macOS privacy permissions** – On macOS, the agent needs the Accessibility, Full Disk Access, Screen & System Audio Recording, Automation (System Events), and Local Network permissions. Automate cannot grant them. Deploy a privacy (PPPC) profile for `AEM Agent` from the client's MDM, or approve the permissions on each Mac. Without them the agent installs, but some Datto RMM features don't work.
- **Security software** – Antivirus or EDR software can block or remove the agent. Add the Datto RMM agent to the allow list before deploying at scale.
- **Detection relies on the software inventory** – The monitor decides whether the agent is installed from Automate's software and service inventory. A computer where the agent was just installed stays in the monitor until its next inventory. The script detects the agent and changes nothing when it runs again.
- **Online computers only** – Computers are detected only while they are in contact with Automate.
- **Not the Datto backup agent** – This solution installs the Datto RMM agent. The Datto Windows Agent for SIRIS and ALTO backups is a different product. See [Uninstall Datto Backup Tool](/docs/cd3e8104-0edb-4bcf-933c-eb8d6e3b5022).

## How It Works

1. The [Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de) internal monitor runs every hour. It detects online computers where deployment is turned on for the client and operating system, the client has a valid platform and Site ID, the computer is not excluded, and the agent is not installed.
2. The alert template `△ Custom - Execute Script - Install Datto RMM Agent` runs the [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) script on each detected computer.
3. The script downloads the installer for the computer's Datto RMM site, installs it silently, and checks that the agent is present.
4. The script writes the result to the computer-level `Datto RMM Agent - Install Status` EDF, and the [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) dataview displays it.
5. Once the inventory shows the agent, the computer leaves the monitor. A computer where the installation failed is detected again after 23 hours.

## Prerequisites

- A Datto RMM account, and a site in Datto RMM for each client (or location) that receives the agent.
- The Datto RMM platform name: the first part of the Datto RMM web address, such as `concord` in `concord.rmm.datto.com`.
- Computers that can reach the Datto RMM platform. Check Datto's allow list for the platform.
- For macOS: an MDM that can deploy a privacy (PPPC) profile, or access to approve the permissions on each Mac.

## Associated Content

### Script

| Name | Purpose |
|---|---|
| [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) | Installs the Datto RMM agent on the computers the monitor detects and records the result. Run by the alert template, or manually. Creates the EDFs when run with `Set_Environment` set to `1`. |

### Extra Data Fields (EDFs)

| Name | Level | Section | Type | Purpose |
|---|---|---|---|---|
| `Datto RMM Agent - Deploy Windows` | Client | Datto RMM | Dropdown | Turns on deployment for the client's Windows computers: `Workstations and Servers`, `Workstations Only`, `Servers Only`, or `Disabled`. |
| `Datto RMM Agent - Deploy Mac` | Client | Datto RMM | Checkbox | Turns on deployment for the client's Macs. |
| `Datto RMM - Platform` | Client | Datto RMM | Dropdown | The Datto RMM platform: `Pinotage`, `Merlot`, `Concord`, `Vidal`, `Zinfandel`, or `Syrah`. Set it once as the Additional Field Default; a value on a client overrides it. |
| `Datto RMM - Site ID` | Client |  Datto RMM |Text | The Site ID of the client's Datto RMM site. |
| `Datto RMM - Site ID` | Location | Datto RMM | Text | The Site ID for a location that is a separate Datto RMM site. Overrides the client-level Site ID. |
| `Exclude - Install Datto RMM Agent` | Location | Exclusions | Checkbox | Excludes every computer at the location. |
| `Exclude - Install Datto RMM Agent` | Computer | Exclusions | Checkbox | Excludes the computer. |
| `Datto RMM Agent - Install Status` | Computer | Datto RMM |Text | The result of the last script run, written by the script. |

### Monitor

| Name | Type | Purpose |
|---|---|---|
| [Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de) | Internal Monitor | Detects online Windows and macOS computers where deployment is turned on and the agent is not installed, every hour, and runs the script through its alert template at most once a day per computer. |

### Alert Template

| Name | Purpose |
|---|---|
| `△ Custom - Execute Script - Install Datto RMM Agent` | Runs the [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) script on the computers the monitor detects. |

### Dataview

| Name | Purpose |
|---|---|
| [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) | Shows the result and date of the last script run on each computer, and the computers that already had the agent (`Already Present - Script Not Ran`). |

## Implementation

### Step 1: Import the content

Import the script, the internal monitor, the alert template, and the dataview from the ProSync plugin.

- [Script: Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16)
- [Internal Monitor: Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de)
- Alert Template: `△ Custom - Execute Script - Install Datto RMM Agent`
- [Dataview: Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145)

### Step 2: Create the EDFs

Run the script once on any online Windows computer with the `Set_Environment` parameter set to `1`. Then reload the system cache.

- [Script: Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16)

### Step 3: Set the platform and Site IDs

1. Set `Datto RMM - Platform` as the Additional Field Default under `System` > `Configuration` > `Dashboard` > `Config` > `Additional Field Defaults`, so every client uses it. Set it on a client only if that client uses a different platform.
2. In Datto RMM, open each site's settings and copy its Site ID. Paste it into the client-level `Datto RMM - Site ID` EDF of the matching Automate client.
3. If a location is a separate Datto RMM site, paste that site's Site ID into the location-level `Datto RMM - Site ID` EDF.

### Step 4: Prepare the computers

1. Add the Datto RMM agent to the allow list of the client's antivirus or EDR software.
2. For Macs, deploy a privacy (PPPC) profile for `AEM Agent` from the client's MDM.

### Step 5: Test on one Windows computer and one Mac

Run the script manually on one Windows computer and one Mac without the agent. Check that each appears in Datto RMM under the right site, and that the dataview shows `Installed`.

- [Script: Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16)
- [Dataview: Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145)

### Step 6: Turn on deployment

Set `Datto RMM Agent - Deploy Windows` and check `Datto RMM Agent - Deploy Mac` on the clients that should receive the agent. Check the location-level or computer-level `Exclude - Install Datto RMM Agent` EDF for anything that should be left out.

### Step 7: Turn on the monitor

1. Go to `Automation` > `Monitors` > `Internal Monitors` in the Automate Control Center.
2. Open the internal monitor [Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de).
3. Set the alert template to `△ Custom - Execute Script - Install Datto RMM Agent`.
4. Right-click the monitor and select **Run Now**.

- [Internal Monitor: Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de)

### Step 8: Track the deployment

Open the [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) dataview and filter the `Datto RMM Install Status` column on `Failed` or `Not Configured`.

You'll know it worked when the computers appear in Datto RMM under the right sites, the dataview shows them as `Installed`, and they leave the monitor after their next inventory.

## FAQ

### Q: Does the solution upgrade the agent?

> No. The Datto RMM agent updates itself from the Datto RMM platform, so the solution only installs it. A computer that already has the agent, in any version, is left unchanged.

### Q: Which computers are detected?

> Online Windows and macOS computers where deployment is turned on for the client and operating system, the client has a valid platform and Site ID, the computer and its location are not excluded, the agent is not in the software inventory, and the script has not run on the computer in the last 23 hours.

### Q: Can I install the agent on a computer whose client has deployment turned off?

> Yes. Run the script manually on the computer. It needs only the platform and the Site ID. The exclusion EDFs still apply.

### Q: A client has several Datto RMM sites. How do I map them?

> Put each site's Site ID in the location-level `Datto RMM - Site ID` EDF of the matching location. Locations without one use the client's Site ID.

### Q: Why doesn't a computer have the agent yet?

> Check these in order:
>
> 1. **The configuration is incomplete.** The dataview shows `Not Configured`, and the script log gives the reason: platform not set, Site ID not set, or Site ID invalid. A client without a valid platform or Site ID is not detected by the monitor at all.
> 2. **The installation failed.** The dataview shows `Failed`. The script log shows the reason, such as a download error or an installer that didn't finish.
> 3. **Security software removed the agent.** Check the antivirus or EDR console and allow the agent.
> 4. **The computer is waiting for its retry.** The monitor runs the script on a computer at most once in 23 hours. Run it manually once the cause is fixed.
> 5. **The computer is offline or excluded.** Only computers in contact with Automate are detected, and excluded computers are skipped.

### Q: The Mac agent is installed, but some features don't work in Datto RMM. Why?

> The macOS privacy permissions are not granted. Deploy a PPPC profile for `AEM Agent` from the MDM, or approve the permissions on the Mac.

### Q: What does Already Present - Script Not Ran mean in the dataview?

> The computer had the Datto RMM agent before deployment started, so the monitor never detected it and the script never ran on it. Its date is shown as `1900-01-01 00:00`. Nothing needs to be done.

### Q: Why does a computer show the agent in Datto RMM but stay in the monitor?

> The monitor uses Automate's software inventory. The computer leaves the monitor after its next inventory. If the script runs on it in the meantime, it finds the agent and changes nothing.

## Changelog

### 2026-12-03

- Initial version of the document