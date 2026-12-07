---
id: '73047ed0-7c2d-4e14-81ef-bd36b003f820'
slug: /73047ed0-7c2d-4e14-81ef-bd36b003f820
title: 'Update MacOS'
title_meta: 'Update MacOS'
keywords: ['macos', 'patching', 'softwareupdate', 'upgrade', 'apple silicon', 'ninjapatch']
description: 'Installs macOS minor updates or major OS upgrades, authorizing installs on Apple silicon with the hidden ninjapatch service account.'
tags: ['macos', 'patching', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Overview

Installs macOS minor updates or major operating system upgrades through NinjaOne, including major upgrades that native NinjaOne macOS patching does not handle. On Apple silicon devices, the install is authorized with the hidden `ninjapatch` service account, whose password is read from the `cPVAL Mac Patch Service Password` custom field. Use it to patch Macs within their current macOS version, to upgrade them to a specific major version, or to stage updates for installation later.

:::note  
On Apple silicon devices, run [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) first. The device must be on AC power or have at least 50% battery, and must have 15 GB free for minor updates or 35 GB for major upgrades. Otherwise the script exits with code 2 (skipped) and can be retried later. Updates deferred or blocked by an MDM profile are not visible to the script and are not installed. When `allowRestart` is checked, the device restarts without warning and open applications may be force-quit.  
:::

## Requirements

- macOS on Apple silicon or Intel
- Run As: `System`
- Shell Script (bash)
- Script timeout: 3 hours or more for major upgrades
- Apple silicon only: the `ninjapatch` service account created by [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077), with a valid password in `cPVAL Mac Patch Service Password` and a Secure Token
- Internet access to Apple's software update servers

## Script Variables

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| `updateMode` | Drop-down (`minor`, `major`) | `minor` | `minor` installs updates within the current macOS version and never installs a major upgrade. `major` upgrades to a new major macOS version. |
| `targetMajor` | String/Text | Empty | Major macOS version to upgrade to, as a number only (for example `27`). Used only when `updateMode` is `major`. Leave empty to upgrade to the newest version offered. |
| `allowRestart` | Checkbox | Unchecked | When checked, installs the updates and restarts the device when required. When unchecked, only downloads (stages) the updates or installer without installing or restarting. |

## Sample Run

![Image1](../../../static/img/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820/update-macos.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1) | Device | Secure | Password of the hidden `ninjapatch` service account, read on Apple silicon devices to authorize macOS installs. |

## Dependencies

* [Script: Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077)
* [Custom Field: cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1)
* [Custom Field: cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7)
* [Custom Field: cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8)
* [Solution: Mac Update NinjaOne](/docs/9cf26fb9-6742-4b28-b851-f5e2f658cfcc)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/update-macos.toml)

## Output

- Activity Details
- Exit codes:
  - `0` = Success, or nothing to do
  - `1` = Failure
  - `2` = Skipped (low disk space, low battery, or no installer available); retry later

## Changelog

### 2026-12-07

- Initial version of the document