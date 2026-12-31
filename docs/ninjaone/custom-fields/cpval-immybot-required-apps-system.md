---
id: '783d695e-453a-4b67-a163-e4698c72f887'
slug: /783d695e-453a-4b67-a163-e4698c72f887
title: 'cPVAL ImmyBot Required Apps System'
title_meta: 'cPVAL ImmyBot Required Apps System'
keywords: ['immybot', 'required-apps', 'rules', 'system', 'missing-software', 'windows-service']
description: 'Lists the apps every Windows device must have, and the ImmyBot software or task that installs each one, for the ImmyBot Required Apps solution.'
tags: ['custom-fields', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Lists the apps every Windows device must have for the [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) solution, one rule per line:

```text
App or service name (regex) => ImmyBot software or task name => Wks/Svr/Win
```

- The app name is a regular expression matched, without regard to case, against the names of the installed programs. Escape special characters, for example `Notepad\+\+`.
- The ImmyBot name is the software or task, as ImmyBot shows it, that installs the app. Enter it as plain text, without backslashes. ImmyBot needs a deployment under **Deployments** that installs it and applies to the device. Having it in the ImmyBot Library isn't enough.
- `Wks` is workstations, `Svr` is servers including domain controllers, and `Win` is both.
- End the rule with `=> Svc` to check a Windows service instead, for an app that Programs and Features doesn't list. The first column is then matched against the service names, for example `ThreatLockerService => ThreatLocker => Win => Svc`. A stopped service counts as installed.

[ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) combines these rules with [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21), [cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d) and [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a), which can add, remove or replace them.

:::note

- Set it at the system level only. The device reads the value without inheritance.
- A change applies at the next hourly check of each device.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Required Apps System | cpvalImmyBotRequiredAppsSystem | `^Atakama => Atakama => Wks` | `System` | Multi-line | No | |  | Yes | `ImmyBot Required Apps` (System) |

## Dependencies

- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Custom Field: cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21)
- [Custom Field: cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d)
- [Custom Field: cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-required-apps-system.toml)

## Sample Screenshot

![cPVAL ImmyBot Required Apps System](../../../static/img/docs/783d695e-453a-4b67-a163-e4698c72f887/image1.webp)

## Changelog

### 2026-12-30

- Added service rules, which end with `=> Svc`.
- Clarified that the ImmyBot deployment must install the app.

### 2026-12-01

- Initial version of the document
