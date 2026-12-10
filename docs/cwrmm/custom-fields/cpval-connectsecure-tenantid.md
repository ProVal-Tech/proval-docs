---
id: '29c1bcd3-62ba-4e94-b05e-8baca58554ed'
slug: /29c1bcd3-62ba-4e94-b05e-8baca58554ed
title: 'cPVAL_ConnectSecure_TenantID'
title_meta: 'cPVAL_ConnectSecure_TenantID'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'custom-fields']
description: 'Stores the top-level ConnectSecure Tenant ID for the ConnectSecure environment.'
tags: ['vulnerability', 'security', 'deployment', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Stores the top-level ConnectSecure Tenant ID for the ConnectSecure environment.

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_TenantID | Stores the top-level ConnectSecure Tenant ID for the ConnectSecure environment. | Company | Text Box | Stores the top-level ConnectSecure Tenant ID for the ConnectSecure environment. | - | `Yes` |

The task passes this value to the ConnectSecure installer as the `-e` switch.

> For instructions on locating this value in the ConnectSecure portal, refer to the [ConnectSecure installation guide](https://cybercns.atlassian.net/wiki/spaces/CVB/pages/2103410891/How+To+Install+ConnectSecure+Agent#Instructions).

## Dependencies

- [Task: Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed/image.webp)

## Changelog

### 2026-12-04

- Initial version of the document
