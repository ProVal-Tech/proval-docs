---
id: '2dea674c-1197-43e5-b119-f233b26d39b7'
slug: /2dea674c-1197-43e5-b119-f233b26d39b7
title: 'cPVAL Token Admin User'
title_meta: 'cPVAL Token Admin User'
keywords: ['macos', 'patching', 'secure token', 'admin', 'ninjapatch', 'secure custom field']
description: 'Stores the short name of an existing Secure Token-enabled local admin used to create the ninjapatch service account and grant it a Secure Token.'
tags: ['macos', 'patching', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Stores the short name of an existing local administrator that already has a Secure Token. [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) uses this account, together with `cPVAL Token Admin Password`, to create the `ninjapatch` service account, reset its password and grant it a Secure Token. The script also accepts the account's full name and resolves it to the short name. Check which accounts have a Secure Token with `fdesetup list` or `sysadminctl -secureTokenStatus <user>`.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Token Admin User | cpvalTokenAdminUser | `admin` | `Device`, `Organization `, `Location`, `System` | Secure | No | -- | -- | `True` | Mac Hidden Local Credentials |

## Dependencies

* [Custom Field: cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8)
* [Script: Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077)
* [Solution: Mac Update NinjaOne](/docs/9cf26fb9-6742-4b28-b851-f5e2f658cfcc)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-token-admin-user.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/2dea674c-1197-43e5-b119-f233b26d39b7/admin-token.webp)

## Changelog

### 2026-12-07

- Initial version of the document