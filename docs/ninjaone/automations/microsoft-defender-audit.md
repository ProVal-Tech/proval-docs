---
id: 'dc7c73ed-0457-4914-b72c-17246ed86684'
slug: /dc7c73ed-0457-4914-b72c-17246ed86684
title: 'Microsoft Defender Audit - Ninja'
title_meta: 'Microsoft Defender Audit - Ninja'
keywords: ['microsoft', 'defender', 'antivirus', 'endpoint', 'audit']
description: 'Collects the Microsoft Defender product, versions, onboarding and service status of a Windows device.'
tags: ['auditing', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Overview

This automation checks Microsoft Defender on a Windows device. It collects the product, versions, onboarding status, last scans and service status.

It saves the main details to the [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46) custom field. All details are shown in the activity log. It does not change any Defender settings.

:::Important  
Run it daily on Windows workstations and servers. It shows as failed if the custom field cannot be updated.  
:::

## Sample Run

![Sample Run](../../../static/img/docs/dc7c73ed-0457-4914-b72c-17246ed86684/sample-run.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46) | Device | WYSIWYG | Stores the audit result as a table. |

## Dependencies

* [Custom Field: cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46)
* [Audit Report: Microsoft Defender Audit Report](/docs/7e64fd93-e983-467f-9c52-93d442035773)
* [Solution: Microsoft Defender Audit - Ninja](/docs/8bc6652b-71b3-41d3-8c49-7389b13df5fa)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/microsoft-defender-audit.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL MS Defender Audit](/docs/af087ab4-6617-4649-a4f8-f572f37d4c46)

## Changelog

### 2027-01-01

- Initial version of the document