---
id: 'dde68db3-66d9-4e58-99e9-39903ac5c0bd'
slug: /dde68db3-66d9-4e58-99e9-39903ac5c0bd
title: 'ConnectSecure Agent Deployment [Windows, MAC]'
title_meta: 'ConnectSecure Agent Deployment [Windows, MAC]'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'agent']
description: 'This group contains Windows and macOS machines that are opted in for ConnectSecure agent deployment but do not have the ConnectSecure agent installed.'
tags: ['vulnerability', 'security', 'deployment', 'dynamic-groups', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

This group contains Windows and macOS machines that are opted in for ConnectSecure agent deployment but do not have the ConnectSecure agent installed.

- A Windows machine is opted in when its company's [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) value covers the machine's endpoint type.
- A macOS machine is opted in when its company has [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) flagged.
- In both cases, neither the machine's site nor the machine itself may be excluded.

## Dependencies

- [Custom Field: cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d)
- [Custom Field: cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a)
- [Custom Field: cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7)
- [Custom Field: cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Group Setup Location

- **Group Path:** `ENDPOINTS` ➞ `Groups`  
- **Group Type:** `Dynamic Group`

## Group Summary

- **Group Name:** `ConnectSecure Agent Deployment [Windows, MAC]`  
- **Category:** `Custom`  
- **Description:** `This group contains Windows and macOS machines that are opted in for ConnectSecure agent deployment but do not have the ConnectSecure agent installed.`  

![Image](../../../static/img/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd/image.webp)

## Criteria

The group is defined by the following **criteria blocks**, joined by an **OR**. Each block uses **AND** logic between its conditions.

| Block | Criteria Name | Operator | Value(s) |
| ----- | ------------- | -------- | -------- |
| 1 | cPVAL_ConnectSecure_Deployment | Contains any of | `Windows Workstations and Servers`, `Windows Workstations Only` |
| 1 | cPVAL_ConnectSecure_Exclude_Site | Equal | `False` |
| 1 | cPVAL_ConnectSecure_Exclude_Comp | Equal | `False` |
| 1 | OS Type | Contains any of | `Windows` |
| 1 | Endpoint Type | Not Equal | `Server` |
| 1 | Installed Software Name | Does Not Contain any of | `ConnectSecure` |
| 1 | Installed Software Name | Does Not Contain any of | `CyberCNS` |
| 2 | cPVAL_ConnectSecure_Deployment | Contains any of | `Windows Workstations and Servers`, `Windows Servers Only` |
| 2 | cPVAL_ConnectSecure_Exclude_Site | Equal | `False` |
| 2 | cPVAL_ConnectSecure_Exclude_Comp | Equal | `False` |
| 2 | OS Type | Contains any of | `Windows` |
| 2 | Endpoint Type | Equal | `Server` |
| 2 | Installed Software Name | Does Not Contain any of | `ConnectSecure` |
| 2 | Installed Software Name | Does Not Contain any of | `CyberCNS` |
| 3 | cPVAL_ConnectSecure_Deploy_Mac | Equal | `True` |
| 3 | cPVAL_ConnectSecure_Exclude_Site | Equal | `False` |
| 3 | cPVAL_ConnectSecure_Exclude_Comp | Equal | `False` |
| 3 | OS Type | Equal | `Darwin` |
| 3 | Service Display Name | Does Not Contain any of | `cybercns` |
| 3 | Service Display Name | Does Not Contain any of | `CyberCNS` |

- **Block 1:** Targets Windows workstations whose company has [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) set to `Windows Workstations and Servers` or `Windows Workstations Only`, provided that deployment is not excluded at the site level ([cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7)) or the endpoint level ([cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365)), and the ConnectSecure agent is not installed.  
- **Block 2:** Targets Windows servers whose company has [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) set to `Windows Workstations and Servers` or `Windows Servers Only`, provided that deployment is not excluded at the site level or the endpoint level, and the ConnectSecure agent is not installed.  
- **Block 3:** Targets macOS machines whose company has [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) flagged, provided that deployment is not excluded at the site level or the endpoint level, and no ConnectSecure agent service is detected.  

**Logic:**  
A machine matches the group if it meets **ALL** criteria in **Block 1**, **OR** **ALL** criteria in **Block 2**, **OR** **ALL** criteria in **Block 3**.

**Resulting membership:**

| Company setting | Windows Workstations | Windows Servers | macOS |
| --------------- | -------------------- | --------------- | ----- |
| cPVAL_ConnectSecure_Deployment = `Windows Workstations and Servers` | Included | Included | Per Deploy_Mac flag |
| cPVAL_ConnectSecure_Deployment = `Windows Workstations Only` | Included | Not included | Per Deploy_Mac flag |
| cPVAL_ConnectSecure_Deployment = `Windows Servers Only` | Not included | Included | Per Deploy_Mac flag |
| cPVAL_ConnectSecure_Deployment = `Disabled` or not set | Not included | Not included | Per Deploy_Mac flag |
| cPVAL_ConnectSecure_Deploy_Mac = `Yes` | No effect | No effect | Included |
| cPVAL_ConnectSecure_Deploy_Mac = `No` | No effect | No effect | Not included |

A machine is still left out of the group when either exclusion flag is set to `Yes`, or when its ConnectSecure agent is detected.

**Notes:**

- Keep the **Default Value** of [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a), [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7), and [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365) set to `No`, so that every company, site, and endpoint carries a value for the criteria to evaluate. In the group criteria, a flag set to `Yes` is evaluated as `True` and a flag set to `No` as `False`.
- Both value lists for `cPVAL_ConnectSecure_Deployment` name every matching option, so the result is the same whether the operator compares whole values or partial text.
- **Windows detection:** the ConnectSecure v4 agent appears in installed software as `ConnectSecure Vulnerability Scan Agent`.
- **macOS detection:** the macOS agent installs to `/opt/CyberCNSAgent` rather than as an application, so Block 3 checks the services list instead of installed software. Confirm the name of the ConnectSecure launch daemon in the `Services` list of a macOS endpoint that already has the agent, and update the Block 3 values if it does not contain `cybercns`. If a macOS endpoint stays in the group after deployment, the task exits without reinstalling, because the script checks for `/opt/CyberCNSAgent/agent_id.txt` before installing.

**Block 1**
![Image](../../../static/img/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd/image-1.webp)

**Block 2**
![Image](../../../static/img/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd/image-2.webp)

**Block 3**
![Image](../../../static/img/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd/image-3.webp)

## Completed Group

![Image](../../../static/img/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd/image-4.webp)

## Changelog

### 2026-12-04

- Initial version of the document
