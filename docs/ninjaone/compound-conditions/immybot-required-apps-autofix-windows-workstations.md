---
id: '1066f20b-b049-4bc9-9e07-f4eedad08c93'
slug: /1066f20b-b049-4bc9-9e07-f4eedad08c93
title: 'ImmyBot Required Apps - Autofix [Windows Workstations]'
title_meta: 'ImmyBot Required Apps - Autofix [Windows Workstations]'
keywords: ['immybot', 'required-apps', 'autofix', 'missing-software', 'compound-condition']
description: 'Runs ImmyBot Required Apps - Autofix on Windows workstations with a missing required app, so ImmyBot installs it with the deployment that applies to the workstation.'
tags: ['windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Summary

Runs [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) every hour, with **Check** set to `Autofix`, on Windows workstations where [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887), [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21), [cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d) or [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) holds a rule, recognized by the `=>` every rule contains. When a required app is missing, the detection script writes it to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3), exits with `1` and writes `Detected:` followed by the missing apps. The compound condition then runs [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012), which installs them through ImmyBot.

The condition resets at the next check once the apps are installed, or once a failed app is waiting 24 hours for its next try. It creates no ticket and doesn't affect the device's health status.

## Details

- **Name:** `ImmyBot Required Apps - Autofix [Windows Workstations]`
- **Description:** `Runs ImmyBot Required Apps - Autofix on Windows workstations with a missing required app, so ImmyBot installs it with the deployment that applies to the workstation.`
- **Recommended Agent Policies:** `Windows Workstation Policy`

## Dependencies

- [Custom Field: cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887)
- [Custom Field: cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21)
- [Custom Field: cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d)
- [Custom Field: cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a)
- [Custom Field: cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3)
- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Compound Condition Creation

[Compound Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/compound-conditions/immybot-required-apps-autofix-windows-workstations.toml)

## Changelog

### 2026-12-01

- Initial version of the document
