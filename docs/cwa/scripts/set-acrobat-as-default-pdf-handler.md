---
id: 'a1725b9a-63da-4e13-ac91-8cb163a88ae8'
slug: /a1725b9a-63da-4e13-ac91-8cb163a88ae8
title: 'Set Acrobat As Default PDF Handler'
title_meta: 'Set Acrobat As Default PDF Handler'
keywords: ['acrobat', 'acrobat-reader', 'default-pdf', 'pdf-reader', 'default-app', 'file-association', 'automate']
description: 'ConnectWise Automate implementation of the agnostic script Set-AcrobatDefaultPdfHandler. Silently sets Adobe Acrobat or Acrobat Reader as the default PDF application for the users of a Windows computer.'
tags: ['adobe', 'configuration', 'gpo', 'mdm', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-29
---

## Summary

This is the ConnectWise Automate implementation of the agnostic script [Set-AcrobatDefaultPdfHandler](/docs/60474702-18e6-4ab1-abbb-be5a700b1a0b). It sets Adobe Acrobat or Acrobat Reader as the default application for PDF files, without showing anything to the user.

The change applies when each user next signs in. One successful run per computer is enough, because new users are covered as well.

| Computer | Existing users | New users |
| -------- | -------------- | --------- |
| Domain joined or hybrid joined | Covered at the next sign-in | Covered |
| Entra joined | Covered at the next sign-in | Covered |
| Workgroup | **Not covered.** They have to select Adobe in **Settings > Apps > Default apps**. | Covered |

**File Path:** `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler-CWA.ps1`

The script writes this signed implementation file and runs it in 64-bit PowerShell. The implementation downloads the agnostic script from ProVal's content repository, and runs it only when it matches its published SHA-256 hash and is signed with an approved ProVal certificate.

## Requirements

- Windows 10, Windows 11, or Windows Server 2016 or later.
- Windows PowerShell 5.1.
- Adobe Acrobat or Acrobat Reader installed: the Continuous (DC) track, or the 2020 or 2017 Classic track.
- Network access to `contentrepo.net`.
- No Group Policy or MDM policy that already manages default applications.

## Dependencies

- [PowerShell: Set-AcrobatDefaultPdfHandler](/docs/60474702-18e6-4ab1-abbb-be5a700b1a0b)

## Sample Run

**Example 1:** Run the script without parameters. Acrobat is set as the default PDF application.  Users can't permanently change it, because any change is reset the next time they sign in.

![Image](../../../static/img/docs/a1725b9a-63da-4e13-ac91-8cb163a88ae8/image.webp)

**Example 2:** Set `AllowUserChange` to `1`. This sets Adobe as the default only once, at the user's next sign-in. After that, users can choose another application and their choice is kept.

![Image](../../../static/img/docs/a1725b9a-63da-4e13-ac91-8cb163a88ae8/image-1.webp)

**Example 3:** Set `Remove` to `1`. The configuration is removed, and users keep the default they have at that moment.

![Image](../../../static/img/docs/a1725b9a-63da-4e13-ac91-8cb163a88ae8/image-2.webp)

## User Parameters

| Name | Required | Example | Description |
| ---- | -------- | ------- | ----------- |
| `AllowUserChange` | False | `1` | `1` sets the default once per user, so users can choose another application afterwards. Requires Windows 11 22H2 (build 22621) or later. Leave blank or set to `0` to set it at every sign-in. |
| `Remove` | False | `1` | `1` removes the configuration made by this script. PDF files still open in Adobe until the user selects another application in **Settings > Apps > Default apps**.  |

:::note

Don't set both parameters to `1`. The script stops without changing anything when both are `1`, or when a value other than `1`, `0` or blank is entered.

:::

## Global Variables

| Name | Value | Accepted Values | Description |
| ---- | ----- | --------------- | ----------- |
| Debug | `False` | `False`, `True` | When `True`, enables informational logging; when `False` (default), informational logs are suppressed to avoid adding entries to the `h_scripts` table. Set to `True` to assist with troubleshooting. |
| ScriptEngineEnableLogger | `False` | `False`, `True` | When `True`, enables final (success/failure) logging; when `False` (default), these logs are suppressed to avoid adding entries to the `h_scripts` table. Set to `True` to assist with troubleshooting. |

## Variables

| Name | Description |
| ---- | ----------- |
| ProjectName | `Set-AcrobatDefaultPdfHandler` |
| WorkingDirectory | `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler` |
| ScriptPath | `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler-CWA.ps1` |
| PSOut | The output of the PowerShell script. It contains `Success:` only when the run succeeded. |

## Recommended Use

- Run the script once on the Windows computers that have Adobe Acrobat or Acrobat Reader installed. A recurring schedule isn't needed.
- Run it again on a computer when Adobe was installed after the last run, when Acrobat Reader and Acrobat replaced each other, or when the computer was joined to Entra ID or moved between a domain and Entra ID.
- Check first whether users who only have an Acrobat Reader license should be moved to Acrobat. When both are registered on the computer, the script chooses Acrobat.
- To check the result, run the script again after the users have signed out and back in. `ProgId` and `ExpectedProgId` match for users whose default was changed.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Invalid value '<Value>' for <Parameter>. Use 1, 0 or leave it blank. Nothing was changed.` | A user parameter holds something other than `1`, `0` or blank. | Correct the parameter and run the script again. |
| `AllowUserChange and Remove cannot both be 1. Nothing was changed.` | Both parameters were set to `1`. | Set only one of them. |
| `Failed to retrieve approved thumbprints.` or `Failed to read the published SHA256 of the script` | The computer can't reach `contentrepo.net`. | Allow access to `contentrepo.net` and check that security software isn't blocking it. |
| `Invalid Signature` | The code signature of the implementation or the agnostic script couldn't be verified. | Run the script again. If it still fails, contact ProVal support. |
| `Adobe Acrobat or Acrobat Reader is not installed on this computer.` | No supported Adobe application was found. | Install Acrobat or Acrobat Reader, then run the script again. |
| `Another policy already manages default associations` or `An MDM policy already manages default associations` | A Group Policy, Intune or another MDM already sets default applications on this computer. | Add the `.pdf` association to that policy instead. |
| `Workgroup computer: existing users keep their current default.` | Windows doesn't support this change for existing users on workgroup computers. | Ask the listed users to select Adobe in **Settings > Apps > Default apps**. |
| The run succeeded, but a user still opens PDF files in another application | The user hasn't signed out and back in since the run. | Ask the user to sign out fully and sign back in. |

For other messages, see [Troubleshooting](/docs/60474702-18e6-4ab1-abbb-be5a700b1a0b#troubleshooting) in the PowerShell script document.

## Output

- Script log, which shows the log lines of the run, including how the computer is joined, and the current default PDF application of each user. A run without a `Success:` line failed.
- Script files on the endpoint:
  - `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler-CWA.ps1`, the signed script that Automate saves and runs
  - `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler.ps1`, the agnostic script it downloads
- Log files on the endpoint:
  - `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler-log.txt`
  - `C:\ProgramData\_Automation\Script\Set-AcrobatDefaultPdfHandler\Set-AcrobatDefaultPdfHandler-error.txt`
- Configuration files on the endpoint, which must not be deleted:
  - `C:\ProgramData\_Automation\App\AcrobatDefaultPdfHandler\`

## Changelog

### 2026-12-29

- Initial version of the document.