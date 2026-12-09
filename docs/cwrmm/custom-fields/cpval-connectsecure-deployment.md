---
id: '41217fff-ae20-40e1-8c35-f0dc86aa740d'
slug: /41217fff-ae20-40e1-8c35-f0dc86aa740d
title: 'cPVAL_ConnectSecure_Deployment'
title_meta: 'cPVAL_ConnectSecure_Deployment'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'custom-fields']
description: 'Select the Windows endpoints of the company on which the ConnectSecure agent should be deployed automatically.'
tags: ['vulnerability', 'security', 'deployment', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Select the Windows endpoints of the company on which the ConnectSecure agent should be deployed automatically.

## Details

| Name | Description | Level | Type | Option Type | Options | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | ----------- | ------- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_Deployment | Select the Windows endpoints of the company on which the ConnectSecure agent should be deployed automatically. | Company | Dropdown | String | `Disabled`, `Windows Workstations and Servers`, `Windows Workstations Only`, `Windows Servers Only` | Select the Windows endpoints on which the ConnectSecure agent should be deployed.<br />`Windows Workstations and Servers` : Deploys on all Windows workstations and servers of the company.<br />`Windows Workstations` : Deploys on Windows workstations only.<br />`Windows Servers` : Deploys on Windows servers only.<br />`Disabled` : Disables the deployment. | `Disabled` | `Yes` |

## Dependencies

- [Group: ConnectSecure Agent Deployment [Windows]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d/image-1.webp)

## Changelog

### 2026-12-04

- Initial version of the document
