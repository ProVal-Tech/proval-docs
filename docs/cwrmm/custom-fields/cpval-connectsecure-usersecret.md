---
id: 'a304515d-0f73-480b-ac0e-27385600a862'
slug: /a304515d-0f73-480b-ac0e-27385600a862
title: 'cPVAL_ConnectSecure_UserSecret'
title_meta: 'cPVAL_ConnectSecure_UserSecret'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'custom-fields']
description: 'Stores the ConnectSecure User Secret required to authenticate and register the agent with the ConnectSecure portal.'
tags: ['vulnerability', 'security', 'deployment', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Stores the ConnectSecure User Secret required to authenticate and register the agent with the ConnectSecure portal.

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_UserSecret | Stores the ConnectSecure User Secret required to authenticate and register the agent with the ConnectSecure portal. | Company | Text Box | Stores the ConnectSecure User Secret required to authenticate and register the agent with the ConnectSecure portal. | - | `Yes` |

The task passes this value to the ConnectSecure installer as the `-j` switch.

> For instructions on locating this value in the ConnectSecure portal, refer to the [ConnectSecure installation guide](https://cybercns.atlassian.net/wiki/spaces/CVB/pages/2103410891/How+To+Install+ConnectSecure+Agent#Instructions).

**Note:** ConnectWise RMM has no encrypted or secure custom field type, so this value is stored as plain text and is visible to any user whose application role can view custom field values. Limit the `Custom Fields Values > View` permission accordingly.

## Dependencies

- [Task: Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/a304515d-0f73-480b-ac0e-27385600a862/image.webp)

## Changelog

### 2026-12-04

- Initial version of the document
