---
id: 'e9711d73-37dd-4de7-afd8-8b7a3b647a0f'
slug: /e9711d73-37dd-4de7-afd8-8b7a3b647a0f
title: 'Generate DJoin File [Domain Controller]'
title_meta: 'Generate DJoin File [Domain Controller]'
keywords: ['domain-join', 'active-directory', 'offline-domain-join', 'djoin', 'domain-controller', 'windows', 'datto-rmm']
description: 'Creates an offline domain join (djoin) provisioning file on a domain controller through a Datto RMM component.'
tags: ['domain', 'active-directory', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-11-30
---

## Overview

This component runs `djoin.exe /provision` on a domain controller to create an offline domain join (ODJ) file for the computer named in the `TargetName` variable. The computer account is created in the domain controller's domain, or reused if it already exists, and the file is saved on the domain controller at `C:\ProgramData\_Automation\Script\New-DJoinFile\<TargetName>-OfflineJoin.txt`.

Run it on demand, once for each computer that needs an offline join, and only against a domain controller. On a computer that is not a domain controller, the component logs an error and creates no file. Use it when a computer must be joined without line-of-sight to a domain controller, for example during imaging or for remote devices.

:::note
Run this component against a **domain controller**, not against the computer being joined. The file stays on the domain controller. Copy it to the target computer and apply it with the [Join Domain [Online/Offline]](/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67) component, then restart the target computer.

The `/REUSE` switch is used, so if a computer account with the same name already exists in Active Directory, it is reused and its password is reset.

The file contains the computer account password. Delete it from the domain controller and the target computer once the join is complete.
:::

## Dependencies

[Generate DJoin File [Domain Controller]](/docs/d1313948-cbd2-420e-b5af-f633b894edeb)

## Implementation

1. Download the component [Generate DJoin File [Domain Controller]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/generate-new-djoinfile.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/e9711d73-37dd-4de7-afd8-8b7a3b647a0f/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`. 

    ![Image 2](../../../static/img/docs/e9711d73-37dd-4de7-afd8-8b7a3b647a0f/add-group.webp)

    iii. Select the group as `PVAL` 

    ![Image 3](../../../static/img/docs/e9711d73-37dd-4de7-afd8-8b7a3b647a0f/djoin-file-add.webp)

For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

**Running the component:**

1. Run the component against a domain controller with `TargetName` set to the computer name of the machine to be joined.
2. Collect the file from the domain controller at `C:\ProgramData\_Automation\Script\New-DJoinFile\<TargetName>-OfflineJoin.txt`. The path is also printed in the Activity Log.
3. Copy the file to the target computer, or attach it to the [Join Domain [Online/Offline]](/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67) component.
4. Run the Join Domain [Online/Offline] component on the target computer with `DJoinFilePath` set to the file, then restart the target computer.

## Sample Run

![Image 4](../../../static/img/docs/e9711d73-37dd-4de7-afd8-8b7a3b647a0f/sample-run.webp)

## Examples

### Scenario 1: Standard Deployment

Run against a domain controller with user parameter `TargetName = Dev-Win10-2`.

Expected output:

- A computer account named `Dev-Win10-2` is created in the domain controller's domain, or reused if it already exists.
- The file `C:\ProgramData\_Automation\Script\New-DJoinFile\Dev-Win10-2-OfflineJoin.txt` is created on the domain controller.
- The Activity Log shows the agnostic script's log, the path of the created file, and the next step to join the target computer.

### Scenario 2: Invalid or Missing `TargetName`

Run with `TargetName` left blank, or set to a value that is not a valid computer name (for example `Dev-Workstation-Win11`, which is longer than 15 characters).

Expected output:

- No computer account or file is created.
- The component fails with a message explaining that `TargetName` is required or not a valid computer name.

### Scenario 3: Not a Domain Controller

Run against a computer that is not a domain controller.

Expected output:

- No computer account or file is created.
- The component fails with an error stating that the script must be run on a domain controller.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `TargetName` | `String` | Blank | Name of the target machine to provision the offline domain join file for. Used as the djoin /machine argument and for naming the returned file (`<TargetName>-OfflineJoin.txt`). |

## Output

- Activity Log
- Offline join file on the domain controller:

  - `C:\ProgramData\_Automation\Script\New-DJoinFile\<TargetName>-OfflineJoin.txt`

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\New-DJoinFile\New-DJoinFile-log.txt`
  - `C:\ProgramData\_Automation\Script\New-DJoinFile\New-DJoinFile-error.txt`

## Attachments

- [Generate DJoin File [Domain Controller]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/generate-djoin-file-domain-controllers.cpt)

## Changelog

### 2026-11-30

- Initial version of the document