---
id: 'b38c25a2-bdc7-46a7-a89c-7b530ee208c8'
slug: /b38c25a2-bdc7-46a7-a89c-7b530ee208c8
title: 'cPVAL Token Admin Password'
title_meta: 'cPVAL Token Admin Password'
keywords: ['macos', 'patching', 'secure token', 'admin', 'password', 'secure custom field']
description: 'Stores the password of the account in cPVAL Token Admin User, used to authorize creating the ninjapatch service account and granting its Secure Token.'
tags: ['macos', 'patching', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Stores the password of the account entered in `cPVAL Token Admin User`. [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) checks this password and uses it to authorize creating the `ninjapatch` account, resetting its password and granting it a Secure Token. The password is used exactly as entered, so a wrong or expired password makes the script fail. Keep it filled in if you may need to rerun the create script later.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Token Admin Password | cpvalTokenAdminPassword | `••••••••` (the token admin's current password) |`Device`, `Organization `, `Location`, `System` | Secure | No | -- | -- | `True` | Mac Hidden Local Credentials

## Dependencies

* [Custom Field: cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7)
* [Script: Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077)
* [Solution: Mac Update NinjaOne](/docs/9cf26fb9-6742-4b28-b851-f5e2f658cfcc)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-token-admin-password.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8/admin-password.webp)

## Changelog

### 2026-12-07

- Initial version of the document