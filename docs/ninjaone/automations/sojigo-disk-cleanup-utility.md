---
id: '1e293384-a9e1-4d51-96e7-815b555e58e6'
slug: /1e293384-a9e1-4d51-96e7-815b555e58e6
title: 'SojiGo (Disk Cleanup Utility)'
title_meta: 'SojiGo (Disk Cleanup Utility)'
keywords: ['sojigo', 'soji', 'disk-cleanup', 'drive', 'space', 'ninjaone']
description: 'Downloads, verifies and runs SojiGo to free up drive space on Windows devices with the arguments set in the Arguments script variable, then writes the files removed and the space freed to the cPVAL Soji Result custom field.'
tags: ['disk', 'disk-cleanup', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Overview

The **SojiGo (Disk Cleanup Utility)** automation frees up drive space on Windows devices by running the [SojiGo](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df) drive cleaner. It downloads SojiGo when needed, confirms the file is genuine, and runs a cleanup with the arguments in the `Arguments` script parameter. It then writes the number of files removed and the space freed to the [cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0) custom field.

Run it on demand on a device that is low on space, or add it to a scheduled task or policy for regular cleanups. With no changes, it runs a light, patch-safe cleanup of drive C. See [Default arguments](#default-arguments).

:::note  
Keep `--csv` in the arguments. The custom field is filled from the summary report SojiGo saves, and SojiGo only saves reports when `--csv` is passed. Without it, the field says `No summary CSV found`.  
:::

:::warning  
SojiGo deletes files and folders. Test new arguments with `--dry-run` first, and take care with `--days` below 7, `--purge-downloads`, `--empty-recyclebin`, `--clean-winsxs` and `--all`. See [Locations to handle with care](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df#locations-to-handle-with-care).  
:::

## Requirements

- Windows 10, Windows Server 2016 or newer, 64-bit (x64 or ARM64)
- Run As: `System`
- PowerShell 5.1
- Internet access to `https://contentrepo.net`, to download SojiGo and the approved certificate thumbprints
- The [cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0) custom field, with **Automation** permission set to `Read/Write`

## How It Works

1. **Choose the arguments.** The automation uses the `Arguments` script variable when it contains at least one SojiGo option that starts with `--`. Otherwise, it uses the [default arguments](#default-arguments). Activity Details shows which one was used, for example `Arguments used from the Arguments runtime variable`.
2. **Check the arguments.** The automation reads the arguments as plain text and never runs them. If it finds a variable, an expression or a quote typed wrong, it stops before SojiGo runs and says why. See [Using the Arguments variable](#using-the-arguments-variable).
3. **Get SojiGo.** SojiGo is kept in `C:\ProgramData\_Automation\App\SojiGo`. A new copy is downloaded only when the stored copy is missing or out of date, and ARM64 devices get the ARM64 version.
4. **Verify SojiGo.** The digital signature of SojiGo is checked against the approved ProVal certificates before every run. The automation stops if the check fails.
5. **Run the cleanup.** SojiGo runs with the chosen arguments. Activity Details shows the last 20 lines of its output, any error output, and the result:

   | Exit Code | Result | Activity Details shows |
   | --------- | ------ | ---------------------- |
   | `0` | Completed successfully, or there was nothing to clean. | `[PASS] SojiGo completed successfully.` |
   | `2` | Completed, but a cleanup component failed: a Disk Cleanup task, the recycle bin, WinSxS cleanup or cleanmgr. | `[WARNING] SojiGo completed, but a cleanup component reported a failure.` |
   | Any other, usually `1` | Did not run: an argument is invalid, another copy of SojiGo is running, or no valid drives were found. | `[FAIL] SojiGo stopped with exit code 1.` |

6. **Update the custom field.** The automation reads SojiGo's summary report and writes the result to [cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0).

## Default Arguments

The `Arguments` variable is already filled in with these arguments. The automation also falls back to them when the variable is empty, or has no option that starts with `--`.

```plaintext
--drives C --days 21 --csv --log-retention-days 60 --exclude-path 'C:\Windows\SoftwareDistribution\Download' --exclude-volumecache 'Temporary Files,Recycle Bin,Update Cleanup'
```

With these arguments, SojiGo:

- Cleans drive C only, removing files older than 21 days from its [default cleanup folders](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df#what-sojigo-cleans-by-default).
- Saves CSV reports, so the custom field is updated, and keeps 60 days of earlier reports.
- Leaves the Windows Update download cache untouched, so RMM patching is not affected.
- Leaves recycle bins untouched and keeps the ability to uninstall installed updates.
- Runs no optional cleaner, so user Downloads folders, WinSxS and cleanmgr are left alone.

## Using the Arguments Variable

When you run the automation, the `Arguments` box is already filled in with the [default arguments](#default-arguments). Leave it as it is, or replace it with your own.

### Steps

1. Start from the default arguments or one of the [examples](#examples) below.
2. Add, change or remove options. Every option, with examples, is listed in [SojiGo arguments](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df#arguments).
3. Keep `--csv` so the custom field is updated.
4. Add `--dry-run` and run the automation. Nothing is deleted. Read Activity Details to see what would be cleaned and how much space would be freed.
5. Remove `--dry-run` and run the automation again to clean up for real.

:::note  
A dry run also updates the custom field. Run the real cleanup afterwards so the field shows what was actually freed.  
:::

### How to Type the Arguments

Type the arguments as you would type them after `SojiGo.exe` in PowerShell.

| To write | Type it like this |
| -------- | ----------------- |
| A simple value | `--drives C --days 21` |
| More than one drive | `--drives C,D` |
| A switch, which takes no value | `--csv` or `--dry-run`, not `--dry-run true` |
| A value with spaces, commas, `\|` or `;` | Wrap it in single quotes: `--exclude-volumecache 'Temporary Files,Recycle Bin'` |
| A single quote inside a value | Type it twice: `--exclude-path 'D:\Mary''s Files'` |
| A `$` sign inside a value | Wrap it in single quotes: `--exclude-path 'C:\$Recycle.Bin'` |
| A value in double quotes | Only when the value has no `$` sign: `--exclude-volumecache "Temporary Files,Recycle Bin"` |

Keep these rules in mind:

- **Use the long option names.** Arguments with no option that starts with `--` are ignored and the default arguments are used instead. For example, `-d D -y 30 -c` falls back to the default, while `--drives D --days 30 --csv` is used.
- **Quote values that contain spaces.** Without quotes, `--exclude-volumecache Temporary Files` is split into two values and SojiGo stops with exit code `1`.
- **Type values, not variables.** Variables and expressions, such as `$env:SystemDrive` or `$(Get-Date)`, are not supported. The automation stops and names the part it could not read.
- **Line breaks are fine.** They are treated as spaces, so long arguments can be split across lines.

### Examples

**Preview a cleanup of drive C without deleting anything:**

```plaintext
--drives C --days 21 --csv --dry-run
```

**Clean drive D and keep files from the last 30 days:**

```plaintext
--drives D --days 30 --csv
```

**Clean drives C and D, leaving the Windows Update download cache alone:**

```plaintext
--drives C,D --days 21 --csv --exclude-path 'C:\Windows\SoftwareDistribution\Download'
```

**Clean only drives with less than 15% or less than 20 GB free.** This suits a daily schedule, since drives with enough space are skipped:

```plaintext
--min-free-percent 15 --min-free-gb 20 --days 21 --csv --exclude-path 'C:\Windows\SoftwareDistribution\Download'
```

**Leave more than one folder untouched.** Separate the paths with a comma inside one pair of single quotes:

```plaintext
--drives C,D --days 21 --csv --exclude-path 'C:\Windows\SoftwareDistribution\Download,D:\Backups'
```

**Exclude a folder whose name contains a single quote.** Type the single quote twice:

```plaintext
--drives D --days 21 --csv --exclude-path 'D:\Mary''s Files'
```

**Also clean `.log` files older than 30 days in `MyApp\Logs` on each drive.** The value contains `|`, so it is wrapped in single quotes. See [Path format](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df#path-format):

```plaintext
--drives C --days 21 --csv --systempaths 'MyApp\Logs|\.log$|30'
```

**Skip the Windows Disk Cleanup tasks and run only SojiGo's own file cleanup:**

```plaintext
--drives C --days 21 --csv --skip-volumecaches
```

**Clean users' Downloads folders, removing files older than 90 days.** Get the user's or client's agreement first:

```plaintext
--drives C --days 90 --csv --purge-downloads --exclude-path 'C:\Windows\SoftwareDistribution\Download'
```

**Run every cleaner on a device that is critically low on space.** This empties recycle bins, cleans Downloads folders and removes the ability to uninstall updates:

```plaintext
--drives C --days 30 --csv --all
```

## Sample Run

**Default cleanup:** run the automation with the `Arguments` box left as it is.

| Script Variable | Value |
| --------------- | ----- |
| Arguments | `--drives C --days 21 --csv --log-retention-days 60 --exclude-path 'C:\Windows\SoftwareDistribution\Download' --exclude-volumecache 'Temporary Files,Recycle Bin,Update Cleanup'` |

![Image1](../../../static/img/docs/1e293384-a9e1-4d51-96e7-815b555e58e6/image1.webp)

**Preview a cleanup:** add `--dry-run` to see what would be cleaned. Nothing is deleted.

| Script Variable | Value |
| --------------- | ----- |
| Arguments | `--drives C --days 21 --csv --dry-run` |

![Image2](../../../static/img/docs/1e293384-a9e1-4d51-96e7-815b555e58e6/image2.webp)

**Your own arguments:** clean drive D and keep files from the last 30 days.

| Script Variable | Value |
| --------------- | ----- |
| Arguments | `--drives D --days 30 --csv` |

![Image3](../../../static/img/docs/1e293384-a9e1-4d51-96e7-815b555e58e6/image3.webp)

## Parameters

| Name | Calculated Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | --------------- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| Arguments | arguments | `--drives D --days 30 --csv` | Any [SojiGo arguments](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df#arguments), typed as described in [How to type the arguments](#how-to-type-the-arguments) | False | The [default arguments](#default-arguments) | String/Text | SojiGo arguments for this run. Include `--csv` so the custom field is updated. Leave empty to use the default arguments. |

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0) | Device | Text | Result of the last cleanup: when it ran, how many files were removed and how much space was freed. Written by this automation and by [Soji (Disk Cleanup Utility)](/docs/ef289b50-fe18-4114-93d0-680437f7c480). |

The custom field holds one of these values. The time is the device's local time.

```plaintext
Soji last run (12/03/2026 08:00) - Results: Removed 56103 files, returned 14.44 GB to the device.
Soji last run (12/03/2026 08:00) - Results: No summary CSV found, check Soji logs for details.
```

The second value means SojiGo saved no summary report. Add `--csv` to the arguments, or check the SojiGo output in Activity Details if SojiGo did not run.

## Troubleshooting

| Activity Details shows | Cause | Fix |
| ---------------------- | ----- | --- |
| `Arguments used from the built-in low-impact default` when you typed your own arguments | The arguments have no option that starts with `--`, for example only short names such as `-d D`. | Use the long option names, such as `--drives D`. |
| `Failed to read the SojiGo arguments. Make sure each single quote is typed twice.` | A quote is not closed, usually a single quote inside a value typed once. | Type a single quote inside a value twice: `'D:\Mary''s Files'`. |
| `Failed to read the SojiGo arguments. Wrap values that contain spaces, commas, \| or ;` | A `\|` or `;` is outside quotes. | Wrap the value in single quotes: `--systempaths 'MyApp\Logs\|\.log$\|30'`. |
| `Variables and expressions are not supported` | The arguments contain a variable or expression, such as `$env:SystemDrive`, or a `$` inside double quotes. | Type the actual value, and wrap values that contain `$` in single quotes. |
| `[FAIL] SojiGo stopped with exit code 1.` | SojiGo rejected an argument, such as an unknown option, a value after a switch or a protected folder, or another copy of SojiGo is running. | Read the SojiGo output above that line for the exact reason. |
| `Failed to retrieve approved thumbprints` or `Failed to download SojiGo.exe` | The device cannot reach `https://contentrepo.net`. | Allow access to `https://contentrepo.net` and run the automation again. |


## Dependencies

- [Custom Field: cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0)
- [Application: SojiGo](/docs/6b7cbccd-c62f-457a-a97e-0b861b27b9df)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/sojigo-disk-cleanup-utility.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL Soji Result](/docs/0d8c8069-8883-4135-b322-da61e1a932e0)
- SojiGo logs and reports in `C:\ProgramData\_Automation\App\SojiGo\SojiGoLogs`
- Full SojiGo output in `C:\ProgramData\_Automation\App\SojiGo\SojiGo-output.txt` and error output in `C:\ProgramData\_Automation\App\SojiGo\SojiGo-error-output.txt`

## Changelog

### 2026-12-03

- Initial version of the document
