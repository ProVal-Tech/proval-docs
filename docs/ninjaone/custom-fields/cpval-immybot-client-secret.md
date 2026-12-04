---
id: '0725caf9-f327-41a0-82cd-8f0eca37fe07'
slug: /0725caf9-f327-41a0-82cd-8f0eca37fe07
title: 'cPVAL ImmyBot Client Secret'
title_meta: 'cPVAL ImmyBot Client Secret'
keywords: ['immybot', 'immybot-api', 'entra-id', 'client-secret', 'app-registration', 'credentials']
description: 'Stores the client secret of the app registration that ImmyBot Required Apps - Autofix uses to sign in to the ImmyBot API.'
tags: ['custom-fields', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Summary

Stores the client secret **Value** of the Microsoft Entra ID app registration that ImmyBot knows as an admin user. [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) reads it at runtime to sign in to the ImmyBot API, and never writes it to disk or to its output. Step 1 of [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) explains how to create the secret.

:::note

- Set it at the system level only. Every device that runs the autofix uses it.
- The secret expires on the date chosen when it was created. Before then, create a new secret in the app registration, update this field, and delete the old secret.
- The value is stored encrypted and only automations can read it.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Client Secret | cpvalImmyBotClientSecret | *Client secret value* | `System` | Secure | No | |  | Yes | `ImmyBot Required Apps` (System) |

## Dependencies

- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
- [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
- [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-client-secret.toml)

## Sample Screenshot

![cPVAL ImmyBot Client Secret](../../../static/img/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07/image1.webp)

## Changelog

### 2026-12-01

- Initial version of the document
