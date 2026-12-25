---
id: '8268f5fc-98c7-4837-bf80-04ee08d706e2'
slug: /8268f5fc-98c7-4837-bf80-04ee08d706e2
title: 'Uninstall - HP Wolf Security - Workstations'
title_meta: 'Uninstall - HP Wolf Security - Workstations'
keywords: ['hp', 'wolf', 'security', 'uninstall', 'remove', 'workstation']
description: 'Runs the HP Wolf Security removal automation on Windows workstations that are set to Uninstall and have an HP Wolf component installed.'
tags: ['hp', 'monitoring', 'security', 'software', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Summary

This compound condition finds Windows workstations where HP Wolf Security should be removed. It runs the [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e) automation when the [cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50) custom field is set to `Uninstall` and any HP Wolf component is installed.

## Details

- **Name:** `Uninstall - HP Wolf Security - Workstations`
- **Description:** `Removes HP Wolf Security from Windows workstations when the custom field is set to Uninstall and any HP Wolf component is installed.`
- **Recommended Agent Policies:** `Windows Workstation Policy`

### Automations

- [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e), run as `System`

## Dependencies

- [Custom Field: cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50)
- [Automation: Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e)
- [Solution: Remove HP Wolf Security - NinjaOne](/docs/9241f0b5-66dd-450f-8fb3-8dd413442743)

## Compound Condition Creation

- [Compound Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/compound-conditions/uninstall-hp-wolf-security-workstations.toml)

## Changelog

### 2026-12-25

- Initial version of the document