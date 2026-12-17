---
id: '6a13596a-81c3-429f-89da-cf4c13b84d93'
slug: /6a13596a-81c3-429f-89da-cf4c13b84d93
title: 'cPVAL Drive Errors Exclude Disconnected Disks'
title_meta: 'cPVAL Drive Errors Exclude Disconnected Disks'
keywords: ['disk', 'raid', 'disconnected disk', 'usb']
description: 'When checked, the Drive Error and Raid Failure automation ignores drive errors from disks that are no longer attached, such as an unplugged USB drive.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Summary

When checked, the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation ignores drive errors from disks that are no longer attached to the device, such as an unplugged USB drive. Ignored disks are listed in the automation's output. When unchecked or empty, these errors are reported. Checking the automation's Exclude Disconnected Disks script variable turns this setting on regardless of this field.

:::warning  
A failed internal disk that has dropped off the system also counts as no longer attached, so its errors are ignored too while this field is checked. Leave it unchecked for devices with standalone internal disks or software RAID. Disks behind a hardware RAID controller are not affected, because Windows sees the array as one disk that stays attached.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Exclude Disconnected Disks` | `cpvalDriveErrorsExcludeDisconnectedDisks` | Unchecked | `System, Organization, Location, Device` | `Checkbox` | No | -- | -- | Yes | `Drive Errors and RAID Failures` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-exclude-disconnected-disks.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/6a13596a-81c3-429f-89da-cf4c13b84d93/disconnected.webp)

## Changelog

### 2026-12-17

- Initial version of the document