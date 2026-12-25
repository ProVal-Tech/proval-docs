---
id: '60474702-18e6-4ab1-abbb-be5a700b1a0b'
slug: /60474702-18e6-4ab1-abbb-be5a700b1a0b
title: 'Set-AcrobatDefaultPdfHandler'
title_meta: 'Set-AcrobatDefaultPdfHandler'
keywords: ['acrobat', 'acrobat-reader', 'default-pdf', 'pdf-reader', 'default-app', 'file-association', 'default-app-associations']
description: 'Silently sets Adobe Acrobat or Acrobat Reader as the default PDF application for the users of a Windows computer.'
tags: ['adobe', 'configuration', 'gpo', 'mdm', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

Sets Adobe Acrobat or Acrobat Reader as the default application for PDF files, without showing anything to the user. It makes changes to the computer: it configures the Windows setting that controls default applications, and Windows applies it when users sign in.

**Key Features:**

- **One run per computer:** The setting stays on the computer, so new users are covered without a recurring schedule.
- **Works by join type:** The script detects whether the computer is domain joined, Entra joined or in a workgroup, and uses the method Windows supports for it.
- **Leaves Windows protections on:** It doesn't turn off the Windows protection for default applications or edit the protected registry keys.
- **Respects existing policies:** It stops without changing anything when another Group Policy or MDM policy already manages default applications.
- **Shows the result:** Every run returns the current default PDF application of each user.
- **Can be undone:** The `-Remove` switch removes the configuration.

## Requirements

- Windows PowerShell 5.1 or later.
- Windows 10, Windows 11, or Windows Server 2016 or later.
- Administrative privileges (SYSTEM context). Entra joined computers require SYSTEM.
- Adobe Acrobat or Acrobat Reader installed: the Continuous (DC) track, or the 2020 or 2017 Classic track.
- Network access to **ProVal's File Server** to download the Strapper module and its installer ([Install-PSGalleryModule.ps1](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)).

## Dependencies

- [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f)

## Payload Usage

Below are usage examples:

### Example 1

Sets Acrobat as the default PDF application every time a user signs in. If a user chooses another application, Acrobat is set again at the next sign-in.

```powershell
.\Set-AcrobatDefaultPdfHandler.ps1
```

### Example 2

Sets Acrobat as the default PDF application once per user. Users can choose another application afterwards and keep it.

```powershell
.\Set-AcrobatDefaultPdfHandler.ps1 -AllowUserChange
```

### Example 3

Removes the configuration made by this script. Users keep the default they have at that moment.

```powershell
.\Set-AcrobatDefaultPdfHandler.ps1 -Remove
```

## What Happens When You Run the Script

1. The script installs or updates the Strapper logging module.
2. It looks for the installed Adobe application. When both Acrobat and Acrobat Reader are registered on the computer, it chooses Acrobat. It stops when neither is installed.
3. It checks for a Group Policy or MDM policy that already manages default applications, and stops without changing anything when it finds one.
4. It detects how the computer is joined and configures the default PDF application with the matching method.
5. It returns the current default PDF application of each user.
6. Windows applies the change when each user next signs in.

You'll know it worked when a user signs out, signs back in, and PDF files open in Adobe. Running the script again then shows the same value under `ProgId` and `ExpectedProgId` for that user.

### Coverage by Join Type

| Computer | Existing users | New users | Method |
| -------- | -------------- | --------- | ------ |
| Domain joined or hybrid joined | Covered at the next sign-in | Covered | Computer policy `Set a default associations configuration file` |
| Entra joined | Covered at the next sign-in | Covered | MDM policy `ApplicationDefaults/DefaultAssociationsConfiguration`, set on the computer itself |
| Workgroup | **Not covered** | Covered | Windows default applications for new user profiles |

:::note

On workgroup computers, Windows doesn't offer a supported way to change the default application silently for existing users. These users have to select Adobe themselves in **Settings > Apps > Default apps**. The script lists them in its log.

:::

### When to Run the Script Again

The script doesn't need a recurring schedule. Run it again when:

- Adobe Acrobat or Acrobat Reader was installed after the script ran.
- Acrobat Reader was replaced with Acrobat, or Acrobat with Acrobat Reader.
- The computer was joined to Entra ID, or moved between a domain and Entra ID.
- You want to change between the default behavior and `-AllowUserChange`.
- You want to check the current default PDF application of each user.

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `AllowUserChange` | `-AllowUserChange` | Switch | False | False | Switch | Applies the default once per user instead of at every sign-in, so users can choose another application afterwards. Requires Windows 11 22H2 (build 22621) or later. Can't be combined with `Remove`. |
| `Remove` | `-Remove` | Switch | False | False | Switch | Removes the configuration made by this script. Defaults already applied to users are kept. Can't be combined with `AllowUserChange`. |

## Good to Know

- The change isn't immediate. Users have to sign out and sign back in. Locking the screen isn't enough.
- Users who have Acrobat Reader as their default are moved to Acrobat when both are registered on the computer. Check this first for users who only have an Acrobat Reader license.
- Don't delete the folder `%ProgramData%\_Automation\App\AcrobatDefaultPdfHandler`. Domain joined computers read the file in it at every sign-in, and `-Remove` needs it to undo the changes.
- Run the script with `-Remove` before you uninstall Adobe, so Windows no longer tries to set it as the default.
- Adobe describes an older Windows 10 issue on domain joined computers where a new user's first sign-in doesn't apply the default. It's applied from the second sign-in.
- Only the `.pdf` file type is changed. Other default applications stay as they are.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Adobe Acrobat or Acrobat Reader is not installed on this computer.` | No supported Adobe application was found. | Install Acrobat or Acrobat Reader, then run the script again. |
| `Another policy already manages default associations: <Path>. Add the .pdf association to that file instead.` | A Group Policy already sets default applications on this computer. | Add the `.pdf` association to the file named in the message. |
| `An MDM policy already manages default associations. Add the .pdf association to that policy instead.` | Intune or another MDM already sets default applications on this computer. | Add the `.pdf` association to that MDM policy. |
| `This computer is Entra joined. The script must run as SYSTEM to set the policy.` | The script ran as an administrator instead of SYSTEM. | Run the script as SYSTEM, for example through your RMM platform. |
| `AllowUserChange requires Windows 11 22H2 (build 22621) or later.` | The Windows version doesn't support this option. | Run the script without `-AllowUserChange`. |
| `Failed to configure the default PDF application. Reason: <Reason>` | Windows rejected the setting. | Check the reason in the message. Confirm that the script runs as SYSTEM, then run it again. |
| `Workgroup computer: existing users keep their current default. These users have to select Adobe in Settings > Apps > Default apps: <Users>` | Windows doesn't support this change for existing users on workgroup computers. | Ask the listed users to select Adobe in **Settings > Apps > Default apps**. New users are covered. |
| `Skipped a leftover profile entry without a registry hive: <SID> (<Path>).` | A deleted user profile left an entry behind in Windows. | No action needed. |
| A user is listed as `Unknown account (<Path>)` | The profile belongs to an account that can't be looked up, usually because it was deleted. | No action needed when the account no longer exists. |
| `ProgId` and `ExpectedProgId` are still different after the script ran | The user hasn't signed out and back in since the script ran. | Sign out fully, sign back in, then run the script again. |
| The default doesn't change after signing in again | Windows didn't apply the setting. | Open Event Viewer and check **Applications and Services Logs > Microsoft > Windows > Shell-Core > AppDefaults**. |

## Output

The script returns one entry per user:

| Field | What it shows |
| ----- | ------------- |
| `Username` | The user account. |
| `ProgId` | The user's current default PDF application, for example `Acrobat.Document.DC` for Acrobat, `AcroExch.Document.DC` for Acrobat Reader, `MSEdgePDF` for Microsoft Edge or `ChromePDF` for Google Chrome. `Not set` when the user has no default. |
| `ExpectedProgId` | The application the script configured. |
| `IsAdobeDefault` | `True` when the user's current default is Acrobat or Acrobat Reader. |

Example before the user signs in again:

```PlainText
Username     ProgId    ExpectedProgId      IsAdobeDefault
--------     ------    --------------      --------------
CONTOSO\jdoe MSEdgePDF Acrobat.Document.DC          False
```

Example after the user signs in again:

```PlainText
Username     ProgId              ExpectedProgId      IsAdobeDefault
--------     ------              --------------      --------------
CONTOSO\jdoe Acrobat.Document.DC Acrobat.Document.DC           True
```

With `-Remove`, the script returns nothing and writes the result to the log.

Configuration files:

- `%ProgramData%\_Automation\App\AcrobatDefaultPdfHandler\`

Log files (next to the script):

- `.\Set-AcrobatDefaultPdfHandler-log.txt`
- `.\Set-AcrobatDefaultPdfHandler-error.txt`

## Changelog

### 2026-12-25

- Initial version of the document