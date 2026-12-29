---
id: '82a6fa27-1893-46a2-b179-420fb9cc1caa'
slug: /82a6fa27-1893-46a2-b179-420fb9cc1caa
title: 'Install - DUOAuthForWinLogon - Datto'
title_meta: 'Install - DUOAuthForWinLogon - Datto'
keywords: ['duo', 'mfa', 'windows-logon', 'rdp', 'datto-rmm']
description: 'Installs, checks, monitors, and removes Duo Authentication for Windows Logon with Datto RMM.'
tags: ['datto', 'installation', 'alerting', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-24
---

## Purpose

This solution adds Duo multi-factor authentication to Windows logons and RDP connections on devices managed with Datto RMM. It installs and updates Duo Authentication for Windows Logon, on the devices you choose.

[Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) deploys Duo. [Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa) raises an alert when a deployment fails. [Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402) records the state of Duo on each device, and [Uninstall - DuoAuthForWinLogon](/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940) removes Duo when it is no longer needed.

**Platform:** `Datto RMM`

### Key Capabilities

- **Installation and updates** – One component installs Duo where it is missing and updates it where it is outdated.
- **Failure alerts** – A failed installation raises an alert that shows the reason. The alert can close by itself after a successful run.
- **Status on each device** – A user-defined field shows whether Duo is current, outdated, or missing, so you can filter and report on it.
- **Clean removal** – A separate component removes Duo silently and does not restart the device.

### Important Caveats & Behavior

- **Choose the targets carefully** – The installation component installs Duo on every device where it runs. Target only the devices that need Duo.
- **Test before the rollout** – A silent installation does not verify the Duo keys. Incorrect keys can block Windows logons. Install Duo on one test device first and sign in with it.
- **Options need to be confirmed** – Check on the test device that the options you selected, such as `FAILOPEN` and `RDPONLY`, took effect.
- **Fail open or fail closed** – `FAILOPEN` decides whether users can sign in when Duo is unreachable. The Duo default differs between versions, so always select a value.
- **Possible restart** – Installing Duo may require a restart, and the installation component does not suppress one. Use a maintenance window.
- **Secret key** – The secret key is stored as a site variable or entered as a component variable. It can be visible to people who can view the site settings or the job. It is masked in the job output and in the script logs.
- **What the alert covers** – The monitor reports failed installations only. It does not report Duo that is missing because the installation never ran, or Duo that has missing or incorrect keys.

## How It Works

1. The installation component reads the Duo keys from the component variables, or from the site variables when the component variables are blank.
2. It downloads the agnostic script, checks its hash and signature, and runs it.
3. The agnostic script compares the installed version with the latest version, and installs Duo when it is missing or outdated.
4. If a step fails, the reason is written to the job output and saved on the device.
5. The monitor reads the saved reason and raises an alert. After the next successful run, the monitor returns to `OK`.
6. The check component runs on its own schedule and writes the state of Duo to a user-defined field.

## Prerequisites

- A Duo account with an RDP application, and its integration key, secret key, and API hostname.
- Users enrolled in Duo before the rollout.
- Windows devices with PowerShell 5.1 and the Datto RMM agent.
- Access from the devices to `contentrepo.net`, `dl.duosecurity.com`, `duo.com`, and your Duo API hostname.
- Permission in Datto RMM to import components, create site variables, run jobs, and edit monitoring policies.
- One free user-defined field.

## Associated Content

### Script

| Name | Purpose |
|---|---|
| [Install-DuoAuthForWinLogon](/docs/810212d7-3608-4484-80fa-85dd23bc32ad) | Agnostic script that downloads, verifies, and installs Duo. The installation component runs it. |

### Components

| Name | Purpose |
|---|---|
| [Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1) | Installs or updates Duo on the devices where it runs. |
| [Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402) | Checks whether Duo is installed and current, and writes the result to a user-defined field. |
| [Uninstall - DuoAuthForWinLogon](/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940) | Removes Duo. Run it only when Duo is no longer needed. |

### Site Variables

These variables are optional. Use them to give each site its own Duo keys, instead of entering the keys in the job.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [DuoIKEY](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1#duo-keys) | Site | String | Integration key of the Duo RDP application. |
| [DuoSKEY](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1#duo-keys) | Site | String | Secret key of the Duo RDP application. |
| [DuoHOST](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1#duo-keys) | Site | String | Duo API hostname. |

### User-Defined Field (UDF)

| Name | Level | Type | Purpose |
|---|---|---|---|
| [Field selected in `usrUDF`](/docs/e835197f-1319-4f93-859d-672b5be27402#datto-variables) | Device | Text | Stores `UPTO DATE`, `OUTDATED`, `NOT PRESENT`, `UNKNOWN`, or `ERROR`. |

### Monitor

| Name | Type | Purpose |
|---|---|---|
| [Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa) | Component Monitor | Checks whether the last installation failed, at the interval set in the policy, and raises an alert with the reason. |

## Implementation

### Step 1: Import the components

Import the four components, and add each one to the `PVAL` group.

- [Component: Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1)
- [Component: Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402)
- [Component: Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa)
- [Component: Uninstall - DuoAuthForWinLogon](/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940)

### Step 2: Provide the Duo keys

Choose one of the following:

- **Site variables** – Create `DuoIKEY`, `DuoSKEY`, and `DuoHOST` on each site, and select them in the installation component. Use this when each site has its own Duo application, or when you schedule the installation.
- **Component variables** – Enter `IKEY`, `SKEY`, and `DUOHOST` each time you run the job.

See [Duo Keys](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1#duo-keys).

### Step 3: Choose the user-defined field

Choose a free user-defined field, and give it a clear name, such as `Duo Status`. Note its number.

- [Component: Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402)

### Step 4: Test on one device

Run the installation component on one test device. Provide the Duo keys as chosen in Step 2, and select a value for `FAILOPEN`. Sign in with Duo, and check the options you selected. Keep another way to access the device during the test.

- [Component: Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1)

### Step 5: Turn on the monitor

Add the monitor to a monitoring policy that targets the devices. Set the interval and the alert priority, and turn on auto-resolve.

- [Monitor: Monitor - DuoAuthInstallFailure](/docs/5b64ba90-9bb7-437e-ae34-ba35ee4f07fa)

### Step 6: Deploy and schedule

Run the installation component on the remaining devices that need Duo in a maintenance window. Schedule the check component, and set `usrUDF` to the number of the field from Step 3.

- [Component: Install - DuoAuthForWinLogon](/docs/28c27e50-70cd-4f4d-b2b8-856057bb24c1)
- [Component: Check - DuoAuthForWinLogon](/docs/e835197f-1319-4f93-859d-672b5be27402)

You'll know it worked when the user-defined field shows `UPTO DATE`, the monitor shows `OK`, and users are asked for Duo when they sign in.

## FAQ

### Q: The installation failed. What should I check?

> Read the reason in the alert or in the job output, then check the following:
>
> 1. All three Duo values are set, either in the component variables or in the site variables. Site variables must also be selected in the component.
> 2. The device can reach `contentrepo.net`, `dl.duosecurity.com`, and `duo.com`.
> 3. No other installation is running on the device.
> 4. The script log on the device: `C:\ProgramData\_Automation\Script\Install-DuoAuthForWinLogon\Install-DuoAuthForWinLogon-log.txt`

### Q: Does the monitor alert when Duo is missing?

> Only when an installation ran and failed. If the installation never ran, the monitor shows `NOT RUN`. Use the user-defined field to find devices that show `NOT PRESENT`.

### Q: Which keys are used when both the component and the site have values?

> The component variables. The site variables are used only when `IKEY`, `SKEY`, and `DUOHOST` are all blank in the job.

### Q: Does the solution detect missing or incorrect Duo keys?

> The installation fails and raises an alert when a key is missing. Incorrect keys, or keys that are later removed from the device, are not detected. Signing in with Duo is the way to confirm the keys.

### Q: What does `UNKNOWN` mean in the user-defined field?

> Duo is installed, but the device could not read the latest version from `dl.duosecurity.com`. Check the internet access of the device.

### Q: Why is the user-defined field not updated?

> Check that `usrUDF` is set to a number from 1 to 300 in the job. The Datto RMM agent also needs some time to upload the value.

### Q: How do I remove Duo?

> Remove the devices from every scheduled job or policy that installs Duo, then run [Uninstall - DuoAuthForWinLogon](/docs/bccd0f42-12eb-432e-8cce-13c4ad8ab940) on the devices. Run the check component afterward to update the user-defined field.

## Changelog

### 2026-12-24

- Initial version of the document