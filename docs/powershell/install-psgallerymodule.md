---
id: '858fa597-2e08-4da4-ad6d-27ca62858547'
slug: /858fa597-2e08-4da4-ad6d-27ca62858547
title: 'Install-PSGalleryModule'
title_meta: 'Install-PSGalleryModule'
keywords: ['install', 'install-module', 'install-strapper', 'update-module', 'strapper', 'powershell-gallery']
description: 'Installs or updates a PowerShell module without using Install-Module, and removes its older versions.'
tags: ['windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-11
---

## Overview

This script installs or updates a PowerShell module without using `Install-Module`. ProVal scripts use it to install the [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f) module, and it can install any other module published on the PowerShell Gallery. It makes changes to the machine: it installs the module for all users and removes the module's older versions.

**Key Features:**

- **Works where Install-Module is blocked:** It doesn't need PowerShellGet or the NuGet provider, and it doesn't create the temporary DLL files that some security products block.
- **Approved Strapper version:** Strapper is installed from ProVal's File Server at the version ProVal has approved. The download is checked against its published SHA-256 hash before anything is installed.
- **Newest release for other modules:** Other modules are installed from the PowerShell Gallery at their newest release. Prerelease versions are skipped.
- **One version on disk:** Older versions of the module are removed every time the script runs.

## Requirements

- Windows PowerShell 5.1 or later.
- Administrative privileges (SYSTEM context).
- Network access to **ProVal's File Server** to install Strapper.
- Network access to [www.powershellgallery.com](https://www.powershellgallery.com) to install any other module.
- .NET Framework 4.7.2 or later to load Strapper 1.8.0 or later. See [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f).

## Payload Usage

Below are usage examples:

### Example 1

Installs or updates Strapper to the version approved by ProVal.

```powershell
.\Install-PSGalleryModule.ps1 -Name 'Strapper'
```

### Example 2

Installs or updates another module to its newest release on the PowerShell Gallery.

```powershell
.\Install-PSGalleryModule.ps1 -Name 'PSWindowsUpdate'
```

## What Happens When You Run the Script

1. The script checks which version of the module is installed.
2. It finds the version to install. For Strapper, that's the version approved by ProVal. For any other module, it's the newest release on the PowerShell Gallery.
3. If the installed version is the same or newer, the script skips to step 6.
4. It downloads the module package. For Strapper, it checks the package against its published SHA-256 hash first, and reuses a copy already on the machine when the hash matches.
5. It installs the module to `%ProgramFiles%\WindowsPowerShell\Modules\<ModuleName>\<Version>`.
6. It removes the module's older versions from that folder.

You'll know it worked when `Get-Module -Name <ModuleName> -ListAvailable` shows the new version.

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `Name` | `Strapper` | The name of a module on the PowerShell Gallery | True | | String | The module to install or update. |

## Good to Know

- The script must run elevated, because it installs the module for all users. Run as a standard user, it stops with `Failed to create <ModuleName> module directory at <Path>. Reason: <Reason>`.
- The script never installs a newer Strapper than the version ProVal has approved. A newer version that's already installed is left in place.
- Older versions of the module are removed, so scripts that need an older version of the same module won't find it anymore.
- The downloaded package is kept in `%ProgramData%\_Automation\App\<ModuleName>`. When the script runs elevated, it limits that folder so only SYSTEM and Administrators can change it. If security software blocks this change, the script continues.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Failed to read the approved Strapper version from <URL>/Strapper.json. Reason: <Reason>` | The machine can't reach ProVal's File Server. | Check that the machine can reach ProVal's File Server over HTTPS, then run the script again. |
| `Failed to read the published SHA-256 hash for the Strapper package from <URL>. Reason: <Reason>` | The machine can't reach ProVal's File Server. | Check that the machine can reach ProVal's File Server over HTTPS, then run the script again. |
| `The downloaded Strapper package for version <Version> does not match the SHA-256 hash published at <URL>. Nothing was installed.` | The download was changed or cut off on the way. | Run the script again. If it keeps happening, contact ProVal support. |
| `The Strapper package contains version <Version>, not version <Version>. Nothing was installed.` | The package on ProVal's File Server was being updated. | Run the script again later. If it keeps happening, contact ProVal support. |
| `Failed to query PowerShell Gallery for available <ModuleName> versions. Reason: <Reason>` | The machine can't reach the PowerShell Gallery. | Check that the machine can reach `www.powershellgallery.com` over HTTPS, then run the script again. |
| `Failed to resolve a release version for <ModuleName> from the PowerShell Gallery feed. No plain numeric version entry was returned.` | The module name is wrong, or the module only has prerelease versions. | Check the module name on the PowerShell Gallery. |
| `Failed to download <ModuleName> package zip for version <Version>. Reason: <Reason>` | The download was blocked or interrupted. | Check network access and security software, then run the script again. |
| `Failed to create <Path> for the <ModuleName> package. Reason: <Reason>` | The script couldn't create the download folder. | Check that the script runs elevated and that security software allows writing to `%ProgramData%\_Automation`. |
| `Failed to create <ModuleName> module directory at <Path>. Reason: <Reason>` | The script isn't running elevated. | Run the script as SYSTEM or as an administrator. |
| `Failed to extract <ModuleName> package zip to target directory. Reason: <Reason>` | Security software blocked the extracted files, or the disk is full. | Check security software and free disk space, then run the script again. |

## Output

The script doesn't write log files. It shows an error when something fails and stays silent when it succeeds.

The module is installed to:

- `%ProgramFiles%\WindowsPowerShell\Modules\<ModuleName>\<Version>\`

## Changelog

### 2026-12-11

- Strapper is now installed from ProVal's File Server at the version approved by ProVal, and checked against its published SHA-256 hash.
- Older versions are now removed on every run, not only after an update.
- Added the Key Features, What Happens When You Run the Script, Good to Know and Troubleshooting sections.

### 2025-05-29

- Initial version of the document
