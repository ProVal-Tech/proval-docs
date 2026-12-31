---
id: '80d05cab-37af-4bac-a129-463fed671d6e'
slug: /80d05cab-37af-4bac-a129-463fed671d6e
title: 'cPVAL Drive Errors Last Runtime'
title_meta: 'cPVAL Drive Errors Last Runtime'
keywords: ['disk', 'raid', 'last run', 'event log']
description: 'Stores the time of the last Drive Error and Raid Failure check, so the next check continues from there.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Stores the time of the last [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) check. The next check reads the drive errors logged since this time.

- The automation fills in this field. **Do not edit it.**
- If the field is empty or not valid, the automation checks the last 1 hour and then saves a new time.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Last Runtime` | `cpvalDriveErrorsLastRuntime` | 2026-11-17 12:22:11 | `Device` | `Text` | No | -- | -- | No | `Drive Errors and RAID Failures` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-error-lastruntime.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/80d05cab-37af-4bac-a129-463fed671d6e/last-runtime.webp)

## Changelog

### 2026-12-31

- Initial version of the document