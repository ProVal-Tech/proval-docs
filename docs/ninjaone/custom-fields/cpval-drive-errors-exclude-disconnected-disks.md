---
id: '6a13596a-81c3-429f-89da-cf4c13b84d93'
slug: /6a13596a-81c3-429f-89da-cf4c13b84d93
title: 'cPVAL Drive Errors Exclude Disconnected Disks'
title_meta: 'cPVAL Drive Errors Exclude Disconnected Disks'
keywords: ['disk', 'raid', 'disconnected disk', 'usb']
description: 'When set to Enable, the Drive Error and Raid Failure automation ignores drive errors from disks that are no longer attached, such as an unplugged USB drive.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-18
---

## Summary

Controls whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation ignores drive errors from disks that are no longer attached to the device, such as an unplugged USB drive. `Enable` ignores them and lists them in the automation's output; `Disable` reports them. An empty value counts as `Disable`. Set it at the organization level and override it on a location or device with the opposite option. The automation's Exclude Disconnected Disks script variable overrides this field when it is set to `Enable` or `Disable`.

:::warning  
A failed internal disk that has dropped off the system also counts as no longer attached, so its errors are ignored too while this field is set to `Enable`. Set it to `Disable` for devices with standalone internal disks or software RAID. Disks behind a hardware RAID controller are not affected, because Windows sees the array as one disk that stays attached.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Exclude Disconnected Disks` | `cpvalDriveErrorsExcludeDisconnectedDisks` | Disable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | Drive Errors and RAID Failures |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-exclude-disconnected-disks.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/6a13596a-81c3-429f-89da-cf4c13b84d93/disconnected.webp)

## Changelog

### 2026-12-18

- Initial version of the document