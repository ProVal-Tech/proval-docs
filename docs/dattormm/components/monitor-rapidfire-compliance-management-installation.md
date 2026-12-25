---
id: '49061200-8d18-41ef-ab0e-143fe353b240'
slug: /49061200-8d18-41ef-ab0e-143fe353b240
title: 'Monitor - RapidFire Compliance Management Installation'
title_meta: 'Monitor - RapidFire Compliance Management Installation'
keywords: ['rapidfire', 'compliance', 'discovery-agent', 'monitor', 'alert']
description: 'Raises an alert when the last installation of the RapidFire Compliance Management Discovery Agent failed.'
tags: ['datto', 'alerting', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Overview

This component monitor raises an alert when the last run of [Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) failed, and shows the reason in the alert.

Add it to a monitoring policy and choose the interval there. On a device where the deployment has not run, it shows `NOT RUN` and does not raise an alert.

## Dependencies

- [Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52). The monitor reads the error log that this component saves on the device.
- PowerShell 5.1 on a Windows device. The monitor must run as SYSTEM.

This component is part of the solution [RapidFire Compliance Management - Datto](/docs/faa1f6d9-246a-4da6-afe3-69f4535b6807).

## Implementation

1. Download the component [Monitor - RapidFire Compliance Management Installation](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/monitor-rapidfire-compliance-management-installation.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/import.webp)

:::important
For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).
:::

## Sample Run

This component runs from a monitoring policy, not as a job. To set it up, follow these steps:

1. Go to `Policies` > `Monitoring`, and click on `Create Policy`.  
  ![Image 2](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/monitoring.webp)  
2. Enter the name `Monitor - RapidFire Compliance Management Installation` and a description.  
3. Select the scope. Use `Site` for one site, or `Global` for several sites. Leave the type as `Monitoring`.  
4. In the `Monitors` section, click on `Add Monitor`.  
  ![Image 3](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/add-policy-name.webp)  
5. Under `Monitor Type`, click on `Select`.  
  ![Image 4](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/add-monitor.webp)  
6. In the list, click on `Select` next to `Component`.  
  ![Image 5](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/select-monitor-type.webp)  
7. In the `Alert` section, click on `Select a Component Monitor`, and select `Monitor - RapidFire Compliance Management Installation`.  
  ![Image 6](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/select-component.webp)  
8. Configure the alert:  
    - `Execute the Component Monitor every (minutes)`: how often the monitor runs.  
    - `Raise an alert of priority`: the priority of the alert.  
    - `Auto resolve the alert if it is no longer applicable`: when the alert closes after a successful installation.  
9. In the `Response` section, turn on an email, a webhook, or a ticket if you need one. This section is optional. `Create a ticket` is available only when Alert Mapping Sync is enabled on the PSA integration.  
10. Click on `Add Monitor` to return to the policy.  
  ![Image 7](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/select-component-and-alerting.webp)  
11. In the `Targets` section, click on `Add Target`, and select the devices where [Deploy - RapidFire Compliance Management](/docs/7f73ac84-8e1d-4f1c-a09a-26367b519f52) runs, for example `All Windows Desktops` and `All Windows Servers`.  
12. Under `Enabled`, select `Enabled`, and then click on `Save and deploy now`.  
  ![Image 8](../../../static/img/docs/49061200-8d18-41ef-ab0e-143fe353b240/save-monitor.webp)

The interval, priority, auto-resolve time, and targets in the images are examples. The policy in the last image is still set to `Disabled`. Select `Enabled` to start monitoring.

## Examples

### Scenario 1: The last installation failed

Expected output:

- The status is `FAILED`, followed by the time, the computer name with its Datto RMM device ID, and the reason.
- Datto RMM raises an alert with the priority set in the monitor. The full error log is in the diagnostic section of the alert.

### Scenario 2: The next installation succeeds

Expected output:

- The status returns to `OK`.
- The alert closes after the auto-resolve time.

### Scenario 3: The installation is waiting

.NET Framework 4.8 is missing, or the device must be restarted before the agent can be installed.

Expected output:

- The status is `WAITING`, followed by the time and the reason. No alert is raised.

### Scenario 4: The installation has not run

Expected output:

- The status is `NOT RUN`, and no alert is raised.

## Datto Variables

This component has no variables.

## Output

- When an installation fails, the alert appears under `Global` > `Alerts`. The alert message shows the status and the reason.
- StdErr is not expected.
- The monitor output contains one of the following statuses:

| Status | Meaning | Exit Code | Alert |
| ------ | ------- | --------- | ----- |
| `OK` | The installation folder exists, and no failure is recorded. | `0` | No |
| `NOT RUN` | The installation folder does not exist. The installation has not run on this device. | `0` | No |
| `WAITING` | .NET Framework 4.8 is missing, or a restart is needed. | `0` | No |
| `FAILED` | The last installation or registration failed, or a variable is missing or incorrect. | `1` | Yes |
| `ERROR` | The monitor could not complete the check. | `1` | Yes |

- The status is limited to 250 characters. The full reason is in the diagnostic section.

- File the monitor reads on the device:
  - `C:\ProgramData\_Automation\Script\Deploy-RapidFire\Deploy-RapidFire-error.txt`

- The monitor does not detect:
  - An agent that is missing because the installation never ran, or because it was removed later.
  - A device where the deployment is disabled or excluded. The status is `OK` after the component has run there.
  - An installation job that did not start or that timed out.

## Attachments

- [Monitor - RapidFire Compliance Management Installation](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/monitor-rapidfire-compliance-management-installation.cpt)

## Changelog

### 2026-12-24

- Initial version of the document