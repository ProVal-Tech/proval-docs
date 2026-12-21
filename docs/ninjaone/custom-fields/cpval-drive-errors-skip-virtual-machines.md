---
id: 'a2858624-4268-4e86-b1df-0943a5b2cfb3'
slug: /a2858624-4268-4e86-b1df-0943a5b2cfb3
title: 'cPVAL Drive Errors Skip Virtual Machines'
title_meta: 'cPVAL Drive Errors Skip Virtual Machines'
keywords: ['disk', 'raid', 'virtual machine']
description: 'When set to Enable, the Drive Error and Raid Failure automation skips virtual machines and reports them as healthy.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Controls whether the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation skips virtual machines. `Enable` skips them and reports them as healthy; `Disable` checks every machine. An empty value counts as `Disable`. Virtual machines are recognized from the device's manufacturer and model (for example Hyper-V, VMware, VirtualBox, KVM/QEMU, Xen, Nutanix and cloud virtual machines). Set it at the organization level and override it on a location or device with the opposite option. The automation's Skip Virtual Machines script variable overrides this field when it is set to `Enable` or `Disable`.

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Skip Virtual Machines` | `cpvalDriveErrorsSkipVirtualMachines` | Enable | `System, Organization, Location, Device` | `Drop-down` | No | -- | `Enable, Disable` | Yes | Drive Errors and RAID Failures |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-skip-virtual-machines.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3/virtual.webp)

## Changelog

### 2026-12-21

- Initial version of the document