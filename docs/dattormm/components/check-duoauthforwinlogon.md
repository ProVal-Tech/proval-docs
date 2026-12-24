---
id: 'e835197f-1319-4f93-859d-672b5be27402'
slug: /e835197f-1319-4f93-859d-672b5be27402
title: 'Check - DuoAuthForWinLogon'
title_meta: 'Check - DuoAuthForWinLogon'
keywords: ['duo', 'mfa', 'windows-logon', 'version-check', 'udf']
description: 'Checks whether Duo Authentication for Windows Logon is installed and current, and saves the result to a user-defined field.'
tags: ['Datto', 'Security', 'Software']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Overview

This component checks whether Duo Authentication for Windows Logon is installed and up to date. It writes the result to the job output and to a user-defined field (UDF) that you choose.

Run it as a scheduled job as often as you need the field to be refreshed. On a device without Duo, it reports `NOT PRESENT`. It never installs, updates, or removes Duo.

## Dependencies

- PowerShell 5.1 on a Windows device.
- The component must run as SYSTEM. Writing to the UDF requires administrative privileges.
- Access to `https://dl.duosecurity.com`, which provides the latest version number.
- A free UDF. The component overwrites the current value of the field you choose.

This component is part of the solution [Install - DUOAuthForWinLogon - Datto](/docs/82a6fa27-1893-46a2-b179-420fb9cc1caa).

## Implementation

1. Download the component [Check - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/check-duoauthforwinlogon.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/import.webp)  
4. After importing the component to Datto RMM, always add it to the `PVAL` group.  
    - Steps to add the component to the `PVAL` group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/add-to-group.webp)  
    iii. Select the group as `PVAL`.  
    ![Image 3](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

Run the component on a device, and set `usrUDF` to the number of the UDF:

![Image 4](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/sample-run.webp)

## Examples

### Scenario 1: Check Duo without saving the result

Run with all variables left at their defaults.

Expected output:

- The job output shows one status word, for example `UPTO DATE`.
- No UDF is updated. StdErr says that `usrUDF` is not set.

Quick Job settings:

![Scenario 1 - Check Duo without saving the result](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/scenario-1.webp)

### Scenario 2: Check Duo and save the result to UDF 12

Run with user parameter `usrUDF = 12`.

Expected output:

- The job output shows the same status word as in Scenario 1.
- UDF 12 of the device shows the same word after the Datto RMM agent uploads it.

Quick Job settings:

![Scenario 2 - Save the result to UDF 12](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/scenario-2.webp)

### Scenario 3: The UDF number is not valid

Run with user parameter `usrUDF = 301`.

Expected output:

- The job output still shows the correct status word.
- No UDF is updated, StdErr gives the reason, and the exit code is `1`.

Quick Job settings:

![Scenario 3 - UDF number that is not valid](../../../static/img/docs/e835197f-1319-4f93-859d-672b5be27402/scenario-3.webp)

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `usrUDF` | String | Blank | Number of the UDF to write to, `1` to `300`. When it is blank, the result is only written to the job output. |

## Output

- Activity Log: one status word. Example output on a device without Duo:

  ```text
  NOT PRESENT
  ```

| Status | Meaning | Exit Code |
| ------ | ------- | --------- |
| `UPTO DATE` | Duo is installed and current. | `0` |
| `OUTDATED` | Duo is installed, but it is older than the latest version. | `1` |
| `NOT PRESENT` | Duo is not installed. | `1` |
| `UNKNOWN` | Duo is installed, but the latest version could not be read. | `0` |
| `ERROR` | The check failed. The reason is in StdErr. | `1` |

- An invalid `usrUDF`, or a UDF that cannot be written, also returns exit code `1`.
- This component does not create log files on the device.

## Attachments

- [Check - DuoAuthForWinLogon](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/check-duoauthforwinlogon.cpt)

## Changelog

### 2026-12-24

- Initial version of the document