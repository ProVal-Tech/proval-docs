---
id: 'b1175c05-ef30-4f1c-b286-4a844b20b30e'
slug: /b1175c05-ef30-4f1c-b286-4a844b20b30e
title: 'ImmyBot Install Failure'
title_meta: 'ImmyBot Install Failure'
keywords: ['immybot', 'required-apps', 'install-failure', 'ticket', 'connectwise manage']
description: 'Sets how the ConnectWise Manage ticket is created when ImmyBot cannot install a required app on a Windows device.'
tags: ['cwmanage', 'ticketing']
draft: false
unlisted: false
last_update:
  date: 2026-12-01
---

## Overview

This ticket template sets how the ConnectWise Manage ticket is created when ImmyBot can't install a required app on a Windows device. Both the [ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951) and [ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765) compound conditions use it. The ticket title shows `ImmyBot Required App Install Failed` and the device name.

The ticket lists each app whose install failed, from [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b), with its ImmyBot software or task, when it failed and when it's tried again. The reason for each failure is in the activity output of [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) on the device.

While the ticket is open, further failures on the same device don't create a new ticket. The ticket is closed when the compound condition resets, which happens once the failed apps are installed. Set the board, ticket type and other ticket settings to match your ConnectWise Manage setup.

## Requirement

Ensure that the ConnectWise Manage app is enabled and connected.  
![Requirement](../../../static/img/docs/86a9b907-a95e-48a8-a304-2bb243c3b6a1/requirement.webp)

## Dependencies

- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951)
- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765)
- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Custom Field: cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
- [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Template Creation

[CW Manage Ticket Template Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/cw-manage-ticket-templates/immybot-install-failure.toml)

## Changelog

### 2026-12-01

- Initial version of the document
