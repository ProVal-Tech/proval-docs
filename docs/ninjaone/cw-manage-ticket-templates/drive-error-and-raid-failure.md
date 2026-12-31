---
id: '8aef258f-fba2-45ae-9fc9-31940fe270ce'
slug: /8aef258f-fba2-45ae-9fc9-31940fe270ce
title: 'Drive Error and Raid Failure'
title_meta: 'Drive Error and Raid Failure'
keywords: ['connectwise manage', 'ticket template', 'disk', 'raid', 'drive error']
description: 'ConnectWise Manage ticket template used by the Drive Error and Raid Failure - Servers condition.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Overview

The [Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition uses this ConnectWise Manage ticket template when it finds drive errors.

It is used instead of the Default template. This lets you choose the board, status, type and priority for drive error tickets without changing the tickets of other alerts.

## Requirement

Ensure that the ConnectWise Manage app is enabled and connected.  
![Requirement](../../../static/img/docs/86a9b907-a95e-48a8-a304-2bb243c3b6a1/requirement.webp)

## Dependencies

- [Condition: Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)
- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Template Creation

[CW Manage Ticket Template Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/cw-manage-ticket-templates/drive-error-and-raid-failure.toml)

## Changelog

### 2026-12-21

- Initial version of the document