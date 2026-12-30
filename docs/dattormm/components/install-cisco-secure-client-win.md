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
- The Cisco Secure Client installer, saved as `cisco_secure_client.zip`. See [Prerequisites](#prerequisites).
- For the Umbrella module or all modules: the client's Umbrella user ID, fingerprint, and organization ID. These are in the `OrgInfo.json` file downloaded from the client's Umbrella dashboard.

## Prerequisites

**For Windows:**

Download the `Cisco Secure Client Pre-Deployment Package (Windows) - includes individual MSI files` and attach it to the `Files` section of the `Install Cisco Secure Client [WIN]` component in Datto RMM as `cisco_secure_client.zip`.

**NOTE**  
To access/download this file, you will need a login to the Cisco portal. If you do not have a portal login, please create one and validate your access before attempting to download the file; otherwise, you will receive an error like this:  
![Error Image](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Prerequisites-1.webp)

The file can be downloaded from [Cisco Software Download](https://software.cisco.com/download/home/286330811/type/282364313/release/5.1.7.80). Cisco changes this download URL for each release. Prefer downloading the latest stable version of the tool.

Go to the latest release and download the package for Windows.

![Image 1](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Prerequisites-2.webp)  
![Image 2](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Prerequisites-3.webp)

Save the downloaded file as `cisco_secure_client.zip`, without extracting it. After importing the component, open it for editing, go to the `Files` section, click `Add file`, select `cisco_secure_client.zip`, and save the component. For the full steps, see [Attach the Installer to the Component](#attach-the-installer-to-the-component).

![Image](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/attach-installer-file.webp)

If the file is not attached to the component, upload it to your own file server with public access instead. Cisco does not provide a public download URL for the installer. See [Host the Installer on Your Own File Server](#host-the-installer-on-your-own-file-server).

It is mandatory to attach the file with the exact name `cisco_secure_client.zip` to use the component. If Windows hides file extensions, make sure the file is not saved as `cisco_secure_client.zip.zip`.

## Implementation

### Import the Component

1. Download the component [Install Cisco Secure Client [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-cisco-secure-client-win.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 3](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 4](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 5](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/PVAL-Add.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

### Attach the Installer to the Component

1. In Datto RMM, open the imported `Install Cisco Secure Client [WIN]` component for editing.
2. Go to the `Files` section and click `Add file`.
3. Select `cisco_secure_client.zip`.
4. Check that the name shown under `Files` is exactly `cisco_secure_client.zip`.  
  ![Image 6](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/attach-installer-file.webp)
5. Save the component and wait for the message that confirms the upload succeeded.
6. Leave `DownloadURL` blank when you run the component, and do not set `CiscoDownloadURL`. A URL is used instead of the attached file.

Datto RMM accepts files up to 3 GB each. If you import a newer version of this component later, check that the file is still attached.

### Host the Installer on Your Own File Server

Use this option only when the installer is not attached to the component.

1. Upload `cisco_secure_client.zip` to your own file server, with public access.
2. Copy the direct download link, for example `https://files.example.com/cisco_secure_client.zip`. Open it in a private browser window. The download must start without a sign-in or preview page.
3. Enter the link in the `DownloadURL` component variable when you schedule the job, or save it in the `CiscoDownloadURL` site variable.

`Important` Anyone who has a public link can download the file, and the link is printed in the job output. Do not use a link that contains a password or access token.

### Set Up the Umbrella Site Variables

Only needed for the Umbrella module or all modules, when you want to store the values per client.

1. On each site, go to `Settings` > `Variables` and add the [site variables](#site-variables).
2. Open the component. Under `Variables` > `Global & Site`, select those site variables and save. Datto RMM does not send them to the device unless they are selected.

All other options, such as the modules to install, are component variables. Set them when you schedule the component.

## Sample Run

The Files and Quick Job images in this document are illustrations. The Datto RMM interface may look slightly different.

![Image 7](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/sample-run.webp)

## Examples

All IDs and URLs below are samples. Scenarios 2 to 4 use the installer attached to the component.

### Scenario 1: All variables left at their defaults

Run with all variables left at their defaults.

Expected output:

- Nothing is installed, because no module is selected by default.
- The job fails with `No modules were selected. Tick InstallAllModules or at least one module variable.`

### Scenario 2: Core VPN and DART

Run with `InstallCoreVPN`, `ShowVPN`, and `InstallDART` ticked, and the text fields left blank.

![Image 8](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-core-vpn-dart.webp)

Expected output:

- Core VPN is installed and visible to the user, along with the Diagnostics and Reporting Tool.
- The component reports:

```text
Parameters prepared successfully: -Core -DART -ShowVPN -Source "C:\ProgramData\_automation\script\Cisco Secure Client\cisco_secure_client.zip"
```

### Scenario 3: Umbrella using site variables

Run with `InstallCoreVPN` and `InstallUmbrella` ticked, and the text fields left blank. Each device gets the Umbrella values from its own site, so one job can cover many clients.

![Image 9](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-umbrella.webp)

Expected output:

- Core VPN is installed but hidden from the user, along with the Umbrella module.
- The component reports:

```text
Parameters prepared successfully: -Core -Fingerprint "********" -OrgID "********" -Source "C:\ProgramData\_automation\script\Cisco Secure Client\cisco_secure_client.zip" -Umbrella -UserID "********"
```

### Scenario 4: All modules, hidden and locked down

Run with `InstallAllModules`, `HideFromAddRemovePrograms`, and `LockdownServices` ticked, and the text fields left blank to use the Umbrella site variables.

![Image 10](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-all-modules.webp)

Expected output:

- All modules are installed, hidden from Add/Remove Programs, and their services are protected from changes.
- The component reports:

```text
Parameters prepared successfully: -All -ARP -Fingerprint "********" -Lockdown -OrgID "********" -Source "C:\ProgramData\_automation\script\Cisco Secure Client\cisco_secure_client.zip" -UserID "********"
```

### Scenario 5: Installer from your own file server

Run with `InstallUmbrella` ticked, `DownloadURL = https://files.example.com/cisco_secure_client.zip`, and `UmbrellaOrgID = 7654321`.

![Image 11](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-component-values.webp)

Expected output:

- The two filled-in values are used for every device in this job. The two blank fields still use the site variables.
- The component reports:

```text
Parameters prepared successfully: -Fingerprint "********" -OrgID "********" -Source "https://files.example.com/cisco_secure_client.zip" -Umbrella -UserID "********"
```

## Installer Source Order

The component uses the first of these it finds. If there is none, the job fails with `No installer source was found`.

1. `DownloadURL` component variable
2. `CiscoDownloadURL` site variable
3. `cisco_secure_client.zip` attached to the component under `Files`
4. `C:\ProgramData\_automation\script\Cisco Secure Client\cisco_secure_client.zip` already on the device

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
| `DownloadURL` | String | Blank | Direct download link to `cisco_secure_client.zip` on your own file server. Leave blank when the installer is attached to the component. Blank uses the `CiscoDownloadURL` site variable, then the attached file. |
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
| `CiscoDownloadURL` | `https://files.example.com/cisco_secure_client.zip` | Direct download link on your own file server | No | Only needed when the installer is not attached to the component. |

`Important` The Umbrella user ID, fingerprint, and organization ID always appear as `********` in the job output. The download URL is printed.

## Output

- Activity Log
  - StdOut shows the parameters passed to the script, and the log entries from the run.
  - StdErr shows the reason for a failure. The job exits with code `0` on success and `1` on failure.

- Script logs on the device:
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-log.txt`
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-error.txt`

## Attachments

- [Install Cisco Secure Client [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-cisco-secure-client-win.cpt)

## Changelog

### 2026-12-23

- Initial version of the document