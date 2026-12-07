---
id: '9cf26fb9-6742-4b28-b851-f5e2f658cfcc'
slug: /9cf26fb9-6742-4b28-b851-f5e2f658cfcc
title: 'Mac Update NinjaOne'
title_meta: 'Mac Update NinjaOne'
keywords: ['macos', 'patching', 'softwareupdate', 'upgrade', 'apple silicon', 'secure token', 'volume owner', 'ninjapatch']
description: 'Installs macOS minor updates and major OS upgrades through NinjaOne, using a hidden service account to authorize installs on Apple silicon Macs.'
tags: ['macos', 'patching', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Purpose

This solution keeps Macs managed in NinjaOne up to date. It installs macOS minor updates within the current version and performs major macOS upgrades, which the native NinjaOne macOS patching does not handle.

On Apple silicon Macs, macOS only installs an update when an account that is a Volume Owner approves it. Scripts run by NinjaOne have no such account, so the solution creates one: a hidden local admin named `ninjapatch`. [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) sets up this account and stores its password in a Secure custom field. [Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820) then uses that password to approve each update or upgrade without anyone signing in.

**Platform:** `NinjaOne`

### Key Capabilities

- **Minor updates** – Installs all available updates within the current macOS version, plus other Apple updates such as Safari, and never moves the Mac to a new major version by accident.
- **Major upgrades** – Upgrades to a chosen major version (for example 27) or to the newest one offered. If Apple Software Update does not offer the upgrade, it downloads the full macOS installer instead.
- **Unattended approval on Apple silicon** – Uses the hidden `ninjapatch` account to approve installs, so no user or technician has to type a password at the Mac.
- **Download now, install later** – With restart turned off, updates and installers are only downloaded. A later run with restart turned on installs them without downloading again.
- **Readiness checks** – Skips Macs with too little free disk space or a low battery instead of failing partway through, so they can be retried later.
- **Safe to rerun** – Both automations can be run again at any time. The account automation repairs the account rather than creating a duplicate, and the update automation exits cleanly when there is nothing to do.

### Important Caveats & Behavior

- **Restarts without warning** – When `allowRestart` is checked, the Mac restarts as soon as the update is ready, and a major upgrade force-quits open applications. Schedule these runs outside working hours or tell users first.
- **Apple silicon needs the service account first** – Run Create Mac Patch Service Account before Update MacOS on every Apple silicon Mac. Intel Macs do not need it.
- **A Secure Token admin is required** – The account automation needs the username and password of an existing local admin that already has a Secure Token, entered in the token admin custom fields. Without it, `ninjapatch` cannot be created or given a Secure Token.
- **Keep the token admin fields filled in** – If the stored service password ever stops working, rerunning the account automation resets it. That needs the token admin credentials, so clearing them after setup prevents the repair.
- **Do not edit the service password by hand** – The account automation writes it. If it is changed manually, rerun the account automation to bring the account and the field back in sync.
- **MDM deferrals win** – Updates that an MDM profile defers or blocks are not visible to the update automation and are not installed.
- **Disk and power limits** – Minor updates need 15 GB free and major upgrades need 35 GB. On battery, the Mac must be at 50% or higher when an install is allowed. Otherwise the run is skipped (exit code 2).
- **Long run times** – Major upgrades can take well over an hour to download and prepare. Set the Update MacOS timeout to at least 3 hours.

## How It Works

1. A technician fills in `cPVAL Token Admin User` and `cPVAL Token Admin Password` with an existing Secure Token admin on the Mac.
2. Create Mac Patch Service Account uses those credentials to create or repair the hidden `ninjapatch` admin, give it a Secure Token and, on Apple silicon, confirm it is a Volume Owner.
3. The account automation generates a random password for `ninjapatch` and saves it to `cPVAL Mac Patch Service Password`.
4. Update MacOS checks disk space and power, then on Apple silicon reads the service password and confirms the account still works.
5. Update MacOS asks Apple Software Update what is available and installs either the minor updates or the major upgrade, depending on the mode chosen.
6. When restart is allowed, macOS approves the install with the `ninjapatch` account and restarts the Mac to finish.

## Update Mode Options

| | Minor | Major |
|---|---|---|
| **What it installs** | All updates within the current macOS version, plus other Apple updates | A new major macOS version |
| **Target version** | Not used | `targetMajor` (for example `27`), or the newest offered if left empty |
| **Download size** | Usually a few GB | Up to about 15 GB for the full installer |
| **Free space needed** | 15 GB | 35 GB |
| **Apps force-quit** | No | Yes, when the upgrade starts |
| **Best for** | Regular monthly patching | Planned OS upgrades after testing the new version |

**How to choose:**

- Pick **Minor** for routine patching. It never changes the major macOS version.
- Pick **Major** when you have tested the new macOS version and want to move devices to it. Set `targetMajor` so devices do not jump to a version you have not approved.

## Prerequisites

- Macs managed by the NinjaOne agent, on Apple silicon or Intel
- On Apple silicon: an existing local admin account with a Secure Token on each Mac (check with `fdesetup list`)
- Script read access on all three custom fields, and write access on `cPVAL Mac Patch Service Password`
- Internet access to Apple's software update servers

## Associated Content

### Custom Fields

All three fields are Secure, Device-level fields in the **macOS Patching** custom field tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7) | Device | Secure | Short name of an existing Secure Token admin, used to set up the service account. |
| [cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8) | Device | Secure | Password of the token admin account. |
| [cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1) | Device | Secure | Password of the hidden `ninjapatch` account. Written by the account automation and read by the update automation. |

### Automations

| Name | Purpose |
|---|---|
| [Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077) | Creates or repairs the hidden `ninjapatch` admin, gives it a Secure Token and Volume Ownership, and saves its password. Run once per Mac and again whenever the account needs repair. |
| [Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820) | Installs macOS minor updates or major upgrades, using the service account to approve installs on Apple silicon. Run on demand or on a schedule. |

## Implementation

### Step 1: Create the custom fields

Create the three Secure, Device-level custom fields in a **macOS Patching** tab. Give automations read access to all three and write access to `cPVAL Mac Patch Service Password`.

- [Custom Field: cPVAL Token Admin User](/docs/2dea674c-1197-43e5-b119-f233b26d39b7)
- [Custom Field: cPVAL Token Admin Password](/docs/b38c25a2-bdc7-46a7-a89c-7b530ee208c8)
- [Custom Field: cPVAL Mac Patch Service Password](/docs/4833f48a-5cc6-420c-b913-9aae5c647cf1)

### Step 2: Enter the token admin credentials

On each Apple silicon Mac, fill in `cPVAL Token Admin User` and `cPVAL Token Admin Password` with a local admin that already has a Secure Token. Leave `cPVAL Mac Patch Service Password` empty, because the next step fills it in.

### Step 3: Import and run the account automation

Import the automation, set it to run as `System`, and run it on each Apple silicon Mac. It can also run on Intel Macs, but they do not need it.

- [Automation: Create Mac Patch Service Account](/docs/d5b4ea83-b38c-48c9-9dda-2f42bf0b3077)

The run should end with `SUCCESS: 'ninjapatch' is hidden, local admin, and Secure Token-enabled.`, and `cPVAL Mac Patch Service Password` should now hold a value.

### Step 4: Import the update automation

Import the automation, set it to run as `System`, and set the timeout to at least 3 hours.

- [Automation: Update MacOS](/docs/73047ed0-7c2d-4e14-81ef-bd36b003f820)

### Step 5: Test on one Mac

Run Update MacOS on a test Mac with `updateMode` set to `minor` and `allowRestart` checked. For a major upgrade, also set `updateMode` to `major` and `targetMajor` to the version you want.

### Step 6: Schedule or roll out

Once the test succeeds, run the automation on the rest of your Macs or add it to a policy on a schedule outside working hours. To spread out the download, you can first run it with `allowRestart` unchecked to download updates in advance, then run it again with `allowRestart` checked during the maintenance window.

You'll know it worked when the Mac restarts and reports the new version: run `sw_vers -productVersion` on the Mac or check the OS version shown in NinjaOne.

## FAQ

### Q: Do Intel Macs need the service account?

> No. Only Apple silicon Macs need an account to approve installs. On Intel, Update MacOS runs without reading the service password.

### Q: The run shows `SKIPPED` and exit code 2. Is something broken?

> No. The Mac was not ready: too little free disk space, a low battery while unplugged, or no installer available for the target version. Free up space or plug the Mac in, then run it again.

### Q: Update MacOS fails with "Service account 'ninjapatch' missing" or "has no Secure Token".

> The service account has not been set up on this Mac, or its setup is incomplete. Run Create Mac Patch Service Account, then run Update MacOS again.

### Q: Update MacOS fails with "Password in 'cpvalMacPatchServicePassword' does not work".

> The stored password and the account's password no longer match, usually because the field was edited by hand. Rerun Create Mac Patch Service Account. It resets the password and saves the new one, as long as the token admin fields are still filled in.

### Q: The update downloads, then fails with "Failed to queue update and restart".

> The download and preparation worked, but macOS would not accept the approval to install and restart. Check that `ninjapatch` is an admin, has a Secure Token and, on Apple silicon, is a Volume Owner. Rerunning Create Mac Patch Service Account checks all three and fails if any is missing.
>
> Troubleshooting checklist:
>
> 1. Rerun Create Mac Patch Service Account and confirm it ends with `SUCCESS`.
> 2. Rerun Update MacOS. The update is already downloaded, so it goes straight to the install.
> 3. If it fails again, run this on the Mac straight away and look for authentication or Volume Owner errors:
>    `log show --last 10m --predicate 'process == "softwareupdated"' | grep -iE 'error|fail|auth|owner'`
> 4. As a workaround, the user can click **Restart Now** in System Settings > General > Software Update. Their own password approves the install.

### Q: Why is an update I expected not being installed?

> If an MDM profile defers or blocks the update, Apple Software Update does not offer it, so the automation cannot see it. Check the deferral settings in your MDM.

### Q: Can I clear the token admin credentials after setup?

> You can, but you will need to enter them again before rerunning Create Mac Patch Service Account. The account automation needs them to repair the service account or reset its password.

## Changelog

### 2026-12-07

- Initial version of the document