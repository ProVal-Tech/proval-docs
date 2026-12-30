---
id: '28c27e50-70cd-4f4d-b2b8-856057bb24c1'
slug: /28c27e50-70cd-4f4d-b2b8-856057bb24c1
title: 'Install - DuoAuthForWinLogon'
title_meta: 'Install - DuoAuthForWinLogon'
keywords: ['duo', 'mfa', 'windows-logon', 'rdp', 'install']
description: 'Installs or updates Duo Authentication for Windows Logon.'
tags: ['datto', 'installation', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This component installs Duo Authentication for Windows Logon, or updates it to the latest version. It installs Duo on every device where it runs, so target only the devices that need Duo.

Run it once to deploy Duo, and again whenever you want devices updated. On a device that already has the latest version, it reports that and stops.

## Dependencies

- Agnostic script: [Install-DuoAuthForWinLogon](/docs/810212d7-3608-4484-80fa-85dd23bc32ad)
- A Duo RDP application, with its integration key, secret key, and API hostname. Enter them as site variables or as component variables. See [Duo Keys](#duo-keys).
- PowerShell 5.1 on a Windows device. The component must run as SYSTEM.
- Access to `https://contentrepo.net`, `https://dl.duosecurity.com`, and `https://duo.com`.

This component is part of the solution [Install - DUOAuthForWinLogon - Datto](/docs/82a6fa27-1893-46a2-b179-420fb9cc1caa).

## Implementation

1. Download the component [Install - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-duoauthforwinlogon.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/import.webp)  
4. After importing the component to Datto RMM, always add it to the `PVAL` group.  
    - Steps to add the component to the `PVAL` group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/add-to-group.webp)  
    iii. Select the group as `PVAL`.  
    ![Image 3](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/image1.webp)

:::important For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).
:::

:::tip   

Before the first rollout:

- Run the component on one test device, and confirm that you can sign in with Duo. A silent installation does not verify the keys, and incorrect keys can block Windows logons.
- Check on the test device that the options you selected, such as `FAILOPEN` and `RDPONLY`, took effect.
- Run it in a maintenance window. Installing Duo may require a restart, and the component does not suppress one.
:::

## Duo Keys

The component reads the three Duo values from one of two places:

| Value | Component Variable | Site Variable |
| ----- | ------------------ | ------------- |
| Integration key | `IKEY` | `DuoIKEY` |
| Secret key | `SKEY` | `DuoSKEY` |
| API hostname | `DUOHOST` | `DuoHOST` |

- **Component variables** are used when any of the three has a value. Fill in all three together.
- **Site variables** are used when all three component variables are blank. Use them when each site has its own Duo application.
- The three values are never mixed. If one is missing, Duo is not installed, and the job fails with a message that names the missing value.
- The job output does not show which place the values came from.

To use site variables:

1. Open the site, and go to `Settings` > `Variables`.  
2. Click on `Add Variable`, and create `DuoIKEY`, `DuoSKEY`, and `DuoHOST` with the values of the Duo application. Leave `Masked` cleared.  
3. Edit the component, and select the three variables under its global and site variables. If they are not selected, Datto RMM may not send them to the device.

## Sample Run

The site variables are set, so the three component variables are blank:

![Image 4](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/sample-run.webp)

## Examples

### Scenario 1: Install Duo with the keys from the site variables

Leave `IKEY`, `SKEY`, and `DUOHOST` blank, select a value for `FAILOPEN`, and leave the other variables at their defaults.

Expected output:

- Duo is installed, and users are asked for Duo at the next logon.
- The component reports that the latest version was installed successfully.

Quick Job settings:

![Scenario 1 - Install Duo with the keys from the site variables](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-1.webp)

### Scenario 2: Install Duo with the keys from the component variables

Enter `IKEY`, `SKEY`, and `DUOHOST` in the job, and select a value for `FAILOPEN`. The site variables are ignored.

Expected output:

- The result is the same as in Scenario 1.

Quick Job settings:

![Scenario 2 - Install Duo with the keys from the component variables](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-2.webp)

### Scenario 3: Require Duo for RDP logons only

Use the same values as in Scenario 1, and run with user parameter `RDPONLY = RDP only`.

Expected output:

- The setting is passed to the Duo installer. Duo is meant to be required for remote logons only.

Quick Job settings:

![Scenario 3 - Require Duo for RDP logons only](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-3.webp)

### Scenario 4: The latest version is already installed

Expected output:

- The component makes no change, and the exit code is `0`.
- The settings of the existing installation are not changed, even if you enter other values.

### Scenario 5: A Duo value is missing

Expected output:

- Duo is not installed, and the exit code is `1`.

### Scenario 6: The installation fails

Expected output:

- The reason is written to both StdOut and StdErr, and the exit code is `1`.
- The reason is saved on the device for the [Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa).

## Datto Variables

For the installer options, `Not Set` or an empty value means that the option is not passed to the Duo installer. Duo then uses its own default.

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| IKEY | String | *(Empty)* | Integration key of the Duo RDP application. If `IKEY`, `SKEY`, and `DUOHOST` are all empty, the `DuoIKEY` Site Variable is used. |
| SKEY | String | *(Empty)* | Secret key of the Duo RDP application, unencrypted. If `IKEY`, `SKEY`, and `DUOHOST` are all empty, the `DuoSKEY` Site Variable is used. |
| DUOHOST | String | *(Empty)* | Duo API hostname, for example `api-XXXXXXXX.duosecurity.com`. If `IKEY`, `SKEY`, and `DUOHOST` are all empty, the `DuoHOST` Site Variable is used. |
| AUTOPUSH | Selection | `Not Set` | Sends a push request automatically at logon. `Enabled` turns it on, `Disabled` turns it off. |
| FAILOPEN | Selection | `Not Set` | What happens when the Duo service is unreachable. `Fail Open - allow access` or `Fail Closed - block access`. Always select a value. |
| RDPONLY | Selection | `Not Set` | `RDP only` requires Duo for remote logons only. `Console and RDP` requires it for both. |
| SMARTCARD | Selection | `Not Set` | Allows smart card logon as an alternative to Duo. `Enabled` turns it on, `Disabled` turns it off. |
| WRAPSMARTCARD | Selection | `Not Set` | Requires Duo after smart card logon. Applies only when `SMARTCARD` is enabled. `Enabled` turns it on, `Disabled` turns it off. |
| ENABLEOFFLINE | Selection | `Not Set` | Offline access, subject to the Duo Admin Panel settings. `Enabled` turns it on, `Disabled` turns it off. |
| USERNAMEFORMAT | Selection | `Not Set` | Username format sent to Duo. `sAMAccountName`, `NTLM domain\username`, or `userPrincipalName`. |
| PROXYHOST | String | *(Empty)* | Hostname or IP address of an HTTP proxy for Duo traffic. |
| PROXYPORT | String | *(Empty)* | Port of the HTTP proxy. Whole number. |
| LOGFILE_MAXCOUNT | String | *(Empty)* | Number of rotated Duo log files to keep. Whole number. |
| LOGFILE_MAXSIZEMB | String | *(Empty)* | Maximum size of a rotated Duo log file in MB. Whole number. |
| UAC_PROTECTMODE | Selection | `Not Set` | `Respect existing logon control`, `UAC elevation only`, or `Logon and UAC elevation`. `UAC elevation only` turns off Duo at logon. |
| UAC_OFFLINE | Selection | `Not Set` | Offline access for UAC elevation. `Enabled` turns it on, `Disabled` turns it off. |
| UAC_OFFLINE_ENROLL | Selection | `Not Set` | Offline enrollment during UAC elevation. `Enabled` turns it on, `Disabled` turns it off. |
| ENABLECERTPINNING | Selection | `Not Set` | Certificate pinning. `Enabled` turns it on, `Disabled` turns it off. |

## Site Variables

| Variable Name | Value| masked |
| ------------- | ---- | ------|
| `DuoIKEY` |   | `True` |
| `DuoSKEY` |   | `True` |
| `DuoHOST` |   | `True` |

:::note  The secret key can be visible to people who can view the job or the site settings. Limit who has access to them.  :::

:::important   
The Duo default for `FAILOPEN` differs between versions, and an update can change the current setting. Fail closed blocks logons when Duo cannot be reached. Fail open can let a user bypass Duo by disconnecting the network.   
:::

## Output

- Activity Log. Example output of a first installation:

- Exit codes:
  - `0`: Duo was installed or updated, or was already current.
  - `1`: A step failed.

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-log.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-error.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-stderr.txt`: the reason for the last failure. A successful run removes it.

- The secret key is masked in the job output and in the log files.

## Attachments

- [Install - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-duoauthforwinlogon.cpt)

## Changelog

### 2026-12-30

- Initial version of the document