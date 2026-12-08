---
id: '5d907931-3dad-4918-8af5-48437539e765'
slug: /5d907931-3dad-4918-8af5-48437539e765
title: 'ImmyBot Required Apps - Install Failure [Windows Workstations]'
title_meta: 'ImmyBot Required Apps - Install Failure [Windows Workstations]'
keywords: ['immybot', 'required-apps', 'install-failure', 'ticket', 'compound-condition']
description: 'Creates a ConnectWise Manage ticket for Windows workstations where ImmyBot could not install a required app.'
tags: ['ticketing', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Summary

Runs [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) every hour, with **Check** set to `Ticket`, on Windows workstations where [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) contains `Outcome => Failed`. When an app whose last install failed is still missing, the detection script exits with `1` and writes `Detected:`, followed by each failed app, its ImmyBot software or task, when it failed and when it's tried again. The compound condition then creates a ConnectWise Manage ticket with the [ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e) template, including that text in the ticket.

The condition resets once the failed apps are installed, by a later try or by hand, and the ticket template then closes the ticket.

## Details

- **Name:** `ImmyBot Required Apps - Install Failure [Windows Workstations]`
- **Description:** `Creates a ConnectWise Manage ticket for Windows workstations where ImmyBot could not install a required app.`
- **Recommended Agent Policies:** `Windows Workstation Policy`

## Dependencies

- [Custom Field: cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)
- [Ticket Template: ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Compound Condition Creation

[Compound Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/compound-conditions/immybot-required-apps-install-failure-windows-workstations.toml)

## Changelog

### 2026-12-01

- Initial version of the document
