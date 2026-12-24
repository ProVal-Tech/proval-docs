---
id: '73762538-8fee-4594-add7-788c89711776'
slug: /73762538-8fee-4594-add7-788c89711776
title: 'Manage - Windows Installer Cache'
title_meta: 'Manage - Windows Installer Cache'
keywords: ['msi', 'cache', 'windows', 'installer']
description: 'The script executes the Manage-WindowsInstallerCache script to identify, quarantine, and remove orphaned Windows Installer cache files.'
tags: ['solution','datto', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-07-03
---

## Overview

The script performs a quarantine operation with force parameter to identify and isolate orphaned Windows Installer cache files, generates a manifest of the quarantined items, and then executes a deletion operation using the generated manifest. This staged approach provides a controlled and auditable remediation process while minimizing risk.

The implementation is designed for automated deployment, supports secure content delivery through code-signature validation, and helps reclaim disk space by safely removing orphaned Windows Installer cache files.

## Dependencies

- [Agnostic - Manage-WindowsInstallerCache](/docs/fb30b46a-ae2e-498f-b049-48f687fea928)

## Implementation

1. Download the component `Manage - Windows Installer Cache` from the attachments.

2. After downloading the attached file, click on the `Import` button
3. Select the component just downloaded and add it to the Datto RMM interface.  
![Image 1](../../../static/img/docs/73762538-8fee-4594-add7-788c89711776/IMPORT.webp)

## Sample Run

To execute the `Manage - Windows Installer Cache` over a specific machine, follow these steps:  

1. Select the machine you want to run the `Manage - Windows Installer Cache` on from the Datto RMM.  

2. Click on the `Quick Job` button.   
![Image 2](../../../static/img/docs/73762538-8fee-4594-add7-788c89711776/quick-job.webp)  

3. Search the component `Manage - Windows Installer Cache`  
 ![Image 3](../../../static/img/docs/73762538-8fee-4594-add7-788c89711776/find.webp)

4. Click on `Select` and then `Run`  
 ![Image 4](../../../static/img/docs/73762538-8fee-4594-add7-788c89711776/run-cache.webp)

 ## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `Force` | `Boolean` | `False` | Use force includes UNVERIFIED files in quarantine operations. Without this Force switch, UNVERIFIED files are only logged in the CSV/JSON output and never quarantined. |

## Output

- Activity log
- C:\ProgramData\_automation\script\Manage-WindowsInstallerCache-log.txt
- C:\ProgramData\_automation\script\Manage-WindowsInstallerCache-error.txt

## Attachments  

[Manage-WindowsInstallerCache](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/manage-windowsinstallercache.cpt)

## Changelog

### 2026-12-24

- Added ProVal's current code-signing certificate to the component's approved thumbprints.
- **Bug fix:** the component stopped with an `Invalid Signature` error because the certificate used to sign the downloaded `Manage-WindowsInstallerCache.ps1` script was not on its approved list.
- Re-signed the component script with the current certificate.
- Existing users must re-import the component to get this fix.

### 2026-07-03

- Updated powershell script to use the `Force` parameter.
- Added variable for `Force` parameter.

### 2026-06-15
 
- Initial version of the document
