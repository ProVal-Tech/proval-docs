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
2. In Datto RMM, click `Import`.  
3. Select the file you downloaded.  
  ![Image 1](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/import.webp)  
4. Add the component to the `PVAL` group. Always do this step.  
    i. Click the drop-down arrow next to the component.  
    ii. Click `Add to Group`.  
    ![Image 2](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/add-to-group.webp)  
    iii. Select `PVAL`, and click `Add`.  
    ![Image 3](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/PVAL.webp)

:::important For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).
:::

## Duo Keys

Duo needs three values. You can enter them in one of two places:

| Value | In the job (component variable) | In the site settings (site variable) |
| ----- | ------------------------------- | ------------------------------------ |
| Integration key | `IKEY` | `DuoIKEY` |
| Secret key | `SKEY` | `DuoSKEY` |
| API hostname | `DUOHOST` | `DuoAPIHost` |

**Which values are used?**

- If you enter any value in the job, the component uses the job values. Fill in all three.
- If all three are empty in the job, the component uses the site values.
- The component never mixes job values and site values.
- If a value is missing, Duo is not installed. The job fails and shows which value is missing.

**How to set the site values**

1. Open the site, and go to `Settings` > `Variables`.  
2. Click `Add Variable`, and add `DuoIKEY`, `DuoSKEY`, and `DuoAPIHost`. Do not select `Masked`.  
3. Edit the component, and select these three site variables. If you skip this step, the component may not receive the values.

## Sample Run

In this example, the site values are set. The three key fields in the job are empty:

![Image 4](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/sample-run.webp)

## Examples

### Scenario 1: Install Duo with the site values

Leave `IKEY`, `SKEY`, and `DUOHOST` empty. Select a value for `FAILOPEN`.

Expected output:

- Duo is installed.
- Users are asked for Duo the next time they sign in.

Quick Job settings:

![Scenario 1 - Install Duo with the site values](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-1.webp)

### Scenario 2: Install Duo with the job values

Enter `IKEY`, `SKEY`, and `DUOHOST` in the job. Select a value for `FAILOPEN`. The site values are not used.

Expected output:

- The same as in Scenario 1.

Quick Job settings:

![Scenario 2 - Install Duo with the job values](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-2.webp)

### Scenario 3: Ask for Duo only on remote (RDP) sign-in

Use the same settings as in Scenario 1, and set `RDPONLY` to `RDP only`.

Expected output:

- Duo should ask only when someone connects by RDP. Check this on a test computer.

Quick Job settings:

![Scenario 3 - Ask for Duo only on remote sign-in](../../../static/img/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1/scenario-3.webp)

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

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `IKEY` | String | *(Empty)* | Integration key from the Duo Admin Panel. Leave all three key fields empty to use the site values. |
| `SKEY` | String | *(Empty)* | Secret key from the Duo Admin Panel. Do not encrypt it. Leave all three key fields empty to use the site values. |
| `DUOHOST` | String | *(Empty)* | API hostname from the Duo Admin Panel, for example `api-XXXXXXXX.duosecurity.com`. Leave all three key fields empty to use the site values. |
| `AUTOPUSH` | Selection | `Not Set` | `Enabled`: Duo sends a request to the phone automatically. `Disabled`: the user chooses how to approve. |
| `FAILOPEN` | Selection | `Not Set` | What happens if the computer cannot reach Duo. `Fail Open - allow access`: users can sign in without Duo. `Fail Closed - block access`: users cannot sign in. Always select one. |
| `RDPONLY` | Selection | `Not Set` | `RDP only`: Duo asks only on remote sign-in. `Console and RDP`: Duo asks on every sign-in. |
| `SMARTCARD` | Selection | `Not Set` | `Enabled`: users can sign in with a smart card instead of Duo. |
| `WRAPSMARTCARD` | Selection | `Not Set` | `Enabled`: users must also approve Duo after they use a smart card. Works only when `SMARTCARD` is `Enabled`. |
| `ENABLEOFFLINE` | Selection | `Not Set` | `Enabled`: users can use Duo without internet. You must also allow this in the Duo Admin Panel. |
| `USERNAMEFORMAT` | Selection | `Not Set` | How the username is sent to Duo. `sAMAccountName` is `user`. `NTLM domain\username` is `DOMAIN\user`. `userPrincipalName` is `user@domain.com`. |
| `PROXYHOST` | String | *(Empty)* | Name or IP address of your proxy server, if you use one. |
| `PROXYPORT` | String | *(Empty)* | Port number of your proxy server. |
| `LOGFILE_MAXCOUNT` | String | *(Empty)* | How many old Duo log files to keep. |
| `LOGFILE_MAXSIZEMB` | String | *(Empty)* | Largest size of a Duo log file, in MB. |
| `UAC_PROTECTMODE` | Selection | `Not Set` | When Duo asks for administrator (UAC) prompts. `Respect existing logon control`: UAC prompts are not protected. `UAC elevation only`: Duo asks only on UAC prompts, **not at sign-in**. `Logon and UAC elevation`: Duo asks for both. |
| `UAC_OFFLINE` | Selection | `Not Set` | `Enabled`: Duo works on UAC prompts without internet. |
| `UAC_OFFLINE_ENROLL` | Selection | `Not Set` | `Enabled`: users can set up offline access during a UAC prompt. |
| `ENABLECERTPINNING` | Selection | `Not Set` | `Enabled`: the computer accepts only the known Duo certificates. This makes the connection to Duo safer. |

## Site Variables

Use these when each site has its own Duo keys. The component uses them only when `IKEY`, `SKEY`, and `DUOHOST` are all empty in the job.

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| DuoIKEY | String | *(Empty)* | Integration key for this site. |
| DuoSKEY | String | *(Empty)* | Secret key for this site. Do not encrypt it. |
| DuoAPIHost | String | *(Empty)* | API hostname for this site. |

`Important` **Secret key:** people who can open the job or the site settings may be able to see the secret key. Give access only to people who need it.

`Important` **`FAILOPEN`:** the Duo default is not the same in every version, and an update can change your current setting. Always select a value.

- With `Fail Closed`, users cannot sign in while Duo cannot be reached, unless they have offline access.
- With `Fail Open`, someone can skip Duo by disconnecting the network.

## Output

- Activity Log.

- Log files on the computer:
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-log.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-error.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-stderr.txt`: the reason for the last failure. It is deleted after a successful run.

## Attachments

- [Install - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-duoauthforwinlogon.cpt)

## Changelog

### 2026-12-24

- Initial version of the document