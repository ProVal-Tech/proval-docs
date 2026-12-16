---
id: 'be77cc20-d07b-4cbd-b762-cb20913860b9'
slug: /be77cc20-d07b-4cbd-b762-cb20913860b9
title: 'Set-Wallpaper'
title_meta: 'Set-Wallpaper'
keywords: ['wallpaper', 'desktop', 'background', 'image']
description: 'Documentation for the Set-Wallpaper command to set the active desktop wallpaper for all users.'
tags: ['windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description

Sets the active desktop wallpaper for all users.

Nothing in `C:\ProgramData\_Automation` is granted to standard users or run as a user. The script copies the image and a small user-level script into each user's profile, and the wallpaper is applied from there.

## Requirements

- Must be run as an Administrator (SYSTEM via RMM)
- PowerShell v5+
- Internet access to ProVal's File Server for the Strapper module. The version approved by ProVal is installed from there after a hash check, not from the PowerShell Gallery.
- Internet access to the host of `-Uri` when the image is a URL.

## Usage

The script has two primary modes: Set and Reset.

### Set Mode

In set mode, the wallpaper is set based on the URI passed into the script via the `-Uri` parameter.

1. The image is copied or downloaded to `C:\ProgramData\_Automation\Script\Set-Wallpaper`. An image on ProVal's File Server is checked against its published hash first. When the hash cannot be read, or the download does not match, the script stops and does not use a copy already on the device.
2. The image and a small user-level script are copied into `AppData\Local\_Automation\Script\Set-Wallpaper` in every user's profile.
3. Each user's wallpaper is pointed at the copy in their profile. For users who are signed in, a one-time scheduled task applies it straight away, as that user, without elevation.

If `-Enforce` is passed, two scheduled tasks are created in the `\_automation\` task folder, so the wallpaper is applied at every logon, including for users who sign in for the first time later:

| Task | Runs as | When | What it does |
| ---- | ------- | ---- | ------------ |
| `Set Wallpaper - Stage` | SYSTEM | At every logon | Copies the image and the user-level script into the profile of every signed-in user |
| `Set Wallpaper` | The local Users group, without elevation | One minute after logon | Applies the wallpaper from the copies in the profile of the user who signed in |

### Reset Mode

In reset mode, the wallpaper for all users is reset to the last known wallpaper, and any scheduled tasks or policies are removed. Enter reset mode by passing the `-Reset` parameter.

1. Removes the `Set Wallpaper` and `Set Wallpaper - Stage` tasks and the wallpaper policy.
2. For every user, looks up the last wallpaper they used. When there is none, the Windows default wallpaper is used, and downloaded when that file is missing.
3. Applies that wallpaper as the user, through a one-time scheduled task.

:::note
No permissions are granted to standard users on `C:\ProgramData\_Automation\Script\Set-Wallpaper`. Earlier versions gave Everyone full control of the user-level script and the wallpaper images; this version no longer does, and permissions already on those files are left in place.
:::

### Examples

Sets the target image as the wallpaper for all users.

```powershell
.\Set-Wallpaper.ps1 -Uri 'C:\Users\Public\Pictures\generic-background.jpg'
```

Downloads the image from the remote server and sets it as the current wallpaper for all users. Creates the scheduled tasks that set the wallpaper on each user login.

```powershell
.\Set-Wallpaper.ps1 -Uri 'https://www.nerdchefs.com/wp-content/uploads/2020/07/generic-background.jpg' -Enforce
```

Resets every user to their last wallpaper and removes enforcement.

```powershell
.\Set-Wallpaper.ps1 -Reset
```

## Parameters

| Parameter | Required | Default | Type       | Description |
| --------- | -------- | ------- | ---------- | ----------- |
| `Uri`     | True     |         | System.URI | The local path or URL to the image file to set as the wallpaper. Must end with the file name of the image, for example `.bmp`, `.gif`, `.jpg`, `.png` or `.tif`. An image on ProVal's File Server is checked against its published hash. |
| `Enforce` | False    | False   | Switch     | Creates the scheduled tasks that copy the files and set the wallpaper of each user that logs into the machine. |
| `Reset`   | False    | False   | Switch     | Resets each user's wallpaper to their last used wallpaper and removes enforcement. |

## Output

`PSCustomObject`

Returns the registry settings edited by the script.

Log files:

- `.\Set-Wallpaper-log.txt`
- `.\Set-Wallpaper-error.txt`
- `C:\ProgramData\_Automation\Script\Set-Wallpaper\Copy-WallpaperUserFile-log.txt` and `Copy-WallpaperUserFile-error.txt` (written by the `Set Wallpaper - Stage` task)

Files written:

- `C:\ProgramData\_Automation\Script\Set-Wallpaper\`: the image and the helper scripts
- `AppData\Local\_Automation\Script\Set-Wallpaper\` in every user's profile: the image and the user-level script

## Changelog

### 2026-12-16

- Updated Strapper module installation method
- The wallpaper is now applied from copies of the image and the user-level script in each user's profile, as that user without elevation. Nothing in `ProgramData` is run by the user.
- Everyone is no longer given full control of the user-level script and the wallpaper images. Permissions already on those files are left in place.
- `-Enforce` now creates two tasks: `Set Wallpaper - Stage`, which copies the files into the profile at logon, and `Set Wallpaper`, which applies the wallpaper one minute after logon.
- Images on ProVal's File Server are checked against their published hash, and the script stops when the check fails.
- Added a `-Reset` example and the log and file locations.

### 2025-04-10

- Initial version of the document
