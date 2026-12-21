---
id: '7fa4cf6e-875a-4d50-9e92-cf88f3be8c09'
slug: /7fa4cf6e-875a-4d50-9e92-cf88f3be8c09
title: 'cPVAL Drive Errors Lookback Minutes'
title_meta: 'cPVAL Drive Errors Lookback Minutes'
keywords: ['disk', 'raid', 'lookback', 'event log']
description: 'Sets how far back, in minutes, the Drive Error and Raid Failure automation searches the System event log.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Sets how far back, in minutes, the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation searches the System event log. Accepts a whole number from `1` to `99999`. Match it to how often the [Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition runs (`60` for hourly) so events are neither missed nor counted twice. The automation uses this value only when its Lookback Minutes script variable is empty.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Lookback Minutes` | `cpvalDriveErrorsLookbackMinutes` | 60 | `System, Organization, Location, Device` | `Integer` | No | -- | -- | Yes | `Drive Errors and RAID Failures` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Condition: Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-lookback-minutes.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09/lookback.webp)

## Changelog

### 2026-12-21

- Initial version of the document