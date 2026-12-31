---
id: '945a4b34-c808-4387-b024-0b3a752df91a'
slug: /945a4b34-c808-4387-b024-0b3a752df91a
title: 'cPVAL ImmyBot Required Apps Device'
title_meta: 'cPVAL ImmyBot Required Apps Device'
keywords: ['immybot', 'required-apps', 'rules', 'device', 'override', 'exclude']
description: 'Adds, removes or replaces required app rules for a single Windows device in the ImmyBot Required Apps solution.'
tags: ['custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Changes the required apps of the [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) solution for a single Windows device. It holds one rule per line, in the same format as [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887), except that `Wks/Svr/Win` can be left out:

```text
App or service name (regex) => ImmyBot software or task name
App or service name (regex) => ImmyBot software or task name => Wks/Svr/Win
```

- Each line adds a rule, or replaces the rule with the same app or service name from the levels above.
- Add `=> Svc` to check a Windows service instead of an installed program, for example `ThreatLockerService => ThreatLocker => Svc`.
- A line ending in `=> Remove` removes the rule with the same app or service name from the levels above. Only that name has to match.
- A first line of `override` discards every rule of the levels above for this device. `override` alone means the device has no required apps.

:::note

- It's the last level applied, so its rules always win.
- An operating system that's given still applies. A `Svr` rule is ignored on a workstation, and a `Wks` rule on a server.
- Use it to try a rule on a single test device before adding it for a client.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Required Apps Device | cpvalImmyBotRequiredAppsDevice | `Notepad\+\+ => Notepad++ => Remove` | `Device` | Multi-line | No | |  | Yes | `ImmyBot Required Apps` (Windows Device role) |

## Dependencies

- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Custom Field: cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887)
- [Custom Field: cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21)
- [Custom Field: cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-required-apps-device.toml)

## Sample Screenshot

![cPVAL ImmyBot Required Apps Device](../../../static/img/docs/945a4b34-c808-4387-b024-0b3a752df91a/image1.webp)

## Changelog

### 2026-12-30

- Made the operating system optional.
- Added service rules, which end with `=> Svc`.

### 2026-12-01

- Initial version of the document
