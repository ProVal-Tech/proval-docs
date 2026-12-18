---
id: '8aef258f-fba2-45ae-9fc9-31940fe270ce'
slug: /8aef258f-fba2-45ae-9fc9-31940fe270ce
title: 'Drive Error and Raid failure'
title_meta: 'Drive Error and Raid failure'
keywords: ['connectwise manage', 'ticket template', 'disk', 'raid', 'drive error']
description: 'ConnectWise Manage ticket template used by the Drive Error and Raid failure - Servers condition, so drive error tickets get their own settings instead of the Default template.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-18
---

## Overview

This ConnectWise Manage ticket template is used by the [Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition. When the condition raises an alert, because the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation returned result code `1`, NinjaOne creates the ConnectWise Manage ticket from this template instead of the Default template. Drive error tickets stay separate from other alerts, so their board, status, type and priority can be customized without affecting anything else.

## Requirement

Ensure that the ConnectWise Manage app is enabled and connected.  
![Requirement](../../../static/img/docs/86a9b907-a95e-48a8-a304-2bb243c3b6a1/requirement.webp)

## Dependencies

- [Condition: Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)
- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Template Creation

[CW Manage Ticket Template Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/cw-manage-ticket-templates/drive-error-and-raid-failure-cwmanage.toml)

## Changelog

### 2026-12-18

- Initial version of the document