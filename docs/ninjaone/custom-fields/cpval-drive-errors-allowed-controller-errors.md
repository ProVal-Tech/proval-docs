---
id: 'ce8294c6-49f9-4467-b144-27a21e4f3f8b'
slug: /ce8294c6-49f9-4467-b144-27a21e4f3f8b
title: 'cPVAL Drive Errors Allowed Controller Errors'
title_meta: 'cPVAL Drive Errors Allowed Controller Errors'
keywords: ['disk', 'raid', 'controller error', 'threshold']
description: 'Sets how many disk controller errors are allowed since the last run before the Drive Error and Raid Failure automation reports them.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Sets how many disk controller errors (Event ID 11) a device can log before the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation reports them. The automation counts the errors logged since its last run.

- Enter a whole number from `0` to `99999`.
- `0` = alert on the first error.
- `20` = alert when there are more than 20 errors.

:::note  
A value is required, either here or in the automation's **Allowed Controller Errors** script variable. The script variable is used first when both are set.  
:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Drive Errors Allowed Controller Errors` | `cpvalDriveErrorsAllowedControllerErrors` | 20 | `System, Organization, Location, Device` | `Integer` | No | -- | -- | Yes | `Drive Error and Raid Failure` |

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Solution: Drive Error and Raid Failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-drive-errors-allowed-controller-errors.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b/controller.webp)

## Changelog

### 2026-12-31

- Errors are now counted since the last run.
- Simplified the document.

### 2026-12-21

- Initial version of the document
