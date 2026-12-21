---
id: 'c701ccfc-1890-424a-b9c7-6c6f335497fa'
slug: /c701ccfc-1890-424a-b9c7-6c6f335497fa
title: 'cPVAL Drive Errors Allowed Bad Blocks'
title_meta: 'cPVAL Drive Errors Allowed Bad Blocks'
keywords: ['disk', 'raid', 'bad block', 'threshold']
description: 'Sets how many bad block errors are allowed in the lookback window before the Drive Error and Raid Failure automation reports them.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Sets how many bad block errors (System event log, source `disk`, Event ID 7) a device can log within the lookback window before the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation reports them. Accepts a whole number from `0` to `99999`; `0` reports the first bad block. The automation uses this value only when its Allowed Bad Blocks script variable is empty.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Allowed Bad Blocks` | `cpvalDriveErrorsAllowedBadBlocks` | 20 | `System, Organization, Location, Device` | `Integer` | No | -- | -- | Yes | `Drive Errors and RAID Failures` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-allowed-bad-blocks.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa/bad-blocks.webp)

## Changelog

### 2026-12-21

- Initial version of the document