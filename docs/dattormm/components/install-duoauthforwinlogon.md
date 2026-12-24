---
id: '28c27e50-70cd-4f4d-b2b8-856057bb24c1'
slug: /28c27e50-70cd-4f4d-b2b8-856057bb24c1
title: 'Install - DuoAuthForWinLogon'
title_meta: 'Install - DuoAuthForWinLogon'
keywords: ['duo', 'mfa', 'windows-logon', 'rdp', 'install']
description: 'Installs or updates Duo Authentication for Windows Logon on sites where it is enabled.'
tags: ['installation', 'datto', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Overview

This component installs Duo Authentication for Windows Logon, or updates it to the latest version. The site variable `DuoInstall` controls which sites it applies to.

Run it once to deploy Duo, and again whenever you want devices updated. On a site where `DuoInstall` is `Disable` or not set, it makes no change to Duo and exits successfully. On a device that already has the latest version, it reports that and stops.

## Dependencies

- Agnostic script: [Install-DuoAuthForWinLogon](/docs/810212d7-3608-4484-80fa-85dd23bc32ad)
- The site variable `DuoInstall`. See [Site Variable](#site-variable).
- A Duo RDP application, with its integration key, secret key, and API hostname.
- PowerShell 5.1 on a Windows device. The component must run as SYSTEM.
- Access to `https://contentrepo.net`, `https://dl.duosecurity.com`, and `https://duo.com`.

This component is part of the solution [Install - DUOAuthForWinLogon - Datto](/docs/82a6fa27-1893-46a2-b179-420fb9cc1caa).

## Implementation

1. Download the component [Install - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-duoauthforwinlogon.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/import.webp)  
4. After importing the component to Datto RMM, always add it to the `PVAL` group.  
    - Steps to add the component to the `PVAL` group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/add-to-group.webp)  
    iii. Select the group as `PVAL`.  
    ![Image 3](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/image1.webp)
5. Create the site variable `DuoInstall` on each site, and select it in the component. See [Site Variable](#site-variable).  

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

`Important` Before the first rollout:

- Run the component on one test device, and confirm that you can sign in with Duo. A silent installation does not verify the keys, and incorrect keys can block Windows logons.
- Check on the test device that the options you selected, such as `FAILOPEN` and `RDPONLY`, took effect.
- Run it in a maintenance window. Installing Duo may require a restart, and the component does not suppress one.

## Site Variable

| Variable Name | Level | Value | Description |
| ------------- | ----- | ----- | ----------- |
| `DuoInstall` | Site | `Enable` | Installs or updates Duo. |
| `DuoInstall` | Site | `Disable` | Does not install Duo. Duo is not removed if it is already installed. |
| Not created | | | Same as `Disable`. |

- Any other value is reported as a failure, and Duo is not installed.
- Select `DuoInstall` in the site variables of the component. If it is not selected, Datto RMM may not send the value, and the component skips the installation.
- Do not create `DuoInstall` as a component variable. It could override the value of the site.

## Sample Run

Run the component on a site where `DuoInstall` is `Enable`, and enter the Duo values:

![Image 4](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/sample-run.webp)

## Examples

### Scenario 1: Install Duo with the required values

Run on a site where `DuoInstall` is `Enable`. Enter `IKEY`, `SKEY`, and `DUOHOST`, select a value for `FAILOPEN`, and leave the other variables at their defaults.

Expected output:

- Duo is installed, and users are asked for Duo at the next logon.
- The component reports that the latest version was installed successfully.

Quick Job settings:

![Scenario 1 - Install Duo with the required values](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-1.webp)

### Scenario 2: Require Duo for RDP logons only

Use the same values as in Scenario 1, and run with user parameter `RDPONLY = RDP only`.

Expected output:

- The setting is passed to the Duo installer. Duo is meant to be required for remote logons only.

Quick Job settings:

![Scenario 2 - Require Duo for RDP logons only](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-2.webp)

### Scenario 3: Duo is disabled for the site

Run on a site where the site variable `DuoInstall` is `Disable`.

Expected output:

- Duo is not installed, and the exit code is `0`.
- The component reports that the installation was skipped.

```text
Skipped: The site variable 'DuoInstall' is set to Disable for this site. Duo was not installed.
```

### Scenario 4: The installation fails

Expected output:

- The reason is written to both StdOut and StdErr, and the exit code is `1`.
- The reason is saved on the device for the monitor [Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa).

```text
Failure: Failed to install "Duo Authentication for Windows Logon". Exit code: 1603
```

## Datto Variables

`Not Set` or a blank value means that the option is not passed to the Duo installer. Duo then uses its own default.

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `IKEY` | String | Blank | Required. Integration key of the Duo RDP application. |
| `SKEY` | String | Blank | Required. Secret key of the Duo RDP application. Use the unencrypted key from the Duo Admin Panel. |
| `DUOHOST` | String | Blank | Required. Duo API hostname, for example `api-XXXXXXXX.duosecurity.com`. |
| `AUTOPUSH` | Selection | `Not Set` | Sends a push request automatically at logon. `Enabled` turns it on, `Disabled` turns it off. |
| `FAILOPEN` | Selection | `Not Set` | What happens when the Duo service is unreachable. `Fail Open - allow access` or `Fail Closed - block access`. Always select a value. |
| `RDPONLY` | Selection | `Not Set` | `RDP only` requires Duo for remote logons only. `Console and RDP` requires it for both. |
| `SMARTCARD` | Selection | `Not Set` | Allows smart card logon as an alternative to Duo. `Enabled` turns it on, `Disabled` turns it off. |
| `WRAPSMARTCARD` | Selection | `Not Set` | Requires Duo after smart card logon. Applies only when `SMARTCARD` is enabled. `Enabled` turns it on, `Disabled` turns it off. |
| `ENABLEOFFLINE` | Selection | `Not Set` | Offline access, subject to the Duo Admin Panel settings. `Enabled` turns it on, `Disabled` turns it off. |
| `USERNAMEFORMAT` | Selection | `Not Set` | Username format sent to Duo. `sAMAccountName`, `NTLM domain\username`, or `userPrincipalName`. |
| `PROXYHOST` | String | Blank | Hostname or IP address of an HTTP proxy for Duo traffic. |
| `PROXYPORT` | String | Blank | Port of the HTTP proxy. Whole number. |
| `LOGFILE_MAXCOUNT` | String | Blank | Number of rotated Duo log files to keep. Whole number. |
| `LOGFILE_MAXSIZEMB` | String | Blank | Maximum size of a rotated Duo log file in MB. Whole number. |
| `UAC_PROTECTMODE` | Selection | `Not Set` | `Respect existing logon control`, `UAC elevation only`, or `Logon and UAC elevation`. `UAC elevation only` turns off Duo at logon. |
| `UAC_OFFLINE` | Selection | `Not Set` | Offline access for UAC elevation. `Enabled` turns it on, `Disabled` turns it off. |
| `UAC_OFFLINE_ENROLL` | Selection | `Not Set` | Offline enrollment during UAC elevation. `Enabled` turns it on, `Disabled` turns it off. |
| `ENABLECERTPINNING` | Selection | `Not Set` | Certificate pinning. `Enabled` turns it on, `Disabled` turns it off. |

`Important` The values of component variables, including `SKEY`, can be visible to people who can view the job. Limit who can run and view it.

`Important` The Duo default for `FAILOPEN` differs between versions, and an update can change the current setting. Fail closed blocks logons when Duo cannot be reached. Fail open can let a user bypass Duo by disconnecting the network.

## Output

- Activity Log

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-log.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-error.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-stderr.txt`: the reason for the last failure. A successful or skipped run removes it.

## Attachments

- [Install - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-duoauthforwinlogon.cpt)

## Changelog

### 2026-12-24

- Initial version of the document