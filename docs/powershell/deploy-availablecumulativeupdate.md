---
id: '080f6d84-4eaf-40ed-8305-1d5d9341dcb0'
slug: /080f6d84-4eaf-40ed-8305-1d5d9341dcb0
title: 'Deploy-AvailableCumulativeUpdate'
title_meta: 'Deploy-AvailableCumulativeUpdate'
keywords: ['cumulative', 'update', 'windows', 'patch', 'reboot', 'repair']
description: 'Automates the process of ensuring a Windows system is running the latest cumulative update (CU).'
tags: ['update', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Overview

The `Deploy-AvailableCumulativeUpdate.ps1` script automates the process of ensuring a Windows system is running the latest cumulative update (CU). It performs compatibility checks, repairs Windows Update functionality if necessary, and installs the latest CU while adhering to support lifecycle policies. This script is particularly useful for maintaining system security and stability by keeping Windows systems up-to-date.

## Requirements

- **PowerShell Version**: Requires PowerShell 5.0 or later.
- **Operating System**: Windows 10 or higher.
- **Administrative Privileges**: The script must be run as an administrator.
- **Internet Access**: Required to download the helper scripts and the Strapper module from ProVal's File Server, the OS lifecycle information from `content.provaltech.com`, and the `PSWindowsUpdate` module from the PowerShell Gallery.
- **Modules**:
  - `Strapper` is installed at the version approved by ProVal, from ProVal's File Server, when the installed version is older. It is not installed from the PowerShell Gallery.
  - `PSWindowsUpdate` is installed or updated from the PowerShell Gallery.

## Dependencies

- [Get-LatestCumulativeUpdate](/docs/81d82975-889b-49e4-b229-36d4f162a4ff)
- [Repair-WindowsUpdate](/docs/39345bfd-d9e2-4e68-9d7a-3e8b443140cc)

## Process

1. **Compatibility Check**: Verifies that the operating system is Windows 10 or higher.
2. **Preferences Configuration**: Configures PowerShell preferences for silent operation and secure communication.
3. **Strapper Module Management**: Installs the approved version of the `Strapper` module from ProVal's File Server when the installed version is older.
4. **Retrieve Latest Installed CU**: Runs a helper script to retrieve information about the latest installed cumulative update.
5. **Retrieve OS Support End Date**: Fetches OS lifecycle data to determine if the system is still supported. A cumulative update cannot be installed on an End Of Life (EOL) machine.
6. **Windows Update Repair**: Runs [Repair-WindowsUpdate](/docs/39345bfd-d9e2-4e68-9d7a-3e8b443140cc) to repair Windows Update functionality if necessary.
7. **Install Latest CU**: Installs or updates the `PSWindowsUpdate` module, checks for available cumulative updates and installs them if found.
8. **Reboot Handling**: Reboots the system if the `-Reboot` parameter is specified or logs a message advising a manual reboot.

### Helper Script Verification

Each helper script is kept in its own folder under `C:\ProgramData\_Automation\Script\` and checked against the hash published for it on ProVal's File Server before it runs:

- A local copy that matches the published hash is reused.
- Otherwise the helper script is downloaded again and checked once more.
- When the published hash cannot be read, or the download still does not match, the copy is deleted and the script logs an error and stops. No unverified copy is run.

:::note
No permissions are granted on these folders, because the helper scripts run as SYSTEM from them. Earlier versions gave Everyone full control of the `Repair-WindowsUpdate` folder. This version no longer does, and permissions already on the folder are left in place.
:::

## Payload Usage

The script can be executed with or without parameters depending on the desired functionality.

### Example 1

Retrieve detailed information about the operating system and the latest installed cumulative update without performing any updates or repairs.

```PowerShell
.\Deploy-AvailableCumulativeUpdate.ps1 -Get
```

### Example 2

Install the latest cumulative update and reboot the system to complete the installation.

```PowerShell
.\Deploy-AvailableCumulativeUpdate.ps1 -Reboot
```

### Example 3

Install the latest cumulative update without rebooting the system.

```PowerShell
.\Deploy-AvailableCumulativeUpdate.ps1
```

## Parameters

| Parameter | Alias | Required | Default | Type   | Description                                                              |
| --------- | ----- | -------- | ------- | ------ | ------------------------------------------------------------------------ |
| `Get`     |       | False    |         | Switch | Retrieves detailed information about the OS and the latest installed CU. |
| `Reboot`  |       | False    |         | Switch | Reboots the system after installing the latest cumulative update.        |

## Output

- `.\Deploy-AvailableCumulativeUpdate-log.txt`
- `.\Deploy-AvailableCumulativeUpdate-error.txt`

## Changelog

### 2026-12-16

- Updated Strapper module installation method
- The helper scripts are now checked against their published hash before they run. The script stops when a helper script cannot be verified.
- Everyone is no longer given full control of the `Repair-WindowsUpdate` folder. Permissions already on the folder are left in place.

### 2025-04-24

- Initial version of the document
