---
id: 'dd28b731-7fbc-4345-8d0b-6875df1d5658'
slug: /dd28b731-7fbc-4345-8d0b-6875df1d5658
title: 'Install Windows App'
title_meta: 'Install Windows App'
keywords: ['windows', 'application', 'windows-app']
description: 'This script installs Windows App and creates a shortcut on the Desktop of the logged in user. '
tags: ['windows', 'application', 'software']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Summary

This script installs Windows App and creates a shortcut on the Desktop of the logged in user.

**NOTE:** User must be logged on to the computer to run this script.

## Scripts Path

- `C:\ProgramData\_automation\App\Winget\Install-Winget.ps1`  
- `C:\ProgramData\_Automation\Script\WindowsApp\Create-WindowsAppShortcut.ps1`  

## Sample Run

Execute the script with SetEnvironment = 1, to import the required EDFs.  
![Sample Run 1](../../../static/img/docs/e076294e-fe39-44be-9e03-d620431744a3/image_1.webp)

Normal execution of the script  
![Sample Run 2](../../../static/img/docs/e076294e-fe39-44be-9e03-d620431744a3/image_2.webp)

## Dependencies

- [Solution: Install Windows App](/docs/0d8c4619-b666-44ec-93b1-2d00e4632865)

## User Parameter

| Name            | Example                                      | Required | Description                                                                                                                                                                |
|-----------------|----------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SetEnvironment   | 1 | False    | Set it to 1, to import the required EDFs. It is needed to run with SetEnvironment = 1, just after importing the script. |

## EDFs

| Name           | Level  | Type  | Tab | Description             |
|-----------------|--------|--------|----------|-----------------------------------------------------------------------|
| Windows App | Client | Checkbox | Software | Flag this EDF to enable Auto deployment of `Windows App` for Windows Workstations ![EDF](../../../static/img/docs/e076294e-fe39-44be-9e03-d620431744a3/image3.webp) |
| Exclude Windows App | Location | Checkbox | Exclusions | Flag this EDF to exclude the location from `Windows App` auto-deployment solution ![EDF](../../../static/img/docs/e076294e-fe39-44be-9e03-d620431744a3/image4.webp) |
| Exclude Windows App | Computer | Checkbox | Exclusions | Flag this EDF to exclude the computer from `Windows App` auto-deployment solution ![EDF](../../../static/img/docs/e076294e-fe39-44be-9e03-d620431744a3/image5.webp) |

## Output

- Script Log

## Changelog

### 20267-01-01

- Updated the shortcut creation to target 'C:\Windows\explorer.exe' with the 'shell:AppsFolder\MicrosoftCorporationII.Windows365_8wekyb3d8bbwe!Windows365' argument, so the desktop shortcut resolves the app by its application ID and survives Windows App updates instead of breaking on the versioned install path.
- Added icon handling so the shortcut keeps the genuine Windows App icon: the script stages a copy of the installed 'Windows365.exe' in its own execution directory (C:\ProgramData\_Automation\Script\WindowsApp) and points the shortcut's IconLocation at that stable copy, with fallbacks to the installed executable path and then the default icon if staging is not possible.
- Added package validation that fails the script with a clear error when the Windows App package is not installed for any user, and reports a summary of the created shortcut (target, arguments, icon source, removed shortcuts) on success.

### 2026-04-06

- Code signed PowerShell script
- Updated the downloadUrl for both 7zr.exe and 7z.7z

### 2026-03-16

- Signed the PowerShell scripts used by this script.

### 2026-01-20

- The agnostic for the script had bugs related to Invoke-WebRequest and was throwing incorrect DISM Error When Adding "Provisioned" Package. After the agnostic got fixed, the automate implementation was updated to fix the failures.

### 2025-12-17

- Initial version of the document
