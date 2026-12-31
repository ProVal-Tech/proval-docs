---
id: '39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a'
slug: /39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a
title: 'cPVAL Domain Admin Username'
title_meta: 'cPVAL Domain Admin Username'
keywords: ['domain', 'unjoin', 'credentials', 'username', 'active-directory', 'entra']
description: 'Domain account that the Local Machine - Domain - Remove automation uses to remove a computer from its Active Directory domain.'
tags: ['active-directory', 'custom-fields', 'domain', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Stores the domain account that the [Local Machine - Domain - Remove](/docs/1e5fb8ca-bf85-447d-8add-f583af6b64d6) automation uses to remove a computer from its Active Directory domain. Set it together with [cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674), which holds the account's password.

Enter the account as `DOMAIN\user` or `user@domain.com`. If you enter only a user name, the automation adds the computer's current domain in front.

Set the field on the organization to use one account for every computer of a client. A value set on a location or device is used instead of the organization's value.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Domain Admin Username | cpvalDomainAdminUsername | `CONTOSO\admin` | `Organization`, `Location`, `Device` | `Text` | `False` | - | - | `Yes` | Domain Removal |

## Dependencies

* [Custom Field: cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674)
* [Automation: Local Machine - Domain - Remove](/docs/1e5fb8ca-bf85-447d-8add-f583af6b64d6)
* [Solution: Domain to Entra ID and Intune Migration](/docs/7264fd6b-4957-473f-9d3e-75471c0fce73)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-domain-admin-username.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a/image1.webp)

## Changelog

### 2026-12-30

- Initial version of the document
