---
id: '75eabc6f-98d2-4044-abf6-0fdf4e4b8cd5'
slug: /75eabc6f-98d2-4044-abf6-0fdf4e4b8cd5
title: 'Uninstall Umbrella Roaming Client'
title_meta: 'Uninstall Umbrella Roaming Client'
keywords: ['umbrella', 'roaming-client', 'opendns', 'cisco', 'uninstall', 'remove']
description: 'Silently uninstalls the standalone Cisco Umbrella Roaming Client (OpenDNS) from Windows devices and confirms that it is gone.'
tags: ['application', 'security', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-22
---

## Overview

Silently uninstalls the standalone Cisco Umbrella Roaming Client (OpenDNS) from Windows devices, then checks that it is gone. It never restarts the device. If a restart is needed to finish the removal, the job output says so. On devices without the Umbrella Roaming Client, the component finishes successfully and does not uninstall anything.

`Note` This component does not remove the Umbrella module of Cisco Secure Client or Cisco AnyConnect.

## Dependencies

- Windows PowerShell 5.1.
- No Datto variables, internet access, or additional modules are required.

## Implementation

1. Download the component [Uninstall Umbrella Roaming Client](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-umbrella-roaming-client.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/75eabc6f-98d2-4044-abf6-0fdf4e4b8cd5/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/75eabc6f-98d2-4044-abf6-0fdf4e4b8cd5/sample-run.webp)

## Examples

### Scenario 1: Standard Deployment

Run on a device that has the Umbrella Roaming Client.

Expected output:

- The Umbrella Roaming Client is uninstalled without any prompts.
- StdOut ends with `Success: The Umbrella Roaming Client was removed from <computer name>.`

### Scenario 2: Restart Needed

Run on a device where Windows needs a restart to finish the uninstall.

Expected output:

- The Umbrella Roaming Client is uninstalled. The device is not restarted.
- StdOut ends with `Success: The Umbrella Roaming Client was removed from <computer name>. Restart the device to complete the removal.`

### Scenario 3: Umbrella Roaming Client Not Installed

Run on a device that does not have the Umbrella Roaming Client.

Expected output:

- Nothing is uninstalled.
- StdOut ends with `Success: The Umbrella Roaming Client is not installed on <computer name>. Nothing was changed.`

## Datto Variables

This component has no variables.

## Output

- StdOut  
- StdErr  
  - If the Umbrella Roaming Client is still installed after the run, the job is marked as failed. StdErr shows an error that starts with `Failure:` and gives the folder of the uninstall log.

- Uninstall log on the device, created only when an uninstall is attempted:
  - `C:\ProgramData\_Automation\Script\Uninstall-UmbrellaRoamingClient\Uninstall-UmbrellaRoamingClient-<yyyyMMdd-HHmmss>.log`

## Attachments

- [Uninstall Umbrella Roaming Client](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-umbrella-roaming-client.cpt)

## Changelog

### 2026-12-22

- Initial version of the document
