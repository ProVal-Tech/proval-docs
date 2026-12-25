---
id: 'eca2f8d1-d50f-4595-a3e3-6552f6c3665e'
slug: /eca2f8d1-d50f-4595-a3e3-6552f6c3665e
title: 'Uninstall - HP Wolf Security - Servers'
title_meta: 'Uninstall - HP Wolf Security - Servers'
keywords: ['hp', 'wolf', 'security', 'uninstall', 'remove', 'server']
description: 'Runs the HP Wolf Security removal automation on Windows servers that are set to Uninstall and have an HP Wolf component installed.'
tags: ['hp', 'monitoring', 'security', 'software', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Summary

This compound condition finds Windows servers where HP Wolf Security should be removed. It runs the [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e) automation when the [cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50) custom field is set to `Uninstall` and any HP Wolf component is installed.

## Details

- **Name:** `Uninstall - HP Wolf Security - Servers`
- **Description:** `Removes HP Wolf Security from Windows servers when the custom field is set to Uninstall and any HP Wolf component is installed.`
- **Recommended Agent Policies:** `Windows Server Policy`

### Automations

- [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e), run as `System`

:::note  
The automation never restarts the server. If the output shows `REBOOT REQUIRED`, schedule the restart in a maintenance window.  
:::

## Dependencies

- [Custom Field: cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50)
- [Automation: Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e)
- [Solution: Remove HP Wolf Security - NinjaOne](/docs/9241f0b5-66dd-450f-8fb3-8dd413442743)

## Compound Condition Creation

- [Compound Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/compound-conditions/uninstall-hp-wolf-security-servers.toml)

## Changelog

### 2026-12-25

- Initial version of the document