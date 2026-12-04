---
id: '01b02223-09a4-4bb5-82bc-5fc004d038b1'
slug: /01b02223-09a4-4bb5-82bc-5fc004d038b1
title: 'Remove Application'
title_meta: 'Remove Application'
keywords: ['remove', 'uninstall', 'application', 'software', 'bloatware', 'appx', 'ninjaone']
description: 'Silently uninstalls one or more applications, including built-in Windows bloatware, from Windows devices.'
tags: ['software', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-02
---

## Overview

Silently uninstalls one or more applications from a Windows device. It removes standard desktop applications and built-in Microsoft Store (AppX) apps, including bloatware that is not listed in Programs and Features. This automation runs the [Remove-Application](/docs/8230693f-cf73-479d-8279-d2ff54c4296e) script in NinjaOne.

Use it to remove unwanted or unapproved software from one device or many.

:::warning  
The automation removes every application you list, without asking for confirmation. Enter each name exactly as it appears in **Programs and Features**. If no application has that exact name, a partial name removes the first application whose name contains it. Test on one device before running it on many.  
:::

## Requirements

- Windows workstations and servers
- Run As: `System`
- PowerShell 5.1
- HTTPS access to `contentrepo.net` on every run

## Sample Run

![Image1](../../../static/img/docs/01b02223-09a4-4bb5-82bc-5fc004d038b1/image1.webp)

## Dependencies

- [Agnostic Script - Remove-Application](/docs/8230693f-cf73-479d-8279-d2ff54c4296e)

## Script Variables

| Name | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| `Applications to Remove` | String/Text | Yes | Blank | The applications to remove, separated by commas. Wrap a name in single quotes if the name contains a comma. |
| `Switch` | String/Text | No | Blank | Custom silent uninstall switches, one entry per application in the same order as the names. Wrap each entry in single quotes. Leave blank unless the default uninstall fails. |
| `Force` | Checkbox | No | Unchecked | Use it if the normal uninstall fails, closes the application and deletes its files, shortcuts, and registry keys. |

### Examples

| Goal | Applications to Remove | Switch | Force |
| ---- | ---------------------- | ------ | ----- |
| Remove one application | `Google Chrome` | | |
| Remove several applications | `Google Chrome, VMware Tools` | | |
| Remove an application whose name contains a comma | `'Contoso, Inc. Agent','VMware Tools'` | | |
| Remove a built-in Windows app | `Microsoft.BingWeather` | | |
| Use a custom switch for the second application only | `'VMware Tools','Google Chrome'` | `'','--uninstall --force-uninstall'` | |
| Force removal if the normal uninstall fails | `Google Chrome` | | Checked |

For a built-in Windows app, use the package name (for example, `Microsoft.BingWeather`), not the display name. The `Get-AppxPackage` PowerShell command lists package names. The app is removed for all users and is not reinstalled for new users.

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/remove-application.ps1)

## Output

- Activity Details
- Log files on the device, in `C:\ProgramData\_Automation\Script\Remove-Application`:
  - `Remove-Application-log.txt`
  - `Remove-Application-error.txt` (created only when a removal fails)

The automation is marked as failed when any application cannot be removed. The error details appear in the activity details.

You'll know it worked when the activity details show a success message for each application, and the application no longer appears in Programs and Features.

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `Missing application name`. | `Applications to Remove` is blank. | Enter at least one application name. |
| The activity says the application was removed, but it is still installed. | The name does not match any installed application. | Copy the exact name from Programs and Features and run the automation again. |
| The activity shows `All removal methods failed`. | The uninstaller needs a switch the automation does not try, or it stopped responding. | Enter the vendor's silent uninstall switch in `Switch`, or check `Force`. |
| The activity shows `No applicable registry object found`. | The application is registered as a Windows system component. This automation does not remove system components. | Remove the application with the vendor's uninstaller. |
| The activity shows `Invalid Signature`. | The script was changed after import. | Re-import the automation without editing the script. |
| The activity shows `Failed to retrieve approved thumbprints`. | The device cannot reach `contentrepo.net`. | Allow HTTPS traffic from the device to `contentrepo.net`. |
| The activity shows `A security application seems to have interrupted the script`. | Security software blocked the script. | Check the security software's logs and allow the script. |

## Changelog

### 2026-12-02

- Initial version of the document.
