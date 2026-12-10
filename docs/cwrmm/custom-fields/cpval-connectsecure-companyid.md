---
id: '10e6eda8-2f54-4827-a045-b33b8b90772d'
slug: /10e6eda8-2f54-4827-a045-b33b8b90772d
title: 'cPVAL_ConnectSecure_CompanyID'
title_meta: 'cPVAL_ConnectSecure_CompanyID'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'custom-fields']
description: 'Stores the ConnectSecure Company ID that uniquely identifies the company in the ConnectSecure portal.'
tags: ['vulnerability', 'security', 'deployment', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Stores the ConnectSecure Company ID that uniquely identifies the company in the ConnectSecure portal.

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_CompanyID | Stores the ConnectSecure Company ID that uniquely identifies the company in the ConnectSecure portal. | Company | Text Box | Stores the ConnectSecure Company ID that uniquely identifies the company in the ConnectSecure portal. | - | `Yes` |

The task passes this value to the ConnectSecure installer as the `-c` switch.

> For instructions on locating this value in the ConnectSecure portal, refer to the [ConnectSecure installation guide](https://cybercns.atlassian.net/wiki/spaces/CVB/pages/2103410891/How+To+Install+ConnectSecure+Agent#Instructions).

## Dependencies

- [Task: Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/10e6eda8-2f54-4827-a045-b33b8b90772d/image.webp)

## Changelog

### 2026-12-04

- Initial version of the document
