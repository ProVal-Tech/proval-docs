---
id: 'bccd0f42-12eb-432e-8cce-13c4ad8ab940'
slug: /bccd0f42-12eb-432e-8cce-13c4ad8ab940
title: 'Uninstall - DuoAuthForWinLogon'
title_meta: 'Uninstall - DuoAuthForWinLogon'
keywords: ['duo', 'mfa', 'windows-logon', 'uninstall']
description: 'Silently removes Duo Authentication for Windows Logon.'
tags: ['datto', 'security', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Overview

This component silently removes Duo Authentication for Windows Logon. After the removal, Windows logons and RDP connections on the device no longer require Duo.

Run it once, only on devices where Duo must be removed. On a device without Duo, it reports that Duo is not installed and exits successfully. It never restarts the device.

## Dependencies

- PowerShell 5.1 on a Windows device. The component must run as SYSTEM.

This component is part of the solution [Install - DUOAuthForWinLogon - Datto](/docs/82a6fa27-1893-46a2-b179-420fb9cc1caa).

## Implementation

1. Download the component [Uninstall - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-duoauthforwinlogon.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940/import.webp)  
4. After importing the component to Datto RMM, always add it to the `PVAL` group.  
    - Steps to add the component to the `PVAL` group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940/add-to-group.webp)  
    iii. Select the group as `PVAL`.  
    ![Image 3](../../../static/img/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

`Important` Set the site variable `DuoInstall` to `Disable`, or remove the device from the installation job, before you run this component. Otherwise [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) can install Duo again.

## Sample Run

Run the component on the device. It has no variables:

![Image 4](../../../static/img/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940/sample-run.webp)

## Examples

### Scenario 1: Remove Duo from a device

Run on a device where Duo is installed. The component has no variables.

Expected output:

- Duo is removed without prompts and without a restart.
- The component reports `Success`, and says when a reboot is needed to finish.

Quick Job settings:

![Scenario 1 - Remove Duo from a device](../../../static/img/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940/scenario-1.webp)

### Scenario 2: Another installation is in progress

Expected output:

- The component retries once a minute, up to 10 times.
- If the other installation is still running after that, the component reports `Failure`. Run it again later.

## Datto Variables

This component has no variables.

## Output

- Activity Log. Example output:

  ```text
  Success: Duo Authentication for Windows Logon was removed.
  ```

| Output Starts With | Meaning | Exit Code |
| ------------------ | ------- | --------- |
| `Success` | Duo was removed. | `0` |
| `Not found` | Duo is not installed. | `0` |
| `Failure` | Duo was not removed. The message contains the reason. | `1` |

- This component does not create log files on the device.
- It does not update the UDF. Run [Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402) afterward to change it to `NOT PRESENT`.

## Attachments

- [Uninstall - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-duoauthforwinlogon.cpt)

## Changelog

### 2026-12-24

- Initial version of the document