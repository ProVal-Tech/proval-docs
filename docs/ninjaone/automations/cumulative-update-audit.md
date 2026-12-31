---
id: '4b49b89f-51f8-4f6b-9f1e-28b8f9800991'
slug: /4b49b89f-51f8-4f6b-9f1e-28b8f9800991
title: 'Cumulative Update Audit'
title_meta: 'Cumulative Update Audit'
keywords: ['Cumulative', 'Update', 'Audit']
description: 'This Script validate the full version of the OS and compares it with Microsoft database of Windows Cumulative Updates to identify which cumulative update the device has. The data is then formatted and stored in the Custom Field.'
tags: ['compliance', 'patching', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Overview

Identifies the Windows Cumulative Update installed on a device and checks whether it is older than a set number of days. The result is stored in a custom field. This automation runs the [Get-LatestInstalledCU](/docs/81d82975-889b-49e4-b229-36d4f162a4ff) script in NinjaOne.

## Requirements

- Windows 10, Windows 11, or Windows Server 2016, 2019, 2022, or 2025
- Run As: `System`
- PowerShell 5.1
- HTTPS access to:
  - `contentrepo.net`, on every run. The automation stops if the device cannot reach it.
  - `api.datafornerds.io`, for official release dates. If the device cannot reach it, the audit still runs, but it can use the date the update was installed instead.

## Sample Run

`Play Button` > `Run Automation` > `Script`  
![SampleRun1](../../../static/img/docs/b97b3d2c-ecc6-42ff-9236-36b14765c9b7/samplerun1.webp)

![Image2](../../../static/img/docs/4b49b89f-51f8-4f6b-9f1e-28b8f9800991/Image2.webp)

## Dependencies

- [Agnostic Script - Get-LatestInstalledCU](/docs/81d82975-889b-49e4-b229-36d4f162a4ff)
- [Custom Field - cPVAL Cumulative Update Audit Status](/docs/a7c72ccd-b604-4d7f-aefe-3fd5393d7f01)
- [Group - cPVAL Cumulative Update Older than threshold Days](/docs/577bdd4f-439e-4462-aac8-184b6b6d40a6)
- [Solution - Cumulative Update Audit](/docs/72aee984-4fb3-4a1a-9df3-8b12b726f967)

## Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| Threshold Days | 75 | Integer | No | 75 | Integer | The age, in days, at which the installed Cumulative Update is reported as `Failed`. |
| Custom Field Name | cpvalCumulativeUpdateAuditStatus | String/Text | No | | String/Text | The name of the custom field that stores the result. Leave blank to use `cpvalCumulativeUpdateAuditStatus`. |

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/cumulative-update-audit.ps1)

## Output

- Activity Details  
![Image1](../../../static/img/docs/4b49b89f-51f8-4f6b-9f1e-28b8f9800991/Image1.webp) 
- Custom Field   
![Image3](../../../static/img/docs/4b49b89f-51f8-4f6b-9f1e-28b8f9800991/Image3.webp)

The result starts with one of these values:

| Result | Meaning |
| ------ | ------- |
| `Success. CU Newer than 75 Days` | The installed Cumulative Update is newer than the threshold. |
| `Failed. CU Older than 75 Days` | The age of the installed Cumulative Update has reached the threshold. |
| `Unknown. Installed CU could not be identified` | The update or its date could not be found on the device. |

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| The activity shows `Failed to retrieve approved thumbprints`, and the custom field keeps its previous result. | The device cannot reach `contentrepo.net`. | Allow HTTPS traffic from the device to `contentrepo.net` and run the automation again. |
| The date in the result is the date the update was installed. | The device cannot reach `api.datafornerds.io`. | Allow HTTPS traffic from the device to `api.datafornerds.io` and run the automation again. |
| The result starts with `Unknown`. | The device cannot reach `api.datafornerds.io`, and Windows has no usable record of the installed update. | Allow HTTPS traffic from the device to `api.datafornerds.io` and run the automation again. If the result does not change, check that the latest update finished installing. |
| The activity shows `Invalid Signature`. | The script was changed after import. | Re-import the automation without editing the script. |
| The activity shows `A security application seems to have interrupted the script`. | Security software blocked the script. | Allow the script in the security software and run the automation again. |

## Changelog

### 2026-12-31

- Fixed an older update being reported for devices with a recent out-of-band update that could not download the latest update history.
- The script now verifies the hash and the code signature of the [Get-LatestInstalledCU](/docs/81d82975-889b-49e4-b229-36d4f162a4ff) script before running it. Devices need access to `contentrepo.net` on every run.
- The script now reports `Unknown` when the installed update cannot be identified. Previously, it reported `Success`.
- The automation now shows as failed when the result cannot be stored in the custom field.

### 2026-03-29

- The script previously used exit codes (exit 0 / exit 1) to indicate the monitoring status based on CU age. These exit codes have been removed to prevent potential conflicts with RMM or monitoring systems interpreting the script as a failure when it completes successfully.
- Removed the exit code block; the script now reports status via the Custom Field output only.

### 2026-01-07

- The script was failing due to an issue with the download method. We resolved this by updating the agnostic download method in the NinjaRMM ps1 and verified that it now works as expected.

### 2025-08-13

- Initial version of the document
