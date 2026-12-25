---
id: '20d70632-57fe-490b-b88d-e933c9b3bb50'
slug: /20d70632-57fe-490b-b88d-e933c9b3bb50
title: 'cPVAL HP Wolf Security Removal'
title_meta: 'cPVAL HP Wolf Security Removal'
keywords: ['hp', 'wolf', 'security', 'uninstall', 'remove', 'custom-field']
description: 'Controls whether HP Wolf Security is automatically removed from Windows workstations and servers.'
tags: ['custom-fields', 'hp', 'security', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Summary

This custom field controls the automatic removal of HP Wolf Security, HP Wolf Security - Console, and HP Security Update Service. Set it on an organization to cover its devices, or on a single device to make an exception.

| Option | Result |
| ------ | ------ |
| `Uninstall` | The removal automation runs on devices where any of the components are found. |
| `Disable` | No action is taken. HP Wolf Security stays installed and keeps running. |
| Blank | No action is taken. |

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL HP Wolf Security Removal` | `cpvalHpWolfSecurityRemoval` | `Uninstall` | `Organization, Device` | `Dropdown` | `No` | -- | `Uninstall, Disable` | `Yes` | `HP Wolf Security` |

:::note  
Leave the default value blank. A default of `Disable` could be applied to individual devices and stop the organization setting from reaching them.  
:::

## Dependencies

- [Automation: Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e)
- [Compound Condition: Uninstall - HP Wolf Security - Workstations](/docs/8268f5fc-98c7-4837-bf80-04ee08d706e2)
- [Compound Condition: Uninstall - HP Wolf Security - Servers](/docs/eca2f8d1-d50f-4595-a3e3-6552f6c3665e)
- [Solution: Remove HP Wolf Security - NinjaOne](/docs/9241f0b5-66dd-450f-8fb3-8dd413442743)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-hp-wolf-security-removal.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/20d70632-57fe-490b-b88d-e933c9b3bb50/custom-Field.webp)

## Changelog

### 2026-12-25

- Initial version of the document