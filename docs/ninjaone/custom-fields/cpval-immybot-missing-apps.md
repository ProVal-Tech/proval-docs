---
id: 'f8aef85d-ddc9-43a0-9c76-44b32b46caa3'
slug: /f8aef85d-ddc9-43a0-9c76-44b32b46caa3
title: 'cPVAL ImmyBot Missing Apps'
title_meta: 'cPVAL ImmyBot Missing Apps'
keywords: ['immybot', 'required-apps', 'missing-apps', 'autofix']
description: 'Lists the required apps missing on the device that ImmyBot Required Apps - Autofix installs next.'
tags: ['custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Lists the required apps missing on the device that [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) installs next, one `App name => ImmyBot name` line per app. [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) writes it at every hourly check, and the autofix reads it.

- A line that ends with `=> Svc` is an app checked by its Windows service, for example `ThreatLockerService => ThreatLocker => Svc`.
- An app whose last install failed less than 24 hours ago isn't listed until those 24 hours have passed.
- The field is cleared when no required app is missing.

:::note

- The field is script-managed and read only for technicians.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Missing Apps | cpvalImmyBotMissingApps | `^Atakama => Atakama` | `Device` | Multi-line | No | |  | No | `ImmyBot Required Apps` (Windows Device role) |

## Dependencies

- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-missing-apps.toml)

## Sample Screenshot

![cPVAL ImmyBot Missing Apps](../../../static/img/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3/image1.webp)

## Changelog

### 2026-12-30

- Added the format of apps checked by their Windows service.

### 2026-12-01

- Initial version of the document
