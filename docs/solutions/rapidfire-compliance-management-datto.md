---
id: 'faa1f6d9-246a-4da6-afe3-69f4535b6807'
slug: /faa1f6d9-246a-4da6-afe3-69f4535b6807
title: 'RapidFire Compliance Management'
title_meta: 'RapidFire Compliance Management'
keywords: ['rapidfire', 'compliance', 'discovery-agent', 'dotnet', 'datto-rmm']
description: 'Installs, registers, and monitors the RapidFire Compliance Management Discovery Agent with Datto RMM.'
tags: ['datto', 'installation', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Purpose

This solution deploys the RapidFire Compliance Management Discovery Agent to Windows devices managed with Datto RMM. It installs the agent, registers it with the installer key of the site, and raises an alert when that fails.

[Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) installs and registers the agent. [Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240) raises an alert when a deployment fails.

**Platform:** `Datto RMM`

### Key Capabilities

- **One key for each site** – The masked site variable `RapidFireSiteToken` holds the installer key, so nobody has to enter it for each job. The component variable `SiteToken` can replace it for a single run.
- **Settings for each site** – The site variables `RapidFireNETFrameworkInstall` and `RapidFireReboot` decide whether .NET Framework 4.8 can be installed and the device restarted. Nobody has to change the job.
- **.NET Framework 4.8** – The deployment component checks for this prerequisite, and can install it and restart the device when you allow that.
- **Failure alerts** – A failed deployment raises an alert that shows the reason. The alert can close by itself after a successful run.
- **Clear logs** – The log shows each step and the values that were used. The installer key is masked.

### Important Caveats & Behavior

- **`SiteToken` applies to the whole job** – A key in the component variable `SiteToken` is used for every device in the job. Leave it blank when a job covers more than one site.
- **Test before the rollout** – Deploy the agent to one test device first, and confirm that the device appears in the RapidFire portal.
- **A second run can be needed** – When .NET Framework 4.8 needs a restart, the agent is not installed in that run. Run the component again after the restart.
- **The restart is forced** – When `RapidFireReboot` is `true` or `Reboot` is ticked, the device restarts 60 seconds after .NET Framework 4.8 is installed. Use a maintenance window.
- **The agent may not appear in Programs and Features** – The agent can be hidden there although it is installed. Check the log of the component or the RapidFire portal instead.
- **Installer key** – The key is masked in the job output and in the script logs. A key that is entered in the component variable `SiteToken` can be visible to people who can view the job.
- **What the alert covers** – The monitor reports failed deployments only. It does not report an agent that is missing because the deployment never ran or because the agent was removed later.

## How It Works

1. The deployment component checks whether `Discovery Agent` is already installed. If it is installed and registered, the component stops.
2. The component reads the installer key from `SiteToken`. If that is blank, it uses `RapidFireSiteToken`. If both are blank, the component stops and reports a failure.
3. The component checks for .NET Framework 4.8. If it is missing, the component installs it only when `RapidFireNETFrameworkInstall` is `true` or `NETFrameworkInstall` is ticked. Without it, the agent is not installed.
4. The component downloads and installs the agent, registers the device with the installer key, and confirms that the agent is in the list of installed programs.
5. If a step fails, the reason is written to the job output and saved on the device.
6. The monitor reads the saved reason and raises an alert. After the next successful run, the monitor returns to `OK`.

## Prerequisites

- A RapidFire Compliance Management subscription, and the installer key of each site from the RapidFire portal.
- Windows devices with PowerShell 5.1 and the Datto RMM agent.
- Access from the devices to `download.rapidfiretools.com` and the RapidFire Tools registration service. Access to `go.microsoft.com` and the Microsoft download servers is also needed when the component installs .NET Framework 4.8.
- Permission in Datto RMM to import components, create site variables, run jobs, and edit monitoring policies.

## Associated Content

### Component

| Name | Purpose |
|---|---|
| [Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) | Installs and registers the agent. Installs .NET Framework 4.8 when allowed. |

### Site Variables

| Name | Level | Type | Purpose |
|---|---|---|---|
| [RapidFireSiteToken](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String, masked | RapidFire installer key of the site. |
| [RapidFireNETFrameworkInstall](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String | Optional, but recommended. `true` installs .NET Framework 4.8 when it is missing. |
| [RapidFireReboot](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String | Optional. `true` restarts the device after .NET Framework 4.8 is installed. |

### Monitor

| Name | Type | Purpose |
|---|---|---|
| [Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240) | Component Monitor | Checks whether the last deployment failed, at the interval set in the policy, and raises an alert with the reason. |

## Implementation

### Step 1: Import the components

Import the two components, and add the deployment component to the `PVAL` group.

- [Component: Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52)
- [Component: Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240)

### Step 2: Create the site variables

Create these variables on each site, and then select them in the site variables of the deployment component:

- `RapidFireSiteToken`: a masked variable with the installer key of that site.
- `RapidFireNETFrameworkInstall`: `true`, if devices may not have .NET Framework 4.8. If it is not required, set it to `false` or leave it blank.
- `RapidFireReboot`: `true` only if devices can restart during the deployment. Otherwise set it to `false` or leave it blank.

A component variable that is filled in or ticked overrides the matching site variable for that run.

- [Site Variables](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables)

### Step 3: Test on one device

Run the deployment component on one test device. Leave `SiteToken` blank, so that the key of the site is used. Confirm that the log ends with `successfully installed and registered`, and that the device appears in the RapidFire portal.

- [Component: Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52)

### Step 4: Turn on the monitor

Add the monitor to a monitoring policy that targets the devices. Set the interval and the alert priority, and turn on auto-resolve.

- [Monitor: Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240)

### Step 5: Deploy

Run the deployment component on the remaining devices. Use a maintenance window if a restart is allowed. Run the component again on devices that needed a restart.

- [Component: Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52)

You'll know it worked when the job reports `successfully installed and registered`, the monitor shows `OK`, and the devices appear in the RapidFire portal.

## FAQ

### Q: What does "Invalid SiteKey" mean?

> RapidFire rejected the installer key. Correct the key in `RapidFireSiteToken`, or in `SiteToken` if you filled it in, and run the component again. The agent is already on the device, so the component repeats the registration only.

### Q: The log says "Discovery Agent is already installed", but I cannot see it in Programs and Features. Why?

> The component reads the list of installed programs in the registry. Programs and Features can hide some of these programs, and the agent can be one of them. The services on the device and the RapidFire portal also show whether the agent is present.

### Q: The deployment failed. What should I check?

> Read the reason in the alert or in the job output, then check the following:
>
> 1. `RapidFireSiteToken` contains the correct installer key and is selected in the component. If `SiteToken` is filled in, it is used instead.
> 2. The device can reach `download.rapidfiretools.com`.
> 3. No other installation is running on the device.
> 4. The script log on the device: `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-log.txt`

### Q: Why does the monitor show `WAITING`?

> .NET Framework 4.8 is missing, or the device must be restarted. Set `RapidFireNETFrameworkInstall` to `true` or tick `NETFrameworkInstall`, or restart the device. Then run the component again.

### Q: Does the monitor alert when the agent is missing?

> Only when a deployment ran and failed. If the deployment never ran, the monitor shows `NOT RUN`.

## Changelog

### 2026-12-30

- Initial version of the document