---
id: '6a13596a-81c3-429f-89da-cf4c13b84d93'
slug: /6a13596a-81c3-429f-89da-cf4c13b84d93
title: 'cPVAL Drive Errors Exclude Disconnected Disks'
title_meta: 'cPVAL Drive Errors Exclude Disconnected Disks'
keywords: ['disk', 'raid', 'disconnected disk', 'usb']
description: 'Sets whether the Drive Error and Raid Failure automation ignores errors from disks that are no longer attached, such as an unplugged USB drive.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Sets whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation ignores errors from disks that are no longer attached, such as an unplugged USB drive.

- `Enable` = ignore these errors.
- `Disable` = report these errors.
- Empty = same as `Disable`.

:::warning  
A failed internal disk can also show as no longer attached, so its errors would be ignored too. Set this field to `Disable` on devices with standalone internal disks or software RAID.  
:::

Set it on the organization. To use a different value for one site or device, set it on that location or device.

:::note  
If the automation's **Exclude Disconnected Disks** script variable is set, it is used instead of this field.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Exclude Disconnected Disks` | `cpvalDriveErrorsExcludeDisconnectedDisks` | Disable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | `Drive Error and Raid Failure` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-exclude-disconnected-disks.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/6a13596a-81c3-429f-89da-cf4c13b84d93/disconnected.webp)

## Changelog

### 2026-12-31

- Simplified the document and updated the screenshot.

### 2026-12-21

- Initial version of the document
