---
id: '05c3e728-fb98-42ad-882f-b760ac555e20'
slug: /05c3e728-fb98-42ad-882f-b760ac555e20
title: 'cPVAL ImmyBot Instance'
title_meta: 'cPVAL ImmyBot Instance'
keywords: ['immybot', 'immybot-api', 'instance', 'subdomain', 'credentials']
description: 'Stores the ImmyBot instance subdomain that ImmyBot Required Apps - Autofix sends its ImmyBot API requests to.'
tags: ['custom-fields', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Summary

Stores the subdomain of your ImmyBot instance, the part of its address before `.immy.bot`, for example `contoso` for `https://contoso.immy.bot`. A full address such as `https://contoso.immy.bot` works too. [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) reads it at runtime and sends its ImmyBot API requests to that instance.

:::note

- Set it at the system level only. Every device that runs the autofix uses it.
- The value is stored encrypted and only automations can read it.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Instance | cpvalImmyBotInstance | `contoso` | `System` | Secure | No | |  | Yes | `ImmyBot Required Apps` (System) |

## Dependencies

- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
- [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
- [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-instance.toml)

## Sample Screenshot

![cPVAL ImmyBot Instance](../../../static/img/docs/05c3e728-fb98-42ad-882f-b760ac555e20/image1.webp)

## Changelog

### 2026-12-01

- Initial version of the document
