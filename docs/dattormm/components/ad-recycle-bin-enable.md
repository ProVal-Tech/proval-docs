---
id: '9b879902-8a94-4e89-9086-ef475ad3a71b'
slug: /9b879902-8a94-4e89-9086-ef475ad3a71b
title: 'AD - Recycle Bin - Enable'
title_meta: 'AD - Recycle Bin - Enable'
keywords: ['active-directory', 'ad', 'recycle-bin', 'domain-controller', 'domain-naming-master', 'monitor', 'datto-rmm']
description: 'Datto RMM monitor component that checks whether the Active Directory Recycle Bin is enabled, optionally enables it, and raises an alert when it is not enabled.'
tags: ['active-directory', 'alerting', 'monitoring']
draft: false
unlisted: false
last_update:
  date: 2026-12-22
---

## Overview

This monitor component checks whether the Active Directory (AD) Recycle Bin is enabled, and raises an alert when it is not. When `EnableRecycleBin` is set to `true`, it also enables the Recycle Bin if the environment meets the minimum requirements.

Run it once every 24 hours on domain controllers. Devices that are not domain controllers report a healthy status and nothing is changed. Only the domain controller holding the Domain Naming Master role enables the feature or alerts that it is not enabled, so each forest raises one alert. Other domain controllers report a healthy status that names that server.

:::note
The AD Recycle Bin cannot be turned off once it is enabled. Objects deleted before it is enabled can no longer be recovered through AD afterwards. Restore any deleted objects that are still needed, and take a system state backup, before setting `EnableRecycleBin` to `true`. For more information, see [The AD Recycle Bin: Understanding, Implementing, Best Practices, and Troubleshooting](https://techcommunity.microsoft.com/t5/ask-the-directory-services-team/the-ad-recycle-bin-understanding-implementing-best-practices-and/ba-p/396944).  
:::

## Dependencies

No other component is required. The Recycle Bin can only be enabled when all of the following are true:

| Requirement | Minimum |
| ----------- | ------- |
| Operating system | Windows Server 2008 R2 (Small Business Server is not supported) |
| PowerShell | 3.0 |
| Domain functional level | Windows Server 2008 R2 |
| Forest functional level | Windows Server 2008 R2 |
| Active Directory Web Services (ADWS) | Installed. The component tries to start it if it is stopped. |

The Domain Naming Master must be managed in Datto RMM and targeted by the monitoring policy.

## Import

1. Download the component [AD - Recycle Bin - Enable](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-recycle-bin-enable.cpt) from the attachments.

2. After downloading the file, click on the `Import` button in the Datto RMM interface.

3. Select the component just downloaded and add it to the Datto RMM interface.

    ![Image 1](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/import.webp)

For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

To implement the `AD - Recycle Bin - Enable` monitor over a policy, follow these steps:

## Implementation

1. Under the `Policies > Monitoring` section, click on create policy.

    ![Image 2](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/create-policy.webp)

    - State the name of the policy `xPVAL AD Recycle Bin Check`.
    - Provide the description.
    - State the Scope of the policy.

    ![Image 3](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/policy1.webp)

    - Within the Monitors section, click on `Add Monitor`.

    ![Image 4](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/add-monitor.webp)

    - Under the `Monitor Type`, click on `Select` and then select the `Component` option.

    ![Image 5](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/component-add.webp)

    ### Add Alert

    - In order to configure your `component` via alerting, follow the below steps:
        - Click on `Select a Component Monitor` and then select the component `AD - Recycle Bin - Enable` from the search bar.
        - Set the `EnableRecycleBin` and `UDFNumber` values as per requirement. Leave `EnableRecycleBin` as `false` to check and alert only.
        - Set the interval to execute the component monitor to 24 hours.
        - Set the alert priority and turn on auto-resolution, so that the alert clears once the Recycle Bin is enabled.

    ![Image 6](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/monitor.webp)

    ### Response

    - No response component is required, because the monitor enables the Recycle Bin itself when `EnableRecycleBin` is `true`.
    - Turn on ticket creation or email if required.
    - Click Save.

2. Click on `Add Target` to provide the targeted machines. Target the domain controllers, and make sure that the Domain Naming Master of each forest is included.

    ![Image 7](../../../static/img/docs/9b879902-8a94-4e89-9086-ef475ad3a71b/add-target-and-save.webp)

3. Click on `Save and Deploy Now` to save the policy.

`Important` Deploy the policy again after any later change to the component.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `EnableRecycleBin` | `Boolean` | `false` | `false` checks and alerts only. `true` enables the AD Recycle Bin when the requirements are met. This cannot be undone. |
| `UDFNumber` | `String` | `0` | Number of the UDF (1-300) that receives the state. Enter the number only, for example `10`. `0` or blank means no UDF is written. |

## Output

- Alert Tab
- Monitor status and alert

  | State | Alert | Meaning |
  | ----- | ----- | ------- |
  | `Enabled` | No | The Recycle Bin is enabled. |
  | `Not Enabled` | Yes, on the Domain Naming Master only | The Recycle Bin is not enabled, or it is still off after an attempt to enable it. |
  | `Not Eligible` | Yes | The domain or forest functional level is below Windows Server 2008 R2. |
  | `Not Supported` | Yes | The operating system is older than Windows Server 2008 R2, or is Small Business Server. |
  | `OutDated` | Yes | The PowerShell version is older than 3.0. |
  | `ADWS Not Running` | Yes | ADWS is not installed or could not be started. |
  | `Failed To Enable` | Yes | The enable command returned an error, such as a permission issue. |
  | `Failed 3 Times` | Yes | The attempt limit was reached, so no new attempt was made. |
  | `Check Failed` | Yes | The state could not be determined because of an unexpected error. |

  Each alert includes the reason, the run log, and the PC name, last login, model, operating system, and serial number.

- UDF
  - Receives the state from the table above when `UDFNumber` is set.

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\ADRecycleBin\Monitor.log`

- Attempt counter on the device:
  - `C:\ProgramData\_Automation\Script\ADRecycleBin\Attempts.txt`
  - After `Failed 3 Times`, fix the cause and delete this file to allow new attempts.

## Attachments

- [AD - Recycle Bin - Enable](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-recycle-bin-enable.cpt)

## Changelog

### 2026-12-22

- Initial version of the document