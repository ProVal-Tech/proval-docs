---
id: '74ba1c2f-b743-4d15-8e01-6e9ee764b22b'
slug: /74ba1c2f-b743-4d15-8e01-6e9ee764b22b
title: 'Uninstall Quick Assist'
title_meta: 'Uninstall Quick Assist'
keywords: ['quick-assist', 'uninstall', 'remove', 'remote-access', 'microsoft-store']
description: 'Removes Microsoft Quick Assist from Windows devices, including the Microsoft Store app for all users and the older built-in Windows feature.'
tags: ['uninstallation', 'application', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-10
---

## Overview

Removes Microsoft Quick Assist from Windows devices. It removes the Microsoft Store app for all users, stops new user profiles from getting it, and removes the older built-in Windows feature. Any open Quick Assist window is closed first.

Run it once per device. On devices without Quick Assist, the component finishes successfully and changes nothing.

Users can install Quick Assist again from the Microsoft Store or with winget. To stop it from running after a reinstall, also run [Quick Assist AppLocker Block](/docs/70bdcac2-05ae-4d42-86d3-03ab8a3cf7d8). The two components can run in either order.

## Dependencies

- Windows 10 or Windows 11.
- No Datto variables, internet access, or additional modules are required.

## Implementation

1. Download the component [Uninstall Quick Assist](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-quick-assist.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/74ba1c2f-b743-4d15-8e01-6e9ee764b22b/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/74ba1c2f-b743-4d15-8e01-6e9ee764b22b/image1.webp)

## Examples

### Scenario 1: Standard Deployment

Run on a device that has the Microsoft Store version of Quick Assist.

Expected output:

- Quick Assist is removed for every user on the device. New user profiles do not get it.
- StdOut ends with `Success: Quick Assist was removed from <computer name>.`

### Scenario 2: Older Built-In Version Installed

Run on a device that still has the older built-in Quick Assist feature.

Expected output:

- The built-in feature is removed. This can take several minutes.
- If Windows needs a restart to finish, StdOut ends with `Success: Quick Assist was removed from <computer name>. Restart the device to complete the removal.`

### Scenario 3: Quick Assist Not Installed

Run on a device that does not have Quick Assist.

Expected output:

- Nothing is changed on the device.
- StdOut ends with `Success: Quick Assist was not found on <computer name>. Nothing was removed.`

## Datto Variables

This component has no variables.

## Output

- StdOut  
- StdErr  
  - If any part of Quick Assist is still installed after the run, the job is marked as failed. StdErr shows a line that starts with `Failure:` and lists what is still present.

## Attachments

- [Uninstall Quick Assist](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/uninstall-quick-assist.cpt)

## Changelog

### 2026-12-10

- Initial version of the document
