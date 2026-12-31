---
id: 'efccbfc0-b870-4323-883a-a85894590842'
slug: /efccbfc0-b870-4323-883a-a85894590842
title: 'ImmyBot Required Apps - Detection'
title_meta: 'ImmyBot Required Apps - Detection'
keywords: ['immybot', 'required-apps', 'detection', 'autofix', 'ticket', 'compound-condition', 'windows-service']
description: 'Detection script of the ImmyBot Required Apps compound conditions. Lists the required apps missing on a Windows device for the autofix, or reports the failed ImmyBot installs for a ticket.'
tags: ['ticketing', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This automation is the detection script of the [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) compound conditions. It combines the rules of the four Required Apps custom fields, keeps the rules that apply to the device type, and checks each one against the programs installed on the device, or against its Windows services when the rule ends with `=> Svc`. The **Check** script variable tells it which compound condition runs it:

- **Autofix:** it writes the missing apps to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) and keeps [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) current. When an app must be installed, it exits with `1` and a line beginning with `Detected:`, and the compound condition runs [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012). An app whose last install failed less than 24 hours ago is left out until those 24 hours have passed.
- **Ticket:** it changes no custom field. When an app whose last install failed is still missing, it exits with `1` and output beginning with `Detected:` that lists each failed app, when it failed and when it's tried again. The compound condition then creates a ticket with this text.

:::note  
The compound conditions run this automation every hour, so you don't need to run it yourself. It exits with `0` when nothing needs to happen, and with `2` and a line beginning with `Failure:` when a rule is malformed or a custom field can't be read or written, so neither compound condition acts on a script problem.  
:::

## Requirements

- Windows 10, Windows 11, or Windows Server 2012 R2 or later
- Run As: `System`
- PowerShell 5.1

## Sample Run

### Autofix check

Run by the Autofix compound conditions.

| Script Variable | Value |
| --------------- | ----- |
| Check | `Autofix` |

![Image1](../../../static/img/docs/efccbfc0-b870-4323-883a-a85894590842/image1.webp)

### Ticket check

Run by the Install Failure compound conditions.

| Script Variable | Value |
| --------------- | ----- |
| Check | `Ticket` |

![Image2](../../../static/img/docs/efccbfc0-b870-4323-883a-a85894590842/image2.webp)

## Parameters

| Name | Calculated Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | --------------- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| Check | check | `Autofix` | `Autofix`, `Ticket` | False | `Autofix` | Drop-down | `Autofix` in the Autofix compound conditions, `Ticket` in the Install Failure compound conditions. |

## Scenarios

- **App missing:** a workstation requires `^Atakama => Atakama => Wks` and Atakama isn't installed. With **Check** set to `Autofix`, the automation writes `^Atakama => Atakama` to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) and exits with `1`.
- **Service missing:** a device requires `ThreatLockerService => ThreatLocker => Win => Svc` and has no service with that name. With **Check** set to `Autofix`, the automation writes `ThreatLockerService => ThreatLocker => Svc` to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) and exits with `1`. A stopped service counts as installed.
- **Everything installed:** the automation clears [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) and exits with `0`.
- **Waiting after a failed install:** the last install of a missing app failed less than 24 hours ago. The automation leaves the app out, shows when it's tried again, and exits with `0` when no other app is missing.
- **Failed app installed since:** an app recorded as `Failed` is installed now, for example by hand. The automation marks it `Resolved` in [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b), and the outcome changes to `Success` when no other app failed.
- **Rule removed:** an app is no longer required. The automation drops its line from [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b).
- **Ticket due:** with **Check** set to `Ticket`, an app whose last install failed is still missing. The automation exits with `1` and lists the failed apps.
- **Malformed rule:** a line isn't a valid rule, or its app or service name isn't a valid regular expression. `Wks`, `Svr` or `Win` can only be left out in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a). The automation exits with `2` and names the custom field and the line.
- **Device rule for the other device type:** a rule in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) is marked `Svr` on a workstation, or `Wks` on a server. The automation ignores the rule and shows a warning.
- **No rules for the device:** no rule applies to the device type. The automation exits with `0`.

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887) | System | Multi-line | Read for the system rules. |
| [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21) | Organization | Multi-line | Read for the organization rules. |
| [cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d) | Location | Multi-line | Read for the location rules. |
| [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) | Device | Multi-line | Read for the device rules. |
| [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) | Device | Multi-line | Written with the missing apps when **Check** is `Autofix`. |
| [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) | Device | Multi-line | Read for the retry wait and the failed installs, and kept current when **Check** is `Autofix`. |

:::note  
Every field needs its **Automation** permission set to **Read Only** or **Read/Write**, and [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) and [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) need **Read/Write**.  
:::

## Dependencies

* [Custom Field: cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887)
* [Custom Field: cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21)
* [Custom Field: cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d)
* [Custom Field: cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a)
* [Custom Field: cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3)
* [Custom Field: cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
* [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
* [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
* [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951)
* [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765)
* [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
* [Ticket Template: ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e)
* [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/immybot-required-apps-detection.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3)
- Custom Field: [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)

## Changelog

### 2026-12-30

- Added checks for Windows services, for rules that end with `=> Svc`.
- Made the operating system optional in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a).
- Added a warning for a device rule marked for the other device type.

### 2026-12-01

- Initial version of the document
