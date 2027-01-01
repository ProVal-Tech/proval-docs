---
id: 'b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d'
slug: /b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d
title: 'cPVAL Drive Errors Exclude Removable Media'
title_meta: 'cPVAL Drive Errors Exclude Removable Media'
keywords: ['disk', 'raid', 'removable media', 'usb']
description: 'Sets whether the Drive Error and Raid Failure automation ignores errors from USB, SD, MMC and FireWire disks.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Sets whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation ignores errors from USB, SD, MMC and FireWire disks that are still attached.

- `Enable` = ignore these errors.
- `Disable` = report these errors.
- Empty = same as `Disable`.

For disks that were unplugged, use [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93).

Set it on the organization. To use a different value for one site or device, set it on that location or device.

:::note  
If the automation's **Exclude Removable Media** script variable is set, it is used instead of this field.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Exclude Removable Media` | `cpvalDriveErrorsExcludeRemovableMedia` | Enable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | `Drive Error and Raid Failure` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-exclude-removable-media.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d/removable.webp)

## Changelog

### 2026-12-31

- Simplified the document and updated the screenshot.

### 2026-12-21

- Initial version of the document
