---
id: 'f220b4c0-75f4-478d-860f-3e41a91ab6f0'
slug: /f220b4c0-75f4-478d-860f-3e41a91ab6f0
title: 'Banyan App Deployment [SonicWall Cloud Secure Edge]'
title_meta: 'Banyan App Deployment [SonicWall Cloud Secure Edge]'
keywords: ['banyan', 'banyan-app', 'sonicwall-cse', 'install-banyan-app', 'banyan-app-deployment', 'sonicwall-cloud-security-edge-app']
description: 'Solution to detect endpoints missing SonicWall Cloud Secure Edge and install it automatically.'
tags: ['application', 'installation', 'vpn']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Purpose

Provide an automated solution to detect endpoints without **SonicWall Cloud Secure Edge** and deploy the client automatically across Windows, macOS, and Linux devices using CWA scripts, an internal monitor, and an alert template.

## Associated Content

| Content                                             | Type           | Function |
|-----------------------------------------------------|---------------|-------------|
| [Install Banyan App [SonicWall Cloud Secure Edge]](/docs/3a7001bb-a38b-11f0-9766-92000234cfc2)   | Script | Downloads and installs the SonicWall Cloud Secure Edge. |
| [Install Banyan App [SonicWall Cloud Secure Edge]](/docs/5d2830db-272e-4f60-8b18-54bf53a7dbed)   | Internal Monitor | Detects endpoints missing SonicWall Cloud Secure Edge. |
| △ Custom - Execute Script - Install Banyan App | Alert Template | Executes the script on machines flagged by the monitor. |
| [sonicwall-cse-windows.ps1](https://github.com/ProVal-Tech/sonicwall-cse-app-installer/blob/main/sonicwall-cse-windows.ps1) | Agnostic Script | ProVal's code-signed PowerShell that installs and stages SonicWall Cloud Secure Edge on Windows. The script runs it for Windows deployments. |

## PowerShell Script

On Windows, the [Install Banyan App [SonicWall Cloud Secure Edge]](/docs/3a7001bb-a38b-11f0-9766-92000234cfc2) script runs `sonicwall-cse-windows.ps1`. This is ProVal's code-signed copy of SonicWall's zero-touch installer script. It does the following:

1. Writes `C:\ProgramData\sonicwallcse\mdm-config.json`.
2. Downloads the latest installer, or the version given in `-AppVersion`.
3. Checks that the installer is signed by SonicWall.
4. Installs the app silently.
5. Runs the staged deployment with the Deployment Key.
6. Starts the app for the signed-in user.

With `-Upgrade`, it only replaces the installed app with the latest or requested version and does not re-stage it. It must run as administrator. Running as SYSTEM from the agent is supported.

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `InviteCode` | For a new install | — | Invite Code from the SonicWall Cloud Secure Edge Command Center (Settings > App Deployment). |
| `DeploymentKey` | For a new install | — | Deployment Key from the same page. |
| `AppVersion` | No | Latest | Installs this version (for example, `4.9.0`) instead of the latest. |
| `Upgrade` | No | — | Switch. Upgrades the installed app without re-staging. `InviteCode` and `DeploymentKey` are not needed. |
| `DeviceOwnership` | No | `S` | `C` (Corporate), `S` (Shared) or `E` (Employee). |
| `AllowApp` | No | — | Switch. Creates the outbound Windows Firewall rule `SonicWall-CSE-App` for the app. |

The old positional form `sonicwall-cse-windows.ps1 <InviteCode> <DeploymentKey> [AppVersion]` and the old upgrade form `sonicwall-cse-windows.ps1 upgrade upgrade` still work.

### Sample usage

- New install of the latest version: `.\sonicwall-cse-windows.ps1 -InviteCode 'myorg' -DeploymentKey 'xxxxxxxx'`
- New install of a pinned version with the firewall rule: `.\sonicwall-cse-windows.ps1 -InviteCode 'myorg' -DeploymentKey 'xxxxxxxx' -AppVersion '4.9.0' -AllowApp`
- Upgrade an installed app to the latest version: `.\sonicwall-cse-windows.ps1 -Upgrade`

### Output

- The last line is `SUCCESS: ...` and the exit code is `0` when the install or upgrade completes.
- The script writes one `ERROR: ...` line and exits with code `1` if the version lookup, download, installer signature check, installation or staging fails.

**Note:** SonicWall is retiring this EXE-based install. From February 2027, new Windows releases will be published as MSI only, and this script cannot install those releases or upgrade to them.

## Implementation

### Step 1

Import the following content from the `ProSync` plugin:

- [Script - Install Banyan App [SonicWall Cloud Secure Edge]](/docs/3a7001bb-a38b-11f0-9766-92000234cfc2)
- [Internal Monitor - Install Banyan App [SonicWall Cloud Secure Edge]](/docs/5d2830db-272e-4f60-8b18-54bf53a7dbed)
- `Alert Template - △ Custom - Execute Script - Install Banyan App`

### Step 2

Reload System Cache (Ctrl + R)

### Step 3

Execute the [script](/docs/3a7001bb-a38b-11f0-9766-92000234cfc2) with `Set_Environment=1` to create the EDFs required by the solution.

![First run](../../static/img/docs/3a7001bb-a38b-11f0-9766-92000234cfc2/image1.webp)

### Step 4

Configure the solution as outlined below:

- Navigate to Automation → Monitors within the CWA Control Center and set up the following:
  - [Internal Monitor - Install Banyan App [SonicWall Cloud Secure Edge]](/docs/5d2830db-272e-4f60-8b18-54bf53a7dbed)
    - Set up with the alert template `△ Custom - Execute Script - Install Banyan App`.
    - Right-click and select `Run Now` to start the monitor.

## FAQ

**Q:** Where do I get the Invite Code and Deployment Key?  
**A:** From the Banyan Command Center → Settings → App Deployment.

**Q:** What if Invite Code or Deployment Key are not set in EDFs?  
**A:** Provide `INVITE_CODE` and `DEPLOYMENT_KEY` at runtime; runtime parameters override EDFs.

**Q:** How do I exclude a specific location or computer from deployment?  
**A:** Set the EDF "Exclude Banyan App Deployment" at the Location or Computer level to true.

**Q:** How can I verify the client installed successfully?  
**A:** Check the CWA job output, the endpoint's installed applications list, or look for the Banyan service/process on the target machine.

**Q:** Can this deploy to air-gapped devices?  
**A:** No — targets must be able to download the installer and reach Banyan endpoints. For air-gapped devices use an offline installer and a different deployment workflow.

**Q:** What OS versions are supported?  
**A:** The official Banyan install scripts support current Windows, macOS, and common Linux distributions. Confirm compatibility with Banyan documentation before mass deployment.

**Q:** How often should the monitor run?  
**A:** It covers 50 machines per hour.

**Q:** Will this update automatically migrate existing Banyan App installations to **SonicWall Cloud Secure Edge**?
**A:** Yes. The updated script is designed to recognize existing installations and transition them to the rebranded **SonicWall Cloud Secure Edge** application.

## References

- [https://github.com/banyansecurity/sonciwall-cse-app-installer/tree/main](https://github.com/banyansecurity/sonicwall-cse-app-installer/tree/main)
- [https://docs.banyansecurity.io/docs/manage-users-and-devices/device-managers/distribute-desktopapp/](https://docs.banyansecurity.io/docs/manage-users-and-devices/device-managers/distribute-desktopapp/)

## Changelog

### 2026-12-17

- **Bug Fix:** Fixed Windows deployments failing because the app version could not be found. Since v4.8.0, SonicWall's `latest` link points to an installer named `sonicwallcse-<version>-x64.exe` (currently `sonicwallcse-4.9.0-x64.exe`), and the version pattern in ProVal's copy of the vendor script did not allow for the `-x64` suffix. The [Install Banyan App [SonicWall Cloud Secure Edge]](/docs/3a7001bb-a38b-11f0-9766-92000234cfc2) script has been updated to handle the new installer name.
- **PowerShell Added:** Added the ProVal code-signed `sonicwall-cse-windows.ps1` to Associated Content. Windows deployments now run this signed script, which takes the Invite Code and Deployment Key as named parameters instead of `$args`.
- **Documentation:** Added the PowerShell Script section, which covers the script's parameters, sample usage, output, and SonicWall's planned move to MSI-only Windows releases.

### 2026-03-09

- **Rebranding Update:** Renamed the solution and all associated components (Script and Internal Monitor) to **"SonicWall Cloud Secure Edge"** to align with recent product rebranding.
- **Logic Enhancement:** Updated the underlying automation logic to detect and install the **SonicWall Cloud Security Edge App** while maintaining backward compatibility for existing **Banyan App** installations.
- **Source Migration:** Updated the deployment workflow to pull installers from the new GitHub repository: [sonicwall-cse-app-installer](https://github.com/ProVal-Tech/sonicwall-cse-app-installer).
- **FAQ Update:** Added clarification regarding the automatic migration and rebranding of existing Banyan App installations to SonicWall Cloud Secure Edge.

### 2025-10-15

- Updated document to include the forked repository source to resolve installation bugs present in the original Banyan official scripts.

### 2025-10-10

- Initial version of the document.