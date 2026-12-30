---
id: '4de1767b-4bee-41b9-8185-90136f782fa1'
slug: /4de1767b-4bee-41b9-8185-90136f782fa1
title: 'DHCP Scope(s) < 5 IP Addresses Available'
title_meta: 'DHCP Scope(s) < 5 IP Addresses Available'
keywords: ['dhcp', 'scope', 'ip-address', 'failover', 'monitor', 'alert']
description: 'Raises an alert when an active DHCP scope has 5 or fewer free IP addresses.'
tags: ['Datto', 'Monitoring']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This component monitor runs on a Windows DHCP server and checks all active scopes. It raises an alert when a scope has 5 or fewer free IP addresses, and lists the affected scopes in the alert.

If the server is active in a DHCP failover relationship, the failover reserve is subtracted from the free IP count.

## Dependencies

- A Windows server with the DHCP Server role.
- The `DhcpServer` PowerShell module.
- The monitor must run as SYSTEM.

## Implementation

1. Download the component [DHCP Scope(s) \< 5 IP Addresses Available](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/dhcp-scopes-less-than-5-ip-addresses-available.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/import.webp)  

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

This component runs from a monitoring policy, not as a job. To set it up, follow these steps:

1. Go to `Policies` > `Monitoring`, and click on `Create Policy`.  
  ![Image 4](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/monitoring.webp)  
2. Enter the name `xPVAL - DHCP Scope(s) < 5 IP Addresses Available` and a description.  
3. Select the scope. Use `Site` for one site, or `Global` for several sites. Leave the type as `Monitoring`.  
4. In the `Monitors` section, click on `Add Monitor`.  
  ![Image 5](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/add-policy-name.webp)  
5. Under `Monitor Type`, click on `Select`.  
  ![Image 6](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/add-monitor.webp)  
6. In the list, click on `Select` next to `Component`.  
  ![Image 7](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/select-monitor-type.webp)  
7. In the `Alert` section, click on `Select a Component Monitor`, and select `DHCP Scope(s) < 5 IP Addresses Available`.  
  ![Image 8](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/select-component.webp)  
8. Configure the alert:  
    - Set how often the monitor runs, in minutes.  
    - Select the priority of the alert.  
    - Select when the alert resolves automatically.  
9. In the `Response` section, turn on an email or another response if you need one. This section is optional.  
10. Click on `Add Monitor` to return to the policy.  
  ![Image 9](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/select-component-and-alerting.webp)  
11. In the `Targets` section, click on `Add Target`, and select `DHCP Server`.  
12. Make sure the policy is `Enabled`, and click on `Save and deploy now`.  
  ![Image 10](../../../static/img/docs/4de1767b-4bee-41b9-8185-90136f782fa1/save-monitor.webp)

The interval, priority, and auto-resolve time in the images are examples.

## Datto Variables

This component has no variables. The threshold is set to 5 in the script.

## Output

The alert appears under `Global` > `Alerts`. The monitor shows one of the following statuses:

| Status | Meaning | Alert |
| ------ | ------- | ----- |
| `OK - Free IPs are greater than 5` | No low scopes were found. | No |
| `Low IPs detected.` | One or more active scopes have 5 or fewer free IP addresses. | Yes |

## Attachments

- [DHCP Scope(s) Less then 5 IP Addresses Available](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/dhcp-scopes-less-than-5-ip-addresses-available.cpt)

## Changelog

### 2026-12-30

- Initial version of the document