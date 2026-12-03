---
id: 'a0b92c01-176c-462b-95ac-0b4200cc1a16'
slug: /a0b92c01-176c-462b-95ac-0b4200cc1a16
title: 'Install Datto RMM Agent [Windows, Mac]'
title_meta: 'Install Datto RMM Agent [Windows, Mac]'
keywords: ['datto-rmm', 'datto', 'centrastage', 'aem-agent', 'agent', 'installation', 'deployment', 'macos', 'windows', 'edf']
description: 'Installs the Datto RMM agent on Windows and macOS computers into the Datto RMM site set in the client-level or location-level EDFs, and records the result in the computer-level Datto RMM Agent - Install Status EDF.'
tags: ['datto', 'deployment', 'installation', 'macos', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Summary

This script installs the Datto RMM agent on Windows and macOS computers. It downloads the installer for the computer's Datto RMM site from the Datto RMM platform, installs it silently, and confirms that the agent is present afterwards. The platform comes from the client-level `Datto RMM - Platform` EDF, and the site from the `Datto RMM - Site ID` EDF of the computer's location or, when that is empty, its client.

The result of every run is written to the script log and to the computer-level `Datto RMM Agent - Install Status` EDF, which the [Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145) dataview displays. The [ProVal Production - Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de) internal monitor runs the script automatically on the computers of clients where deployment is turned on.

The script does not check the client-level deployment EDFs, so a technician can run it manually on any computer whose client or location has a Site ID. The location-level and computer-level exclusion EDFs still apply.

**Supported OS:** Windows 10, Windows 11, Windows Server 2012 R2 and later; macOS

**File Path:**

- Windows: `C:/ProgramData/_Automation/Script/Install-DattoRMMAgent/Install-DattoRMMAgent.ps1`
- macOS: `/tmp/Install-DattoRMMAgent.sh` (deleted after the run)

:::note

- The script only installs the agent. A computer that already has the agent, in any version, is left unchanged. The Datto RMM agent updates itself from the Datto RMM platform.
- On macOS, the agent needs the Accessibility, Full Disk Access, Screen & System Audio Recording, Automation (System Events), and Local Network privacy permissions. Automate cannot grant them. Deploy a privacy (PPPC) profile for `AEM Agent` from the client's MDM, or approve the permissions on each Mac.
- Antivirus or EDR software can block or remove the agent. Add the Datto RMM agent to the allow list before deploying at scale.

:::

## How It Works

1. **Reads the settings.** Gets the platform, the Site ID, and the exclusion EDFs for the computer from the Automate database. The platform must be one of `Pinotage`, `Merlot`, `Concord`, `Vidal`, `Zinfandel`, or `Syrah`, and the Site ID must be a GUID. A missing or invalid value stops the script before anything runs on the computer.
2. **Checks the operating system.** Windows and macOS computers are supported. Other operating systems are logged and skipped.
3. **Writes and runs the installer script.**
    - **Windows:** writes `Install-DattoRMMAgent.ps1` and runs it in PowerShell. It downloads `https://<platform>.rmm.datto.com/download-agent/windows/<Site ID>` with up to three attempts, confirms the file is a Windows executable, runs it silently, and waits up to 180 seconds for the `CagService` service. The installer is deleted afterwards.
    - **macOS:** writes `Install-DattoRMMAgent.sh` and runs it in Bash as root. It downloads `https://<platform>.rmm.datto.com/download-agent/mac/<Site ID>`, extracts `AgentSetup/CAG.pkg`, installs it with `installer -pkg`, and waits up to 120 seconds for `/Applications/AEM Agent.app`. The download is removed afterwards.
4. **Records the result.** Both scripts end their output with `Status: Success`, `Status: Already Installed`, or `Status: Failed`. The script logs the output and writes the result to the `Datto RMM Agent - Install Status` EDF.

## Dependencies

- [Internal Monitor - ProVal Production - Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de)
- [Dataview: Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145)
- [Solution: Deploy Datto RMM Agent (ConnectWise Automate)](/docs/fdfd5b69-12ca-4cdf-ae68-f423257bbcc4)

## Sample Run

### First Run

Run the script once on any online Windows computer with the `Set_Environment` parameter set to `1` to create the EDFs used by the solution. Reload the system cache afterwards.

![Sample Run](../../../static/img/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16/image.webp)

### Regular Execution

Run the script without parameters. The platform and Site ID are taken from the EDFs.

![Sample run](../../../static/img/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16/image-1.webp)

## User Parameters

| Name | Example | Required | Description |
| ---- | ------- | -------- | ----------- |
| `Set_Environment` | `1` | `First Run Only` | Set to `1` to create the EDFs used by the solution. Nothing is installed in that run. |

## Variables

| Name | Description |
| ---- | ----------- |
| RunDate | The date and time of the run, written to the `Datto RMM Agent - Install Status` EDF. |
| OSType | `Windows`, `Mac`, or `Unsupported`, from the computer's operating system. |
| Excluded | `1` when the location-level or computer-level `Exclude - Install Datto RMM Agent` EDF is checked. |
| Platform | The client-level `Datto RMM - Platform` EDF, or its Additional Field Default. `NotSet` when neither holds a valid platform. |
| SiteId | The location-level `Datto RMM - Site ID` EDF when it is filled in, otherwise the client-level one. `NotSet` when both are empty, `Invalid` when the value used is not a GUID. |
| ScriptOutput | The output of the PowerShell or Bash script. The last line is `Status: Success`, `Status: Already Installed`, or `Status: Failed`. |

## Client-Level EDFs

| Name | Example | Type | Section | Dropdown Options | Description |
| ---- | ------- | ---- | ------- | ---------------- | ----------- |
| Datto RMM Agent - Deploy Windows | `Workstations and Servers` | Dropdown | Datto RMM | `Disabled`, `Workstations and Servers`, `Workstations Only`, `Servers Only` | Turns on automatic installation by the monitor for the client's Windows computers. Not used by the script itself. |
| Datto RMM Agent - Deploy Mac | `1` | Checkbox | Datto RMM | | Turns on automatic installation by the monitor for the client's Macs. Not used by the script itself. |
| Datto RMM - Platform | `Concord` | Dropdown | Datto RMM | `Pinotage`, `Merlot`, `Concord`, `Vidal`, `Zinfandel`, `Syrah` | The Datto RMM platform, the first part of the Datto RMM web address. Set it once as the Additional Field Default so every client uses it; a value set on a client overrides the default. |
| Datto RMM - Site ID | `6ef3f5aa-81b7-400c-a667-02075f98ba15` | Text | Datto RMM | | The Site ID of the client's Datto RMM site, from the site's settings in Datto RMM. |

## Location-Level EDFs

| Name | Type | Section | Description |
| ---- | ---- | ------- | ----------- |
| Datto RMM - Site ID | Text | Datto RMM | The Site ID for this location when it is a separate Datto RMM site. Overrides the client-level Site ID. |
| Exclude - Install Datto RMM Agent | Checkbox | Exclusions | Check this EDF to exclude every computer at the location. |

## Computer-Level EDFs

| Name | Type | Section | Description |
| ---- | ---- | ------- | ----------- |
| Exclude - Install Datto RMM Agent | Checkbox | Exclusions | Check this EDF to exclude the computer. |
| Datto RMM Agent - Install Status | Text | Datto RMM | Written by the script with the result of the last run. Do not edit. |

## Install Status Values

The script writes the result to the computer-level `Datto RMM Agent - Install Status` EDF as status, date, and details separated by ` -- `.

| Value | Meaning |
| ----- | ------- |
| `Installed -- 2026-12-03 05:49` | The agent was installed. |
| `Already Installed -- 2026-12-03 05:49` | The agent was already present. Nothing was changed. |
| `Installation Failed -- 2026-12-03 05:49` | The installation failed. The script log shows the reason. |
| `Failed due to blocking -- 2026-12-03 05:49` | The installation failed due to security application blocking the installer execution. |
| `Not Configured - Platform not set -- 2026-12-03 05:49` | No valid platform on the client or as the Additional Field Default. |
| `Not Configured - Site ID not set -- 2026-12-03 05:49` | No Site ID on the location or the client. |
| `Not Configured - Site ID invalid -- 2026-12-03 05:49` | The Site ID used is not a GUID. |

Excluded computers and unsupported operating systems are logged in the script log only.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Not Configured` in the status | The platform or the Site ID is missing or invalid. | Set the platform as the Additional Field Default or on the client, and copy the Site ID from the site's settings in Datto RMM. |
| 'The downloaded file is not a valid installer' or 'not a valid zip archive' | Datto RMM returned an error page instead of the installer, usually because of a wrong Site ID or platform. | Check that the Site ID belongs to a site on the selected platform. |
| 'Failed to download the installer' or 'Download failed' | The computer cannot reach the Datto RMM platform. | Check the firewall, proxy, and web filter against Datto's allow list for the platform. |
| 'TLS 1.2 is not available on this computer' | An older Windows version without TLS 1.2 support in .NET. | Install the .NET and Windows updates that add TLS 1.2. |
| 'The agent service CagService was not found after the install' | The installer did not finish the installation, often because security software blocked it. | Check the antivirus or EDR console, allow the agent, and run the script again. |
| 'The installer did not finish within 600 seconds' | The installer stopped responding. | Restart the computer and run the script again. |
| The Mac output shows `command not found` with `$'\r'` | The script file has Windows line endings and the step that removes them did not run. | Run the script again. If it repeats, check the Shell step that runs `tr -d` before Bash. |
| The Mac agent is installed but is missing data or remote control fails | The macOS privacy permissions are not granted. | Deploy a PPPC profile for `AEM Agent` from the MDM, or approve the permissions on the Mac. |

## Output

- Script Log
- Computer-level EDF: `Datto RMM Agent - Install Status`
- Windows: `C:\ProgramData\_Automation\Script\Install-DattoRMMAgent\Install-DattoRMMAgent-log.txt`
- [Dataview: Datto RMM Installation Audit [Script]](/docs/04e6acf1-f8fe-4103-befb-dc1a8ae36145)

## Changelog

### 2026-12-03

- Initial version of the document