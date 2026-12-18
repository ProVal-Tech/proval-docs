---
id: '4ea14239-be98-4460-a57b-04f383c88700'
slug: /4ea14239-be98-4460-a57b-04f383c88700
title: 'Update-WinRE'
title_meta: 'Update-WinRE'
keywords: ['winre', 'windows-recovery-environment', 'cve-2024-20666', 'kb5034957', 'safe-os', 'bitlocker', 'recovery']
description: 'Patches the Windows Recovery Environment (WinRE) for CVE-2024-20666, the BitLocker security feature bypass, by adding the Safe OS dynamic update for the operating system build.'
tags: ['bitlocker', 'patching', 'recovery', 'security', 'vulnerability', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Overview

Patches the Windows Recovery Environment (WinRE) for CVE-2024-20666, a BitLocker security feature bypass. The script follows the approach Microsoft published in [KB5034957](https://support.microsoft.com/en-us/topic/kb5034957-updating-the-winre-partition-on-deployed-devices-to-address-security-vulnerabilities-in-cve-2024-20666-0190331b-1ca3-42d8-8a55-7fc406910c10). It picks the Safe OS dynamic update for the operating system build, downloads it, and adds it to the WinRE image.

The script only needs to succeed once per machine. After a successful patch it records the result in the registry, and later runs exit without making changes.

## Requirements

- Windows PowerShell 5 or later, running as SYSTEM or as an administrator.
- One of the supported builds:

  | Operating system | Build | Package |
  | ---------------- | ----- | ------- |
  | Windows 10 21H2 and 22H2 | 19044, 19045 | KB5034232 |
  | Windows 11 21H2 | 22000 | KB5034236 |
  | Windows 11 22H2 and 23H2 | 22621, 22631 | KB5036567 |
  | Windows Server 2022 and Azure Local 22H2 | 20348, 20349 | KB5034235 |
  | Windows Server, version 23H2 | 25398 | KB5034229 |

  A build that is not in this table is left alone.

- Internet access to:
  - ProVal's File Server, for the Strapper module. The version approved by ProVal is installed after a hash check, not from the PowerShell Gallery.
  - The Microsoft Update Catalog download servers (`catalog.s.download.windowsupdate.com` and `catalog.sf.dl.delivery.mp.microsoft.com`), for the patch package.
- A WinRE image that `ReAgentc.exe` can mount.

## Process

1. **Earlier run check:** When the registry shows that WinRE was already patched by this script, it exits without changes.
2. **Package selection:** Picks the package for the operating system build from the table under **Requirements**. When the build has no package, the script exits without changes.
3. **Download:** Downloads the package to `C:\ProgramData\_Automation\App\Update-WinRE`.
4. **Mount:** Mounts the WinRE image in a folder under `C:\ProgramData\_Automation\Script\Update-WinRE` that only SYSTEM and Administrators can change. An image left mounted by an interrupted run is discarded first.
5. **Patch level check:** Compares the version of the WinRE boot loader (`winload.efi`) in the image with the first version that carries the fix:

   | Build | Operating system | Fixed revision |
   | ----- | ---------------- | -------------- |
   | 10240 | Windows 10, version 1507 | 20400 |
   | 14393 | Windows 10, version 1607 | 6610 |
   | 17763 | Windows 10, version 1809 | 5322 |
   | 19041 | Windows 10, version 2004 and later | 3920 |
   | 20348 | Windows Server 2022 and Azure Local 22H2 | 2201 |
   | 22000 | Windows 11, version 21H2 | 2710 |
   | 22621 | Windows 11, versions 22H2 and 23H2 | 3000 |
   | 25398 | Windows Server, version 23H2 | 640 |

   - When the image already has the fix, the script records success and discards the mounted image without changes.
   - Otherwise it adds the package to the image and cleans up the image.
6. **Save:** Checks the boot loader version again and saves the image. When saving fails, the script stops with an error.
7. **BitLocker:** When BitLocker protects the system drive with a TPM based protector, the script turns WinRE off and on again, so BitLocker trusts the new image.
8. **Result:** Records success in the registry, so later runs exit at step 1.
9. **Cleanup:** Removes the mount folder. The downloaded package stays in `C:\ProgramData\_Automation\App\Update-WinRE`.

:::note
When mounting WinRE, adding the package or cleaning up the image fails, or the image still lacks the fix after the patch, the error is logged, the mounted image is discarded and success is not recorded. The next run tries again.
:::

## Payload Usage

Downloads the package for the operating system build and patches WinRE.

```powershell
.\Update-WinRE.ps1
```

Uses `D:\Temp\WinRE` for both the downloaded package and the mount folder.

```powershell
.\Update-WinRE.ps1 -WorkDir 'D:\Temp\WinRE'
```

## Parameters

| Parameter | Required | Default | Type | Description |
| --------- | -------- | ------- | ---- | ----------- |
| `WorkDir` | False | | String | Folder used for both the downloaded package and the WinRE mount folder. When omitted, the package goes to `C:\ProgramData\_Automation\App\Update-WinRE` and the mount folder to `C:\ProgramData\_Automation\Script\Update-WinRE`. |

## Output

- `.\Update-WinRE-log.txt`
- `.\Update-WinRE-error.txt`

Registry value set after a successful patch:

- `HKLM\SOFTWARE\Microsoft\PushButtonReset\WinREPathScriptSucceed_CVE_2024_20666` = `1`

## Changelog

### 2026-12-16

- Initial version of the document
