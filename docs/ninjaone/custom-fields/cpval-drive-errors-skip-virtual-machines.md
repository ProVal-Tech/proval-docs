---
id: 'a2858624-4268-4e86-b1df-0943a5b2cfb3'
slug: /a2858624-4268-4e86-b1df-0943a5b2cfb3
title: 'cPVAL Drive Errors Skip Virtual Machines'
title_meta: 'cPVAL Drive Errors Skip Virtual Machines'
keywords: ['disk', 'raid', 'virtual machine']
description: 'Sets whether the Drive Error and Raid Failure automation skips virtual machines.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Sets whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation skips virtual machines.

- `Enable` = skip virtual machines and report them as healthy.
- `Disable` = check every machine.
- Empty = same as `Disable`.

Virtual machines are recognized from the device's manufacturer and model, for example Hyper-V, VMware, VirtualBox, KVM/QEMU, Xen and Nutanix.

Set it on the organization. To use a different value for one site or device, set it on that location or device.

:::note  
If the automation's **Skip Virtual Machines** script variable is set, it is used instead of this field.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Skip Virtual Machines` | `cpvalDriveErrorsSkipVirtualMachines` | Enable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | `Drive Error and Raid Failure` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-skip-virtual-machines.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3/virtual.webp)

## Changelog

### 2026-12-31

- Simplified the document and updated the screenshot.

### 2026-12-21

- Initial version of the document
