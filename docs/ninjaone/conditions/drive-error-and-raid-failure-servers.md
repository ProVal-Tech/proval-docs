---
id: '4e712e69-4c89-4909-bdc6-e318cf27df3e'
slug: /4e712e69-4c89-4909-bdc6-e318cf27df3e
title: 'Drive Error and Raid failure - Servers'
title_meta: 'Drive Error and Raid failure - Servers'
keywords: ['disk', 'raid', 'condition', 'drive error', 'event log']
description: 'Runs the Drive Error and Raid Failure automation every 60 minutes on Windows servers and alerts when it finds drive or RAID errors.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Summary

This condition runs the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation every 60 minutes on Windows servers. It raises an alert when the automation finds drive or RAID errors in the System event log, which the automation reports with result code `2`. The automation's settings come from the `cPVAL Drive Errors` custom fields, so the condition's script variables can be left empty.

## Details

**Name:** Drive Error and Raid failure - Servers  
**Description:** Runs the Drive Error and Raid Failure automation every 5 minutes and alerts when it finds drive or RAID errors in the System event log (result code 2).  
**Recommended Agent Policies:** Windows Server  
**Condition Type:** Script Result Condition  
**Automation:** [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)  
**Run Every:** 5 minutes  
**Result Code:** Equal to `2`  
**Script Variables:** Leave empty to use the custom field values  

:::note  
Keep [cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09) at `5` to match the 5-minute run interval. Result code `1` means the check could not run (for example, a missing setting) and does not raise this alert.  
:::

## Dependencies

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)
- [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
- [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
- [Custom Field: cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09)
- [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
- [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
- [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)
- [Solution: Drive Error and Raid failure - NinjaOne](/docs/f77489aa-f239-481f-9394-7572d4b09de7)

## Condition Creation

[Condition Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/conditions/drive-error-and-raid-failure-servers.toml)

## Changelog

### 2026-12-17

- Initial version of the document