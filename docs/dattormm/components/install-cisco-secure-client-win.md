---
id: '99064e0c-d951-4a85-a597-a0d50e0a8f2c'
slug: /99064e0c-d951-4a85-a597-a0d50e0a8f2c
title: 'Install Cisco Secure Client [WIN]'
title_meta: 'Install Cisco Secure Client [WIN]'
keywords: ['cisco', 'secure client', 'umbrella', 'vpn', 'anyconnect', 'install', 'datto']
description: 'Installs Cisco Secure Client and the selected modules on Windows devices from Datto RMM.'
tags: ['cisco', 'installation', 'software', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

Installs Cisco Secure Client and the modules you select on Windows devices. The component downloads the signed `Install-CiscoSecureClient` script, checks its signature, and runs it.

Run it on demand, once per device, or again when you need to add modules. It is for Windows devices only. The job fails without installing anything if no module is selected or a required value is missing.

## Dependencies

- [Install-CiscoSecureClient](/docs/fc6bcac9-770a-46dc-902c-7176cb1d73ea) agnostic script
- PowerShell 5.1 and HTTPS access to `contentrepo.net` on the device
- The Cisco Secure Client ZIP. The component uses the first of these it finds:
  1. `DownloadURL` component variable
  2. `CiscoDownloadURL` site variable
  3. `cisco_secure_client.zip` attached to the component
  4. `C:\ProgramData\_automation\script\Cisco Secure Client\cisco_secure_client.zip` on the device
- For the Umbrella module or all modules: the client's Umbrella user ID, fingerprint, and organization ID. These are in the `OrgInfo.json` file downloaded from the client's Umbrella dashboard.

## Implementation

1. Download the component [Install Cisco Secure Client [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-cisco-secure-client-win.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/PVAL-Add.webp)
5. If you want to store values per client, go to each site's `Settings` > `Variables` and add the [site variables](#site-variables) you need.
6. Open the imported component. Under `Variables` > `Global & Site`, select the [site variables](#site-variables) from primary site that has it, then save the component. You only need to select it once: Datto RMM matches the variable by name, and each device receives the value from its own site. If it isn't selected, the component may not receive the site token, even when the variable is set on the site.

:::important   
For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).   
:::

## Sample Run

The Quick Job images in this document are illustrations. The Datto RMM interface may look slightly different.

![Image 4](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/sample-run.webp)

## Examples

All IDs and URLs below are samples.

### Scenario 1: All variables left at their defaults

Run with all variables left at their defaults.

Expected output:

- Nothing is installed, because no module is selected by default.
- The job fails with `No modules were selected. Tick InstallAllModules or at least one module variable.`

### Scenario 2: Core VPN and DART

Run with `InstallCoreVPN`, `ShowVPN`, and `InstallDART` ticked. The download URL comes from the site variable.

![Image 5](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-core-vpn-dart.webp)

### Scenario 3: Umbrella using site variables

Run with `InstallCoreVPN` and `InstallUmbrella` ticked, and the text fields left blank. Each device gets the values from its own site, so one job can cover many clients.

![Image 6](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-umbrella.webp)

### Scenario 4: All modules, hidden and locked down

Run with `InstallAllModules`, `HideFromAddRemovePrograms`, and `LockdownServices` ticked, and the text fields left blank to use the site variables.

![Image 7](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-all-modules.webp)

### Scenario 5: Umbrella using component variables

Run with `InstallUmbrella` ticked, `DownloadURL = https://example.com/test.zip`, and `UmbrellaOrgID = 7654321`.

![Image 8](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-component-values.webp)

## Datto Variables

### Component Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `InstallAllModules` | Boolean | `false` | Installs all modules. Needs the three Umbrella values. The individual module choices are not needed. |
| `InstallCoreVPN` | Boolean | `false` | Installs the Core VPN module. |
| `ShowVPN` | Boolean | `false` | Shows the VPN module to the user. Only applies with `InstallCoreVPN` or `InstallAllModules`. |
| `InstallUmbrella` | Boolean | `false` | Installs the Umbrella module. Needs the three Umbrella values. |
| `InstallDART` | Boolean | `false` | Installs the Diagnostics and Reporting Tool module. |
| `InstallStartBeforeLogin` | Boolean | `false` | Installs the Start Before Login module. |
| `InstallNetworkVisibility` | Boolean | `false` | Installs the Network Visibility module. |
| `InstallNetworkAccessManager` | Boolean | `false` | Installs the Network Access Manager module. |
| `InstallVPNPosture` | Boolean | `false` | Installs the VPN Posture (HostScan) module. |
| `InstallISEPosture` | Boolean | `false` | Installs the ISE Posture module. |
| `InstallZeroTrustAccess` | Boolean | `false` | Installs the Zero Trust Access module. |
| `InstallThousandEyes` | Boolean | `false` | Installs the ThousandEyes Endpoint Agent module. |
| `HideFromAddRemovePrograms` | Boolean | `false` | Hides the modules from Add/Remove Programs. |
| `LockdownServices` | Boolean | `false` | Prevents changes to the Cisco Secure Client services, including by administrators. |
| `DownloadURL` | String | Blank | URL of the Cisco Secure Client ZIP. Blank uses the `CiscoDownloadURL` site variable, then the attached or pre-staged ZIP. |
| `UmbrellaUserID` | String | Blank | Umbrella user ID. Blank uses the `CiscoUmbrellaUserID` site variable. |
| `UmbrellaFingerprint` | String | Blank | Umbrella fingerprint. Blank uses the `CiscoUmbrellaFingerprint` site variable. |
| `UmbrellaOrgID` | String | Blank | Umbrella organization ID. Blank uses the `CiscoUmbrellaOrgID` site variable. |

If both a component variable and its site variable have a value, the component variable is used.

### Site Variables

Create these under the site's `Settings` > `Variables`, then select them in the component. The names must match exactly.

| Variable Name | Example | Value | Masked | Description |
| ------------- | ------- | ----- | ------ | ----------- |
| `CiscoUmbrellaUserID` | `1234567` | `userId` from the client's `OrgInfo.json` | Yes | Umbrella user ID. Needed for Umbrella or all modules. |
| `CiscoUmbrellaFingerprint` | `abc123def456` | `fingerprint` from the client's `OrgInfo.json` | Yes | Umbrella fingerprint. Needed for Umbrella or all modules. |
| `CiscoUmbrellaOrgID` | `2345678` | `organizationId` from the client's `OrgInfo.json` | Yes | Umbrella organization ID. Needed for Umbrella or all modules. |
| `CiscoDownloadURL` | `https://example.com/cisco_secure_client.zip` | Direct link to the ZIP | No | URL of the Cisco Secure Client ZIP. Not needed if the ZIP is attached to the component. |

:::important   
The Umbrella user ID, fingerprint, and organization ID always appear as `********` in the job output. The download URL is printed, so do not use a link that contains a password or access token.  
:::

## Output

- Activity Log
  - `StdOut` shows the parameters passed to the script, and the log entries from the run.
  - `StdErr` shows the reason for a failure. The job exits with code `0` on success and `1` on failure.

- Script logs on the device:
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-log.txt`
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-error.txt`

## Attachments

- [Install Cisco Secure Client [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-cisco-secure-client-win.cpt)

## Changelog

### 2026-12-30

- Initial version of the document