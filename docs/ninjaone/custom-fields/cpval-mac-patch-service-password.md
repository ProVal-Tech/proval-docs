---
id: '4833f48a-5cc6-420c-b913-9aae5c647cf1'
slug: /4833f48a-5cc6-420c-b913-9aae5c647cf1
title: 'cPVAL Mac Patch Service Password'
title_meta: 'cPVAL Mac Patch Service Password'
keywords: ['macos', 'patching', 'ninjapatch', 'service account', 'password', 'secure custom field']
description: 'Stores the password of the hidden ninjapatch service account used to authorize macOS updates and upgrades on Apple silicon.'
tags: ['macos', 'patching', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Stores the password of the hidden `ninjapatch` service account. [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) generates the password and writes it here once the account, Secure Token and Volume Owner checks pass. [Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820) reads it on Apple silicon devices to authorize macOS updates and upgrades. Do not edit it by hand: if the value changes, rerun the create script to bring the account and the field back in sync.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL Mac Patch Service Password | cpvalMacPatchServicePassword | --- | `Device` | Secure | No | -- | -- | `True` | Mac Hidden Local Credentials |

## Dependencies

* [Script: Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077)
* [Script: Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820)
* [Solution: Mac Update NinjaOne](/docs/9cf26fb9-6742-4b28-b851-f5e2f658cfcc)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-mac-patch-service-password.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1/patch-service.webp)

## Changelog

### 2026-12-07

- Initial version of the document