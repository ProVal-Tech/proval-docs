---
id: '5b64ba90-9bb7-437e-ae34-ba35ee4f07fa'
slug: /5b64ba90-9bb7-437e-ae34-ba35ee4f07fa
title: 'Monitor - DuoAuthInstallFailure'
title_meta: 'Monitor - DuoAuthInstallFailure'
keywords: ['duo', 'mfa', 'windows-logon', 'monitor', 'alert']
description: 'Raises an alert when the last installation of Duo Authentication for Windows Logon failed.'
tags: ['Datto', 'Monitoring', 'Security']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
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

    ![Image 1](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/import.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

This component runs from a monitoring policy, not as a job. To set it up, follow these steps:

1. Go to `Policies` > `Monitoring`, and create a policy.  
2. Enter the name `Monitor - DuoAuthInstallFailure` and a description.  
3. Select the scope. Use `Site` for one site, or `Global` for several sites. Leave the type as `Monitoring`.  

    ![Image 4](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/create-policy.webp)  

4. In the `Monitors` section, click on `Add Monitor`.  
5. Under `Monitor Type`, click on `Select`.  

    ![Image 5](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/add-monitor.webp)  

6. In the list, click on `Select` next to `Component`. 

    ![Image 6](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/select-component.webp) 
     
7. In the `Alert` section, select the component monitor `Monitor - DuoAuthInstallFailure`, and then configure the alert:  
    - Set how often the monitor runs, in minutes.  
    - Select the priority of the alert.  
    - Select when the alert resolves automatically, so that it closes after a successful installation.  

      ![Image 7](../../../static/img/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa/sample-run.webp)  

8. In the `Response` section, turn on an email or another response if you need one. This section is optional.  
9. Click on `Add Monitor` to return to the policy.  
10. In the `Targets` section, click on `Add Target`, and select the devices where [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) runs.  
11. Click on `Save and Deploy Now`.

The interval, priority, and auto-resolve time in the image are examples.

## Examples

### Scenario 1: The last installation failed

Expected output:

- The status is `FAILED`, followed by the time and the reason.
- Datto RMM raises an alert with the priority set in the monitor. The full message is in the diagnostic section of the alert.

### Scenario 2: The next installation succeeds

Expected output:

- The status returns to `OK`.
- The alert closes after the auto-resolve time.

### Scenario 3: The installation has not run

Expected output:

- The status is `NOT RUN`, and no alert is raised.

## Output

- When an installation fails, the alert appears under `Global` > `Alerts`. The alert message shows the status and the reason.
- StdErr is not expected.
- The monitor output contains one of the following statuses:

| Status | Meaning | Alert |
| ------ | ------- | ----- |
| `OK` | The installation folder exists, and no failure is recorded. | No |
| `NOT RUN` | The installation folder does not exist. The installation has not run on this device. | No |
| `FAILED` | The last installation failed. | Yes |
| `ERROR` | The monitor could not complete the check. | Yes |

- Files the monitor reads on the device:
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-stderr.txt`
  - `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-error.txt`

- The monitor does not detect:
  - Duo that is missing because the installation never ran, or because it was removed later. Use [Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402) for that.
  - Duo that is installed with missing or incorrect keys.
  - An installation job that did not start or that timed out.

## Attachments

- [Monitor - DuoAuthInstallFailure](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/monitor-duoauthinstallfailure.cpt)

## Changelog

### 2026-12-24

- Initial version of the document