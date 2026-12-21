---
id: 'b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d'
slug: /b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d
title: 'cPVAL Drive Errors Exclude Removable Media'
title_meta: 'cPVAL Drive Errors Exclude Removable Media'
keywords: ['disk', 'raid', 'removable media', 'usb']
description: 'When set to Enable, the Drive Error and Raid Failure automation ignores drive errors from disks attached by USB, SD, MMC or FireWire.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Controls whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation ignores drive errors from disks that are attached by USB, SD, MMC or FireWire and are still connected. `Enable` ignores them and lists them in the automation's output; `Disable` reports them. An empty value counts as `Disable`. Set it at the organization level and override it on a location or device with the opposite option. The automation's Exclude Removable Media script variable overrides this field when it is set to `Enable` or `Disable`.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Exclude Removable Media` | `cpvalDriveErrorsExcludeRemovableMedia` | Enable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | Drive Errors and RAID Failures |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-exclude-removable-media.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d/removable.webp)

## Changelog

### 2026-12-21

- Initial version of the document