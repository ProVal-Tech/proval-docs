---
id: '9743642b-7c25-4678-87da-8f1e18d1a674'
slug: /9743642b-7c25-4678-87da-8f1e18d1a674
title: 'cPVAL Domain Admin Password'
title_meta: 'cPVAL Domain Admin Password'
keywords: ['domain', 'unjoin', 'credentials', 'password', 'active-directory', 'entra']
description: 'Password of the domain account that the Local Machine - Domain - Remove automation uses to remove a computer from its Active Directory domain.'
tags: ['active-directory', 'custom-fields', 'domain', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Stores the password of the account in [cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a). The [Local Machine - Domain - Remove](/docs/1e5fb8ca-bf85-447d-8add-f583af6b64d6) automation uses both fields to remove a computer from its Active Directory domain. 

Set the password at the same level as the username, so that the two always belong to the same account. A value set on a location or device is used instead of the organization's value.

:::warning  
Automations that run on a computer can read this field. Use an account that's only allowed to remove computers from the domain, and clear the field when you've finished removing computers.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Domain Admin Password | cpvalDomainAdminPassword | `********` | `Organization`, `Location`, `Device` | `Secure` | `False` | - | - | `Yes` | Domain Removal |

## Dependencies

* [Custom Field: cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a)
* [Automation: Local Machine - Domain - Remove](/docs/1e5fb8ca-bf85-447d-8add-f583af6b64d6)
* [Solution: Domain to Entra ID and Intune Migration](/docs/7264fd6b-4957-473f-9d3e-75471c0fce73)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-domain-admin-password.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/9743642b-7c25-4678-87da-8f1e18d1a674/image1.webp)

## Changelog

### 2026-12-30

- Initial version of the document
