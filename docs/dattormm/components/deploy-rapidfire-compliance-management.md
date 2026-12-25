---
id: '7f73ac84-8e1d-4f1c-a09a-26367b519f52'
slug: /7f73ac84-8e1d-4f1c-a09a-26367b519f52
title: 'Deploy - RapidFire Compliance Management'
title_meta: 'Deploy - RapidFire Compliance Management'
keywords: ['rapidfire', 'compliance', 'discovery-agent', 'dotnet', 'install']
description: 'Installs and registers the RapidFire Compliance Management Discovery Agent on sites where it is enabled.'
tags: ['datto', 'installation', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Overview

This component installs the RapidFire Compliance Management Discovery Agent and registers it with the installer key of the site. The site variable `RapidFireDeployment` controls which sites it applies to.

The agent requires .NET Framework 4.8. The component checks for it first, and can install it and restart the device when you allow that. On a device where the agent is already installed and registered, the component reports that and stops.

## Dependencies

- The site variables `RapidFireDeployment` and `RapidFireSiteToken`. See [Site Variables](#site-variables).
- A RapidFire installer key for each site.
- .NET Framework 4.8 or later. The component can install it.
- PowerShell 5.1 on a Windows device. The component must run as SYSTEM.
- Access to `https://download.rapidfiretools.com` and the RapidFire Tools registration service. Access to `https://go.microsoft.com` and the Microsoft download servers is also needed when the component installs .NET Framework 4.8.

This component is part of the solution [RapidFire Compliance Management - Datto](/docs/faa1f6d9-246a-4da6-afe3-69f4535b6807).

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

- Run the component on one test device, and confirm that the device appears in the RapidFire portal.
- Use a maintenance window when `Reboot` is ticked. The restart is forced 60 seconds after .NET Framework 4.8 is installed.
:::

## Site Variables

| Variable Name | Level | Required | Value | Description |
| ------------- | ----- | -------- | ----- | ----------- |
| `RapidFireDeployment` | Site | Yes | `Enable` or `Disable` | `Enable` installs the agent. `Disable`, or no value, does not. |
| `RapidFireSiteToken` | Site | Yes | Installer key | RapidFire installer key of the site. Create the variable as masked. |
| `RapidFireExcludeSite` | Site | No | `true` or `false` | `true` excludes the whole site. |
| `RapidFireExcludeUdf` | Site | No | UDF number, for example `10` | Number of the user-defined field that excludes a single device. A device is excluded when that field contains `true`. |

- `Disable` does not remove an agent that is already installed.
- Any other value for `RapidFireDeployment` is reported as a failure, and the agent is not installed.
- Select the site variables in the component. If they are not selected, Datto RMM may not send the values.
- Do not create component variables with the same names as the site variables. An empty component variable can hide the value of the site.

## Sample Run

Run the component on a site where `RapidFireDeployment` is `Enable` and `RapidFireSiteToken` contains the installer key. Leave all component variables at their defaults:

![Image 4](../../../static/img/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52/sample-run.webp)

## Examples

### Scenario 1: Install the agent on a device that has .NET Framework 4.8

Run on a site where `RapidFireDeployment` is `Enable`. Leave the component variables at their defaults.

### Scenario 2: .NET Framework 4.8 is missing

Run with `NETFrameworkInstall` unticked.

### Scenario 3: Install .NET Framework 4.8 and restart the device

Run with user parameters `NETFrameworkInstall` and `Reboot` ticked.

### Scenario 4: Install .NET Framework 4.8 without a restart

Run with user parameter `NETFrameworkInstall` ticked and `Reboot` unticked.

Expected output:

- .NET Framework 4.8 is installed, and the restart is suppressed.
- If .NET Framework 4.8 is detected right away, the component continues and installs the agent.
- Otherwise the exit code is `3010`. Restart the device, and run the component again.

### Scenario 5: The deployment is disabled for the site

Run on a site where the site variable `RapidFireDeployment` is `Disable` or not set.

### Scenario 6: The installer key is not valid

- The agent is installed on the device but not registered, and the exit code is `1`.
- The reason is saved on the device for the monitor [Monitor - RapidFire Compliance Management Installation](/docs/49061200-8d18-41ef-ab0e-143fe353b240), which raises an alert.
- After you correct the key, run the component again. It repeats the registration only.


## Datto Variables

A component variable that is filled in applies to that run only and replaces the matching site variable.

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `Deployment` | String | Blank | `Enable` or `Disable`. Blank uses the site variable `RapidFireDeployment`. |
| `SiteToken` | String | Blank | Installer key. Blank uses the site variable `RapidFireSiteToken`. |
| `ExcludeSite` | Boolean | `false` | `true` excludes every device in the run. `false` uses the site variable `RapidFireExcludeSite`. |
| `ExcludeUdf` | String | Blank | UDF number, for example `10`. Blank uses the site variable `RapidFireExcludeUdf`. |
| `NETFrameworkInstall` | Boolean | `false` | `true` installs .NET Framework 4.8 when it is missing. `false` only reports that it is missing. |
| `Reboot` | Boolean | `false` | `true` restarts the device after .NET Framework 4.8 is installed. `false` suppresses the restart. |
| `ShowMaskedValue` | Boolean | `false` | `true` shows the installer key in the job output. `false` shows `********`. Use `true` for troubleshooting only. |

:::important 
The value of `SiteToken` can be visible to people who can view the job. Use the masked site variable `RapidFireSiteToken` instead whenever possible.
:::

## Output

- Activity Log. 

- The log shows whether each value came from the site variable or the component variable.

- Exit codes:
  - `0`: The agent was installed and registered, was already installed, or the deployment is disabled or excluded.
  - `1`: A step failed, a variable is missing or incorrect, or .NET Framework 4.8 is not installed.
  - `3010`: .NET Framework 4.8 was installed, and a restart was started or is needed. Run the component again after the restart.

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-log.txt`
  - `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-error.txt`: the reason why the last run failed or did not finish. The next run removes it, unless that run also fails or does not finish.
  - `C:\ProgramData\_Automation\App\RapidFire\install-silent.log`: the log of the MSI installer.

- The installer key is always masked in the script logs. In the job output it is masked unless `ShowMaskedValue` is `true`.

## Attachments

- [Deploy - RapidFire Compliance Management](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/deploy-rapidfire-compliance-management.cpt)

## Changelog

### 2026-12-24

- Initial version of the document