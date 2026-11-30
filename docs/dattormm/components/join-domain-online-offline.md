---
id: 'dbe46d40-6a95-4dcc-b1be-bae215076a67'
slug: /dbe46d40-6a95-4dcc-b1be-bae215076a67
title: 'Join Domain [Online/Offline]'
title_meta: 'Join Domain [Online/Offline]'
keywords: ['domain-join', 'active-directory', 'online-domain-join', 'offline-domain-join', 'djoin', 'windows', 'datto-rmm']
description: 'Joins a Windows computer to an Active Directory domain using domain credentials or an offline domain join file through a Datto RMM component.'
tags: ['domain', 'active-directory', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-11-30
---

## Overview

This component joins a Windows computer to an Active Directory domain, either online with domain credentials or offline with a domain join (DJoin) file. The method is chosen automatically: if `DJoinFilePath` has a value, the offline method is used; otherwise the online method is used.

Run it on demand, once per computer. If the computer is already joined to a domain, the component logs an error and makes no changes. With the online method the computer restarts automatically after a successful join; with the offline method a restart is required afterwards to complete the join.

**Note:** `The online method requires network connectivity and DNS configuration that allow the computer to locate a domain controller. The offline method requires a valid offline domain join file on the target computer.`

## Dependencies

- [Agnostic script - Join Domain](/docs/fb3e4906-6520-4b5b-bc35-db7b79b45f7d)

- For the offline method, an offline domain join file generated using the [Generate DJoin File [Domain Controller]](/docs/d1313948-cbd2-420e-b5af-f633b894edeb)

## Implementation

1. Download the component [Join Domain [Online/Offline]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/join-domain-online-offline.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.

    ![Image 2](../../../static/img/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67/group.webp)  

    iii. Select the group as `PVAL`  

    ![Image 3](../../../static/img/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67/join-domain-add.webp)

For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

**Running the component:**

- **Online Domain Join:**
  - Provide `DomainName`, `DomainUser`, and `DomainPassword`.
  - Leave `DJoinFilePath` blank.
  - Make sure the target computer can reach a domain controller over the network and through DNS.
- **Offline Domain Join:**
  - Run the [Generate DJoin File [Domain Controller]](/docs/e9711d73-37dd-4de7-afd8-8b7a3b647a0f) component on a domain controller, with the target computer name as `TargetName`.
  - Collect the generated file from the domain controller at `C:\ProgramData\_Automation\Script\New-DJoinFile\<TargetName>-OfflineJoin.txt`.
  - Place the file on the target computer, or attach it to the component.
  - Run this component on the target computer with `DJoinFilePath` set to the file's full path, or to its file name only if the file is attached to the component.
  - Restart the target computer after a successful run to complete the join.
  - Delete the join file from the domain controller and the target computer afterwards, as it contains the computer account password.

## Sample Run

![Image 4](../../../static/img/docs/dbe46d40-6a95-4dcc-b1be-bae215076a67/sample-run.webp)

## Examples

### Scenario 1: Online Domain Join

Run with user parameters `DomainName = contoso.local`, `DomainUser = CONTOSO\JoinAdmin`, `DomainPassword = <password>`, and `DJoinFilePath` left blank.

Expected output:

- The computer is joined to `contoso.local` and restarts automatically.
- The Activity Log shows `Running Online Domain Join Procedure.` and `Joining <ComputerName> to the contoso.local Domain.`

### Scenario 2: Offline Domain Join

Run with user parameter `DJoinFilePath = C:\Temp\<ComputerName>-OfflineJoin.txt`, with the other variables left blank.

Expected output:

- The DJoin file is applied to the computer. The computer does not restart on its own; restart it to complete the join.
- The Activity Log shows `Running Offline Domain Join Procedure.` followed by the `djoin.exe` results.

### Scenario 3: Missing Values

Run with `DJoinFilePath` blank and any of `DomainName`, `DomainUser`, or `DomainPassword` left blank.

Expected output:

- No changes are made to the computer.
- The component fails with a message naming the missing variables.

### Scenario 4: Computer Already Joined

Run on a computer that is already a member of a domain.

Expected output:

- No changes are made to the computer.
- The component fails with an error stating that the computer is already part of a domain.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `DomainName` | `String` | Blank | FQDN of the domain to join. Required for the online join. Example: `contoso.local` |
| `DomainUser` | `String` | Blank | Domain account with permission to join computers to the domain. Required for the online join. Example: `CONTOSO\JoinAdmin`. If no domain is included (for example `JoinAdmin`), `DomainName` is added in front automatically. |
| `DomainPassword` | `String` | Blank | Password of `DomainUser`. Required for the online join. |
| `DJoinFilePath` | `String` | Blank | Path of the offline domain join `.txt` file. Required for the offline join; leave blank for the online join. Accepts a full path (example: `C:\Temp\PC01-OfflineJoin.txt`) or a file name only when the file is attached to the component. |

None of the variables are mandatory because each join method needs a different set of values. The component checks the values for the selected method and fails with a clear message if any are missing.

## Output

- Activity Log

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Join-Domain\Join-Domain-log.txt`
  - `C:\ProgramData\_Automation\Script\Join-Domain\Join-Domain-error.txt`

## Attachments

- [Join Domain - [Online-Offline]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/join-domain-online-offline.cpt)

## Changelog

### 2026-11-30

- Initial version of the document