---
id: '5b64ba90-9bb7-437e-ae34-ba35ee4f07fa'
slug: /5b64ba90-9bb7-437e-ae34-ba35ee4f07fa
title: 'Monitor - DuoAuthInstallFailure'
title_meta: 'Monitor - DuoAuthInstallFailure'
keywords: ['duo', 'mfa', 'windows-logon', 'monitor', 'alert']
description: 'Raises an alert when the last installation of Duo Authentication for Windows Logon failed.'
tags: ['datto', 'alerting', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-29
---

## Overview

This component monitor raises an alert when the last run of [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) failed, and shows the reason in the alert.

Add it to a monitoring policy and choose the interval there. On a device where the installation has not run, it shows `NOT RUN` and does not raise an alert.

## Dependencies

- [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1). The monitor reads the failure files that this component saves on the device.
- PowerShell 5.1 on a Windows device. The monitor must run as SYSTEM.

This component is part of the solution [Install - DUOAuthForWinLogon - Datto](/docs/82a6fa27-1893-46a2-b179-420fb9cc1caa).

## Implementation

1. Download the component [Monitor - DuoAuthInstallFailure](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/monitor-duoauthinstallfailure.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

This component runs from a monitoring policy, not as a job. To set it up, follow these steps:

1. Go to `Policies` > `Monitoring`, and click on `Create Policy`.  
  ![Image 2](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/monitoring.webp)  
2. Enter the name `xPVAL DuoAuthInstallFailure` and a description.  
3. Select the scope. Use `Site` for one site, or `Global` for several sites. Leave the type as `Monitoring`.  
4. In the `Monitors` section, click on `Add Monitor`.  
  ![Image 3](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/add-policy-name.webp)  
5. Under `Monitor Type`, click on `Select`.  
  ![Image 4](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/add-monitor.webp)  
6. In the list, click on `Select` next to `Component`.  
  ![Image 5](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/select-monitor-type.webp)  
7. In the `Alert` section, click on `Select a Component Monitor`, and select `Monitor - DuoAuthInstallFailure`.  
  ![Image 6](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/select-component.webp)  
8. Configure the alert:  
    - `Execute the Component Monitor every (minutes)`: how often the monitor runs.  
    - `Raise an alert of priority`: the priority of the alert.  
    - `Auto resolve the alert if it is no longer applicable`: when the alert closes after a successful installation.  
9. In the `Response` section, turn on an email, a webhook, or a ticket if you need one. This section is optional. `Create a ticket` is available only when Alert Mapping Sync is enabled on the PSA integration.  
10. Click on `Add Monitor` to return to the policy.  
  ![Image 7](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/select-component-and-alerting.webp)  
11. In the `Targets` section, click on `Add Target`, and select the devices where [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) runs, for example `All Windows Desktops` and `All Windows Servers`.  
12. Under `Enabled`, select `Enabled`, and then click on `Save and deploy now`.  
  ![Image 8](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/save-monitor.webp)

The interval, priority, auto-resolve time, and targets in the images are examples.

## Examples

### Scenario 1: The last installation failed

Expected output:

- The status is `FAILED`, followed by the time and the reason. This includes a job that failed because a Duo key was missing.
- Datto RMM raises an alert with the priority set in the monitor. The full message is in the diagnostic section of the alert.

### Scenario 2: The next installation succeeds

Expected output:

- The status returns to `OK`.
- The alert closes after the auto-resolve time.

### Scenario 3: The installation has not run

Expected output:

- The status is `NOT RUN`, and no alert is raised.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| *(None)* | - | - | This component has no variables. The interval, priority, and auto-resolve time are set in the monitoring policy. |

## Output

- When an installation fails, the alert appears under `Global` > `Alerts`. The alert message shows the status and the reason.
- StdErr is not expected.
- The monitor output contains one of the following statuses:

| Status | Meaning | Exit Code | Alert |
| ------ | ------- | --------- | ----- |
| `OK` | The installation folder exists, and no failure is recorded. | `0` | No |
| `NOT RUN` | The installation folder does not exist. The installation has not run on this device. | `0` | No |
| `FAILED` | The last installation failed. | `1` | Yes |
| `ERROR` | The monitor could not complete the check. | `1` | Yes |

- The status is limited to 250 characters. The full reason is in the diagnostic section.

- Files the monitor reads on the device:
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-stderr.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-error.txt`

- The monitor does not detect:
  - Duo that is missing because the installation never ran, or because it was removed later. To find these devices, check the list of installed software of the device in Datto RMM.
  - Duo that is installed with incorrect keys, or with keys that were removed later.
  - An installation job that did not start or that timed out.

## Attachments

- [Monitor - DuoAuthInstallFailure](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/monitor-duoauthinstallfailure.cpt)

## Changelog

### 2026-12-29

- Added the Datto Variables section
- Clarified which Duo key problems raise an alert
- Removed the reference to the check component

### 2026-12-24

- Initial version of the document