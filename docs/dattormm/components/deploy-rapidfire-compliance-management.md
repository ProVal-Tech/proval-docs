---
id: '7f73ac84-8e1d-4f1c-a09a-26367b519f52'
slug: /7f73ac84-8e1d-4f1c-a09a-26367b519f52
title: 'Deploy - RapidFire Compliance Management'
title_meta: 'Deploy - RapidFire Compliance Management'
keywords: ['rapidfire', 'compliance', 'discovery-agent', 'dotnet', 'install']
description: 'Installs and registers the RapidFire Compliance Management Discovery Agent.'
tags: ['datto', 'installation', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This component installs the RapidFire Compliance Management Discovery Agent and registers it with the installer key of the site. The key comes from the site variable `RapidFireSiteToken`, or from the component variable `SiteToken` when it is filled in.

The agent requires .NET Framework 4.8. The component checks for it first, and can install it and restart the device when you allow that. On a device where the agent is already installed and registered, the component reports that and stops.

## Dependencies

- The RapidFire installer key of each site, saved in the site variable `RapidFireSiteToken`. See [Site Variables](#site-variables).
- .NET Framework 4.8 or later. This is a prerequisite, and the agent is not installed without it. The component can install it when the site variable `RapidFireNETFrameworkInstall` or the component variable `NETFrameworkInstall` allows that.
- PowerShell 5.1 on a Windows device. The component must run as SYSTEM.
- Access to `https://download.rapidfiretools.com` and the RapidFire Tools registration service. Access to `https://go.microsoft.com` and the Microsoft download servers is also needed when the component installs .NET Framework 4.8.

This component is part of the solution [RapidFire Compliance Management](/docs/faa1f6d9-246a-4da6-afe3-69f4535b6807).

## Implementation

1. Download the component [Deploy - RapidFire Compliance Management](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/deploy-rapidfire-compliance-management.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/import.webp)  
4. After importing the component to Datto RMM, always add it to the `PVAL` group.  
    - Steps to add the component to the `PVAL` group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/add-to-group.webp)  
    iii. Select the group as `PVAL`.  
    ![Image 3](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/image1.webp)
5. Create the site variables on each site, and select them in the component. See [Site Variables](#site-variables).  

:::note   
For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).
:::

:::important   
Before the first rollout:

- Each site has its own installer key. When `SiteToken` is blank, each device uses the key of its own site, so one job can cover several sites. A key in `SiteToken` is used for every device in the job.
- Run the component on one test device, and confirm that the device appears in the RapidFire portal.
- Use a maintenance window when a restart is allowed with `RapidFireReboot` or `Reboot`. The restart is forced 60 seconds after .NET Framework 4.8 is installed.
:::

## Site Variables

| Variable Name | Level | Required | Value | Description |
| ------------- | ----- | -------- | ----- | ----------- |
| `RapidFireSiteToken` | Site | Yes, unless `SiteToken` is filled in | Installer key | RapidFire installer key of the site. Create the variable as masked. |
| `RapidFireNETFrameworkInstall` | Site | No, but recommended | `true`, `false`, or blank | `true` installs .NET Framework 4.8 on devices of the site where it is missing. If you do not need it, set it to `false` or leave it blank. |
| `RapidFireReboot` | Site | No | `true`, `false`, or blank | `true` restarts the device after .NET Framework 4.8 is installed. If you do not need it, set it to `false` or leave it blank. The restart is then suppressed. |

- When a site variable is not required, set it to `false` or leave it blank. Leave `RapidFireSiteToken` blank only when you enter the key in `SiteToken`.
- A component variable overrides the site variable for that run when it is filled in or ticked. See [Datto Variables](#datto-variables).
- Select the site variables in the component. If they are not selected, Datto RMM may not send the values.
- Any other value for `RapidFireNETFrameworkInstall` or `RapidFireReboot` is reported as a failure, and nothing is installed.
- `RapidFireReboot` applies only when the component installs .NET Framework 4.8 in the same run. It does not restart other devices.
- Do not create component variables with the same names as the site variables. An empty component variable can hide the value of the site.

## Sample Run

Run the component on a site where the site variables are set. Leave the component variables at their defaults, so that the values of the site are used:

| Variable | Level | Value |
| -------- | ----- | ----- |
| `RapidFireSiteToken` | Site | Installer key of the site |
| `RapidFireNETFrameworkInstall` | Site | `true` |
| `RapidFireReboot` | Site | `false` or blank |
| `SiteToken` | Component | Blank |
| `NETFrameworkInstall` | Component | Unticked |
| `Reboot` | Component | Unticked |

![Image 4](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/sample-run.webp)

## Examples

### Scenario 1: Install the agent on a device that already has .NET Framework 4.8

The installation of .NET Framework 4.8 and the restart are not required. Set both site variables to `false` or leave them blank.

| Variable | Level | Value |
| -------- | ----- | ----- |
| `RapidFireSiteToken` | Site | Installer key of the site |
| `RapidFireNETFrameworkInstall` | Site | `false` or blank |
| `RapidFireReboot` | Site | `false` or blank |
| `SiteToken` | Component | Blank |
| `NETFrameworkInstall` | Component | Unticked |
| `Reboot` | Component | Unticked |

Expected output:

- .NET Framework 4.8 is found, so nothing is installed for it.
- The agent is installed and registered, and the exit code is `0`.

Quick Job settings:

![Scenario 1 - Install the agent on a device that already has .NET Framework 4.8](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/scenario-1.webp)

### Scenario 2: Install .NET Framework 4.8 and the agent on every device of a site

Set `RapidFireNETFrameworkInstall` to `true` on the site. A restart is not required, so set `RapidFireReboot` to `false` or leave it blank. Use this for a rollout, because nobody has to change the job.

| Variable | Level | Value |
| -------- | ----- | ----- |
| `RapidFireSiteToken` | Site | Installer key of the site |
| `RapidFireNETFrameworkInstall` | Site | `true` |
| `RapidFireReboot` | Site | `false` or blank |
| `SiteToken` | Component | Blank |
| `NETFrameworkInstall` | Component | Unticked |
| `Reboot` | Component | Unticked |

Expected output:

- .NET Framework 4.8 is installed on devices where it is missing. The restart is suppressed.
- If .NET Framework 4.8 is detected right away, the agent is installed in the same run, and the exit code is `0`.
- Otherwise the exit code is `3010`. Restart the device, and run the component again.

Quick Job settings:

![Scenario 2 - Install .NET Framework 4.8 and the agent on every device of a site](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/scenario-2.webp)

### Scenario 3: Install .NET Framework 4.8 for one job, without a restart

The site variables are `false` or blank. Tick the component variable `NETFrameworkInstall`. It overrides `RapidFireNETFrameworkInstall` for this run.

| Variable | Level | Value |
| -------- | ----- | ----- |
| `RapidFireSiteToken` | Site | Installer key of the site |
| `RapidFireNETFrameworkInstall` | Site | `false` or blank |
| `RapidFireReboot` | Site | `false` or blank |
| `SiteToken` | Component | Blank |
| `NETFrameworkInstall` | Component | Ticked |
| `Reboot` | Component | Unticked |

Expected output:

- The result is the same as in Scenario 2, but only for the devices in this job.

Quick Job settings:

![Scenario 3 - Install .NET Framework 4.8 for one job, without a restart](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/scenario-3.webp)

### Scenario 4: Install .NET Framework 4.8 for one job, and restart the device

The site variables are `false` or blank. Tick the component variables `NETFrameworkInstall` and `Reboot`. They override both site variables for this run.

| Variable | Level | Value |
| -------- | ----- | ----- |
| `RapidFireSiteToken` | Site | Installer key of the site |
| `RapidFireNETFrameworkInstall` | Site | `false` or blank |
| `RapidFireReboot` | Site | `false` or blank |
| `SiteToken` | Component | Blank |
| `NETFrameworkInstall` | Component | Ticked |
| `Reboot` | Component | Ticked |

Expected output:

- .NET Framework 4.8 is installed, the device restarts after 60 seconds, and the exit code is `3010`.
- The agent is not installed yet. Run the component again after the restart.

Quick Job settings:

![Scenario 4 - Install .NET Framework 4.8 for one job, and restart the device](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/scenario-4.webp)

### Scenario 5: .NET Framework 4.8 is missing, and its installation is not allowed

`RapidFireNETFrameworkInstall` is `false` or blank, and `NETFrameworkInstall` is unticked.

Expected output:

- Nothing is installed

### Scenario 6: The installer key is not valid

Expected output:

- The agent is installed on the device but not registered, and the exit code is `1`.
- The reason is saved on the device for the monitor [Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240), which raises an alert.
- After you correct the key, run the component again. It repeats the registration only.

### Scenario 7: The installer key is missing

Run with `SiteToken` left blank on a site where `RapidFireSiteToken` is blank or not set.

Expected output:

- Nothing is installed, and the exit code is `1`. The monitor raises an alert.

## Datto Variables

A component variable overrides the matching site variable for that run when it is filled in or ticked. When it is blank or unticked, the site variable is used.

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `SiteToken` | String | Blank | Installer key for this run only. Blank uses the site variable `RapidFireSiteToken`. |
| `NETFrameworkInstall` | Boolean | `false` | `true` installs .NET Framework 4.8 in this run when it is missing. `false` uses the site variable `RapidFireNETFrameworkInstall`. |
| `Reboot` | Boolean | `false` | `true` restarts the device after .NET Framework 4.8 is installed in this run. `false` uses the site variable `RapidFireReboot`. |

An unticked component variable does not turn off a site variable that is `true`. To turn the option off, set the site variable to `false` or leave it blank.

:::important 
The value of `SiteToken` can be visible to people who can view the job. Use the masked site variable `RapidFireSiteToken` instead whenever possible.
:::

## Output

- Activity Log. The log shows each step of the run.

- Exit codes:
  - `0`: The agent was installed and registered, or was already installed.
  - `1`: A step failed, a variable is missing or incorrect, or .NET Framework 4.8 is not installed.
  - `3010`: .NET Framework 4.8 was installed, and a restart was started or is needed. Run the component again after the restart.

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-log.txt`
  - `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-error.txt`: the reason why the last run failed or did not finish. The next run removes it, unless that run also fails or does not finish.
  
- The installer key is always masked in the job output and in the script logs.

## Attachments

- [Deploy - RapidFire Compliance Management](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/deploy-rapidfire-compliance-management.cpt)

## Changelog

### 2026-12-30

- Initial version of the document