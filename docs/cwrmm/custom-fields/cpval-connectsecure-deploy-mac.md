---
id: '23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a'
slug: /23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a
title: 'cPVAL_ConnectSecure_Deploy_Mac'
title_meta: 'cPVAL_ConnectSecure_Deploy_Mac'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'macos']
description: 'This custom field is created to allow the ConnectSecure Deployment on the MAC agents as well.'
tags: ['vulnerability', 'security', 'deployment', 'macos', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

This custom field is created to allow the ConnectSecure Deployment on the MAC agents as well.

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_Deploy_Mac | This custom field is created to allow the ConnectSecure Deployment on the MAC agents as well. | Company | Flag | Enable ConnectSecure Deployment on MAC. | `No` | `Yes` |

Set this flag to `Yes` on a company to include its macOS endpoints in the [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) group. The flag works independently of [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d), which controls Windows endpoints only:

| cPVAL_ConnectSecure_Deployment | cPVAL_ConnectSecure_Deploy_Mac | Endpoints deployed |
| ------------------------------ | ------------------------------ | ------------------ |
| Any Windows option | `Yes` | The selected Windows endpoints and all macOS endpoints |
| Any Windows option | `No` | The selected Windows endpoints only |
| `Disabled` | `Yes` | macOS endpoints only |
| `Disabled` | `No` | None |

The site and endpoint exclusion flags, [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7) and [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365), apply to macOS endpoints as well.

## Dependencies

- [Group: ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a/image.webp)

## Changelog

### 2026-12-04

- Initial version of the document
