---
id: '1e5fb8ca-bf85-447d-8add-f583af6b64d6'
slug: /1e5fb8ca-bf85-447d-8add-f583af6b64d6
title: 'Local Machine - Domain - Remove'
title_meta: 'Local Machine - Domain - Remove'
keywords: ['domain', 'unjoin', 'remove-computer', 'workgroup', 'active-directory', 'entra']
description: 'Removes the computer from the Active Directory domain it is joined to and moves it to a workgroup, using credentials stored in custom fields, with an optional restart.'
tags: ['active-directory', 'domain', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This automation removes a Windows computer from the Active Directory domain it is joined to and moves it to the default `WORKGROUP`. The change takes effect at the next restart, which the automation can do straight away. The domain account and password come from the [cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a) and [cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674) custom fields. Use it as the first step when moving a computer from Active Directory to Microsoft Entra ID, before [Join Computer to Entra](/docs/c6612702-1dff-47e5-91b7-9ad4fa237f22).

:::note  
Make sure you know the password of a local administrator account on the computer before you run it. After the restart, domain accounts, including cached domain logons, can no longer sign in to the computer.  
:::

## Requirements

- Windows computer joined to an Active Directory domain
- Run As: `System`
- Windows PowerShell 5.1. The automation stops if it runs in PowerShell 7.
- Network access to a domain controller of the computer's domain
- A domain account that's allowed to remove the computer from the domain, saved in [cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a) and [cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674) on the organization, location or device

## Sample Run

Removes the computer from its domain with the account saved in the custom fields and restarts it straight away.

![Image1](../../../static/img/docs/1e5fb8ca-bf85-447d-8add-f583af6b64d6/image1.webp)

## Parameters

| Name | Calculated Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | --------------- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| Restart Computer | restartComputer | `True` | `True/False` | False | False | Checkbox | Restarts the computer straight after it is removed from the domain. If it is not selected, the change takes effect at the next restart. |

## Custom Fields

| Name | Field Name | Example | Required | Type | Description |
| ---- | ---------- | ------- | -------- | ---- | ----------- |
| [cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a) | cpvalDomainAdminUsername | `CONTOSO\admin` | True | Text | Domain account allowed to remove the computer. Enter `DOMAIN\user`, `user@domain.com` or a user name only. If you leave out the domain, the computer's current domain is added in front. |
| [cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674) | cpvalDomainAdminPassword | `********` | True | Secure | Password of the domain account. It's never written to the output. |

## Scenarios

- **Computer joined to a domain:** the automation removes it from the domain, moves it to `WORKGROUP` and disables its computer account in Active Directory. It restarts the computer if **Restart Computer** is selected.
- **Computer not joined to a domain:** nothing is changed and the automation finishes successfully, as long as [cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674) has a value.
- **Password field empty:** nothing is changed and the automation fails with `Password is empty`. This is checked first, even on a computer that isn't joined to a domain.
- **Removal fails:** for example because of a missing username, a wrong password or no access to a domain controller. Nothing is changed and the automation shows as failed with the reason.

## Dependencies

* [Custom Field: cPVAL Domain Admin Username](/docs/39dd7e65-1b9a-4eac-9e91-2ffbdb213b8a)
* [Custom Field: cPVAL Domain Admin Password](/docs/9743642b-7c25-4678-87da-8f1e18d1a674)
* [Solution: Domain to Entra ID and Intune Migration](/docs/7264fd6b-4957-473f-9d3e-75471c0fce73)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/local-machine-domain-remove.ps1)

## Output

- Activity Details
- The computer removed from its Active Directory domain, and restarted if **Restart Computer** is selected

## Changelog

### 2026-12-30

- The domain account and password are now read from the cPVAL Domain Admin Username and cPVAL Domain Admin Password custom fields. The Domain Admin Username and Domain Admin Password script variables were removed.

### 2026-11-17

- Initial version of the document
