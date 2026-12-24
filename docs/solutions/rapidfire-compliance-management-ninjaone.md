---
id: 'faa1f6d9-246a-4da6-afe3-69f4535b6807'
slug: /faa1f6d9-246a-4da6-afe3-69f4535b6807
title: 'RapidFire Compliance Management - NinjaOne'
title_meta: 'RapidFire Compliance Management - NinjaOne'
keywords: ['rapidfire', 'compliance', 'discovery-agent', 'dotnet', 'datto-rmm']
description: 'Installs, registers, and monitors the RapidFire Compliance Management Discovery Agent with Datto RMM.'
tags: ['datto', 'alerting', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Purpose

This solution deploys the RapidFire Compliance Management Discovery Agent to Windows devices managed with Datto RMM. It installs the agent, registers it with the installer key of the site, and lets you choose which sites and devices receive it.

[Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) installs and registers the agent. [Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240) raises an alert when a deployment fails.

**Platform:** `Datto RMM`

### Key Capabilities

- **Control by site** – The site variable `RapidFireDeployment` decides whether the agent is installed on the devices of a site. A site without the variable does not receive it.
- **One key for each site** – The masked site variable `RapidFireSiteToken` holds the installer key, so nobody has to enter it for each job.
- **Exclusions** – You can exclude a whole site, or a single device with a user-defined field.
- **.NET Framework 4.8** – The deployment component checks for this prerequisite, and can install it and restart the device when you allow that.
- **Failure alerts** – A failed deployment raises an alert that shows the reason. The alert can close by itself after a successful run.
- **Clear logs** – The log shows each value that was used, and whether it came from the site or the component.

### Important Caveats & Behavior

- **Test before the rollout** – Deploy the agent to one test device first, and confirm that the device appears in the RapidFire portal.
- **A second run can be needed** – When .NET Framework 4.8 needs a restart, the agent is not installed in that run. Run the component again after the restart.
- **The restart is forced** – When `Reboot` is ticked, the device restarts 60 seconds after .NET Framework 4.8 is installed. Use a maintenance window.
- **`Disable` does not remove the agent** – It only stops new deployments.
- **The agent may not appear in Programs and Features** – The agent can be hidden there although it is installed. Check the log of the component or the RapidFire portal instead.
- **Installer key** – The key is masked in the script logs. It is visible in the job output when `ShowMaskedValue` is ticked, and can be visible in the job when it is entered in the component variable `SiteToken`.
- **What the alert covers** – The monitor reports failed deployments only. It does not report an agent that is missing because the deployment never ran or because the agent was removed later.

## How It Works

1. The deployment component checks whether `Discovery Agent` is already installed. If it is installed and registered, the component stops.
2. The component reads the variables. If the deployment is disabled, or the site or device is excluded, it exits without installing the agent.
3. The component checks for .NET Framework 4.8. If it is missing, the component installs it only when `NETFrameworkInstall` is ticked.
4. The component downloads and installs the agent, registers the device with the installer key, and confirms that the agent is in the list of installed programs.
5. If a step fails, the reason is written to the job output and saved on the device.
6. The monitor reads the saved reason and raises an alert. After the next successful run, the monitor returns to `OK`.

![Solution flow](../../../static/img/docs/faa1f6d9-246a-4da6-afe3-69f4535b6807/solution-flow.webp)

## Prerequisites

- A RapidFire Compliance Management subscription, and the installer key of each site from the RapidFire portal.
- Windows devices with PowerShell 5.1 and the Datto RMM agent.
- Access from the devices to `download.rapidfiretools.com` and the RapidFire Tools registration service. Access to `go.microsoft.com` and the Microsoft download servers is also needed when the component installs .NET Framework 4.8.
- Permission in Datto RMM to import components, create site variables, and edit monitoring policies.
- One free user-defined field, if you want to exclude single devices.

## Associated Content

### Component

| Name | Purpose |
|---|---|
| [Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) | Installs and registers the agent on sites where `RapidFireDeployment` is `Enable`. Installs .NET Framework 4.8 when allowed. |

### Site Variables

| Name | Level | Type | Purpose |
|---|---|---|---|
| [RapidFireDeployment](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String | `Enable` installs the agent on the devices of the site. `Disable` or no value does not. |
| [RapidFireSiteToken](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String, masked | Installer key of the site. |
| [RapidFireExcludeSite](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String | Optional. `true` excludes the whole site. |
| [RapidFireExcludeUdf](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Site | String | Optional. Number of the user-defined field that excludes a single device. |

### User-Defined Field (UDF)

| Name | Level | Type | Purpose |
|---|---|---|---|
| [Field selected in `RapidFireExcludeUdf`](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables) | Device | Text | Optional. `true` excludes the device from the deployment. |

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

Create `RapidFireDeployment` and `RapidFireSiteToken` on each site. Set `RapidFireDeployment` to `Enable` where the agent must be installed, and to `Disable` elsewhere. Create `RapidFireSiteToken` as a masked variable. Then select the site variables in the deployment component.

- [Site Variables](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables)

### Step 3: Set the exclusions (optional)

To exclude a whole site, create `RapidFireExcludeSite` with the value `true`.

To exclude single devices, choose a free user-defined field and give it a clear name, such as `Exclude RapidFire`. Create `RapidFireExcludeUdf` with the number of the field, and enter `true` in that field on each device to exclude.

- [Site Variables](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52#site-variables)

### Step 4: Test on one device

Run the deployment component on one test device of an `Enable` site. Confirm that the log ends with `successfully installed and registered`, and that the device appears in the RapidFire portal.

- [Component: Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52)

### Step 5: Turn on the monitor

Add the monitor to a monitoring policy that targets the devices. Set the interval and the alert priority, and turn on auto-resolve.

- [Monitor: Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240)

### Step 6: Deploy

Run the deployment component on the remaining devices. Tick `NETFrameworkInstall` if devices may not have .NET Framework 4.8. Tick `Reboot` only in a maintenance window. Run the component again on devices that needed a restart.

- [Component: Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52)

You'll know it worked when the job reports `successfully installed and registered`, the monitor shows `OK`, and the devices appear in the RapidFire portal.

## FAQ

### Q: Why did the job say "Compliance Management deployment is disabled or not set"?

> `RapidFireDeployment` is `Disable` or not set for the site. If you did set it to `Enable`, check the following:
>
> 1. The site variable is selected in the component.
> 2. The component has no component variable with the name `RapidFireDeployment`. An empty component variable can hide the value of the site.
> 3. The component variable `Deployment` is blank or `Enable`.
>
> The line that starts with `Deployment:` in the log shows the value that was used and where it came from.

### Q: What does "Invalid SiteKey" mean?

> RapidFire rejected the installer key. Correct `RapidFireSiteToken`, and run the component again. The agent is already on the device, so the component repeats the registration only.

### Q: The log says "Discovery Agent is already installed", but I cannot see it in Programs and Features. Why?

> The component reads the list of installed programs in the registry. Programs and Features can hide some of these programs, and the agent can be one of them. The services on the device and the RapidFire portal also show whether the agent is present.

### Q: The deployment failed. What should I check?

> Read the reason in the alert or in the job output, then check the following:
>
> 1. `RapidFireDeployment` is exactly `Enable` or `Disable`.
> 2. `RapidFireSiteToken` contains the correct installer key.
> 3. The device can reach `download.rapidfiretools.com`.
> 4. No other installation is running on the device.
> 5. The script log on the device: `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-log.txt`
> 6. The installer log on the device: `C:\ProgramData\_Automation\App\RapidFire\install-silent.log`

### Q: Why does the monitor show `WAITING`?

> .NET Framework 4.8 is missing, or the device must be restarted. Run the component with `NETFrameworkInstall` ticked, or restart the device, and then run the component again.

### Q: Does the monitor alert when the agent is missing?

> Only when a deployment ran and failed. If the deployment never ran, the monitor shows `NOT RUN`.

### Q: How do I stop the deployment for one device?

> Enter `true` in the user-defined field whose number is set in `RapidFireExcludeUdf`. This does not remove an agent that is already installed.

## Changelog

### 2026-12-24

- Initial version of the document