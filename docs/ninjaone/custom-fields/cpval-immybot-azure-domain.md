---
id: '1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d'
slug: /1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d
title: 'cPVAL ImmyBot Azure Domain'
title_meta: 'cPVAL ImmyBot Azure Domain'
keywords: ['immybot', 'immybot-api', 'entra-id', 'azure', 'tenant', 'credentials']
description: 'Stores the Microsoft Entra ID domain or tenant ID of the app registration that ImmyBot Required Apps - Autofix uses to sign in to the ImmyBot API.'
tags: ['custom-fields', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Summary

Stores the Microsoft Entra ID domain, for example `contoso.com`, or the **Directory (tenant) ID** of the tenant that holds the ImmyBot API app registration. [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) reads it at runtime to sign in to the ImmyBot API. Step 1 of [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) explains how to create the app registration.

:::note

- Set it at the system level only. Every device that runs the autofix uses it.
- The value is stored encrypted and only automations can read it.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Azure Domain | cpvalImmyBotAzureDomain | `contoso.com` | `System` | Secure | No | |  | Yes | `ImmyBot Required Apps` (System) |

## Dependencies

- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
- [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
- [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-azure-domain.toml)

## Sample Screenshot

![cPVAL ImmyBot Azure Domain](../../../static/img/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d/image1.webp)

## Changelog

### 2026-12-01

- Initial version of the document
