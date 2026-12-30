---
id: '7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b'
slug: /7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b
title: 'cPVAL ImmyBot Remediation Result'
title_meta: 'cPVAL ImmyBot Remediation Result'
keywords: ['immybot', 'required-apps', 'remediation', 'result', 'install-failure', 'ticket']
description: 'Shows the outcome of the ImmyBot installs of missing required apps on the device. Read by the Install Failure compound conditions.'
tags: ['custom-fields', 'ticketing', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Summary

Shows the outcome of the ImmyBot installs of missing required apps on the device. [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) writes it after each run, and [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) keeps it current at every hourly check. The first line is the outcome, `Failed` when any app failed and `Success` otherwise, followed by one line per app:

```text
Outcome => Failed
^Atakama => Atakama => Failed => 2026-12-01 14:21:40
Adobe Acrobat => Adobe Acrobat => Success => 2026-12-01 14:05:12
```

| Status | Meaning |
| ------ | ------- |
| `Success` | ImmyBot installed the app and the device found it. |
| `Failed` | The app wasn't installed, or the device didn't find it afterwards. It's tried again 24 hours after the time shown. |
| `Resolved` | The app failed earlier and is installed now, for example by a later try or by hand. |

- An app checked by its Windows service is listed by the service name of its rule, for example `ThreatLockerService => ThreatLocker => Success => 2026-12-30 14:05:12`.
- An app that's no longer required is dropped from the field.
- The [ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951) and [ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765) compound conditions open a ticket while it contains `Outcome => Failed`.

:::note

- Times are in the device's own time zone.
- The reason for each failure is in the activity output of [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012).
- The field is script-managed and read only for technicians.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| cPVAL ImmyBot Remediation Result | cpvalImmyBotRemediationResult | `Outcome => Success`, then `^Atakama => Atakama => Success => 2026-12-01 14:05:12` | `Device` | Multi-line | No | |  | No | `ImmyBot Required Apps` (Windows Device role) |

## Dependencies

- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951)
- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765)
- [Ticket Template: ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-immybot-remediation-result.toml)

## Sample Screenshot

![cPVAL ImmyBot Remediation Result](../../../static/img/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b/image1.webp)

## Changelog

### 2026-12-30

- Added how apps checked by their Windows service are listed.
- Updated the meaning of `Failed`.

### 2026-12-01

- Initial version of the document
