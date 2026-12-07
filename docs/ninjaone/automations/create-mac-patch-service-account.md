---
id: 'd5b4ea83-b38c-48c9-9dda-2f42bf0b3077'
slug: /d5b4ea83-b38c-48c9-9dda-2f42bf0b3077
title: 'Create Mac Patch Service Account'
title_meta: 'Create Mac Patch Service Account'
keywords: ['macos', 'patching', 'service account', 'secure token', 'volume owner', 'apple silicon', 'ninjapatch']
description: 'Creates a hidden local administrator account with Secure Token and Volume Owner privileges to support automated macOS updates and upgrades. Reads token admin credentials from Secure Custom Fields.'
tags: ['macos', 'patching', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Overview

Creates or repairs a hidden local administrator account named `ninjapatch`, grants it a Secure Token and, on Apple silicon, confirms it is a Volume Owner. The account's randomly generated password is saved to the `cPVAL Mac Patch Service Password` custom field, where [Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820) reads it to authorize macOS updates and upgrades. Run it once per Mac before using Update MacOS on Apple silicon, and again at any time to repair the account. Reruns are safe.

:::note  
Before running, fill in `cPVAL Token Admin User` and `cPVAL Token Admin Password` with the credentials of an existing local admin that already has a Secure Token (check with `fdesetup list`). The script fails if these fields are empty, the password is wrong, or that account is not an admin or has no Secure Token. If the stored service password is missing or no longer works, the script resets the `ninjapatch` password and saves the new one.  
:::

## Requirements

- macOS on Apple silicon or Intel
- Run As: `System`
- Shell Script (bash)
- An existing local administrator account with a Secure Token
- Script read access on `cPVAL Token Admin User` and `cPVAL Token Admin Password`, and write access on `cPVAL Mac Patch Service Password`
- A free UID between 401 and 499 (used only when the account is created)

## Sample Run

![Image1](../../../static/img/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077/sample-run-patch-service.webp)

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7) | Device | Secure | Short name of an existing Secure Token admin, used to create `ninjapatch` and grant it a Secure Token. |
| [cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8) | Device | Secure | Password of the account in `cPVAL Token Admin User`. |
| [cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1) | Device | Secure | Password of the `ninjapatch` service account, written by this script after all checks pass. |

## Dependencies

* [Custom Field: cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7)
* [Custom Field: cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8)
* [Custom Field: cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1)
* [Script: Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820)
* [Solution: Mac Update NinjaOne](/docs/9cf26fb9-6742-4b28-b851-f5e2f658cfcc)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/create-mac-patch-service-account.toml)

## Output

- Activity Details
- Custom Field: [cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1)
- Local account `ninjapatch` (Full Name: Ninja Patch Service): hidden, local admin, Secure Token enabled, Volume Owner on Apple silicon, home folder `/var/ninjapatch` with permissions `700`
- Exit codes:
  - `0` = Success
  - `1` = Failure

## Changelog

### 2026-12-07

- Initial version of the document