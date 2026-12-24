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
  date: 2026-12-24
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
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/Add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/PVAL-Add.webp)
5. On each site, go to `Settings` > `Variables` and add the [site variables](#site-variables) you need.
6. Open the component. Under `Variables` > `Global & Site`, select those site variables and save. Datto RMM does not send them to the device unless they are selected.

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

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

Run with `InstallCoreVPN`, `ShowVPN`, and `InstallDART` ticked.

![Image 5](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-core-vpn-dart.webp)

Expected output:

- Core VPN is installed and visible to the user, along with the Diagnostics and Reporting Tool.
- The three Umbrella values are reported as blank. This is normal when Umbrella is not being installed.
- The component reports:

```text
Parameters prepared successfully: -Core -DART -ShowVPN -Source "https://example.com/cisco_secure_client.zip"
```

### Scenario 3: Umbrella using site variables

Run with `InstallCoreVPN` and `InstallUmbrella` ticked and the text fields left blank. Use this to run one job across many clients, because each device gets the values from its own site.

![Image 6](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-umbrella-site-variables.webp)

Expected output:

- Core VPN is installed but hidden from the user, along with the Umbrella module.
- The component reports:

```text
Variable check:
  DownloadURL: using site variable CiscoDownloadURL = https://example.com/cisco_secure_client.zip
  UmbrellaUserID: using site variable CiscoUmbrellaUserID = 1234567
  UmbrellaFingerprint: using site variable CiscoUmbrellaFingerprint = abc123def456
  UmbrellaOrgID: using site variable CiscoUmbrellaOrgID = 2345678
Parameters prepared successfully: -Core -Fingerprint "abc123def456" -OrgID "2345678" -Source "https://example.com/cisco_secure_client.zip" -Umbrella -UserID "1234567"
```

### Scenario 4: All modules, hidden and locked down

Run with `InstallAllModules`, `HideFromAddRemovePrograms`, and `LockdownServices` ticked.

![Image 7](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-all-modules.webp)

Expected output:

- All modules are installed, hidden from Add/Remove Programs, and their services are protected from changes.
- The component reports:

```text
Parameters prepared successfully: -All -ARP -Fingerprint "abc123def456" -Lockdown -OrgID "2345678" -Source "https://example.com/cisco_secure_client.zip" -UserID "1234567"
```

### Scenario 5: Override site values for one job

Run with `InstallUmbrella` ticked, `DownloadURL = https://example.com/test.zip`, and `UmbrellaOrgID = 7654321`.

![Image 8](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/scenario-override-one-job.webp)

Expected output:

- The two filled-in values are used for this job only. The blank fields still use the site variables.
- The component reports:

```text
Variable check:
  DownloadURL: using component variable DownloadURL = https://example.com/test.zip
  UmbrellaUserID: using site variable CiscoUmbrellaUserID = 1234567
  UmbrellaFingerprint: using site variable CiscoUmbrellaFingerprint = abc123def456
  UmbrellaOrgID: using component variable UmbrellaOrgID = 7654321
Parameters prepared successfully: -Fingerprint "abc123def456" -OrgID "7654321" -Source "https://example.com/test.zip" -Umbrella -UserID "1234567"
```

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
| `ShowVariableValues` | Boolean | `true` | Prints the Umbrella values in the job output. When unticked, they appear as `********`. |
| `DownloadURL` | String | Blank | URL of the Cisco Secure Client ZIP. Blank uses the `CiscoDownloadURL` site variable, then the attached or pre-staged ZIP. |
| `UmbrellaUserID` | String | Blank | Umbrella user ID. Blank uses the `CiscoUmbrellaUserID` site variable. |
| `UmbrellaFingerprint` | String | Blank | Umbrella fingerprint. Blank uses the `CiscoUmbrellaFingerprint` site variable. |
| `UmbrellaOrgID` | String | Blank | Umbrella organization ID. Blank uses the `CiscoUmbrellaOrgID` site variable. |

If both a component variable and its site variable have a value, the component variable is used.

### Site Variables

Create these under the site's `Settings` > `Variables`. The names must match exactly.

| Variable Name | Example | Value | Masked | Description |
| ------------- | ------- | ----- | ------ | ----------- |
| `CiscoUmbrellaUserID` | `1234567` | `userId` from the client's `OrgInfo.json` | Yes | Umbrella user ID. Needed for Umbrella or all modules. |
| `CiscoUmbrellaFingerprint` | `abc123def456` | `fingerprint` from the client's `OrgInfo.json` | Yes | Umbrella fingerprint. Needed for Umbrella or all modules. |
| `CiscoUmbrellaOrgID` | `2345678` | `organizationId` from the client's `OrgInfo.json` | Yes | Umbrella organization ID. Needed for Umbrella or all modules. |
| `CiscoDownloadURL` | `https://example.com/cisco_secure_client.zip` | Direct link to the ZIP | No | URL of the Cisco Secure Client ZIP. Not needed if the ZIP is attached to the component. |

:::Important   
While `ShowVariableValues` is ticked, masked site variables appear in plain text in the job output. Untick it once the values are confirmed. The download URL is always printed, so do not use a link that contains a password or access token.
:::

## Output

- Activity Log
  - StdOut shows which variables were used, the parameters passed to the script, and the log entries from the run.
  - StdErr shows the reason for a failure. The job exits with code `0` on success and `1` on failure.

  With `ShowVariableValues` ticked, StdOut shows the Umbrella values:

  ![Image 9](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/activity-log-values-shown.webp)

  With `ShowVariableValues` unticked, the Umbrella values are hidden:

  ![Image 10](../../../static/img/docs/99064e0c-d951-4a85-a597-a0d50e0a8f2c/activity-log-values-hidden.webp)

- Script logs on the device:
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-log.txt`
  - `C:\ProgramData\_automation\script\Cisco Secure Client\Install-CiscoSecureClient-error.txt`

## Attachments

- [Install Cisco Secure Client [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-cisco-secure-client-win.cpt)

## Changelog

### 2026-12-24

- Initial version of the document