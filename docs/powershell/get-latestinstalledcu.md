---
id: '81d82975-889b-49e4-b229-36d4f162a4ff'
slug: /81d82975-889b-49e4-b229-36d4f162a4ff
title: 'Get-LatestInstalledCU'
title_meta: 'Get-LatestInstalledCU'
keywords: ['cumulative', 'update', 'windows', 'patch']
description: 'Documentation for the Get-LatestInstalledCU command to retrieve the most recent cumulative update installed on the system.'
tags: ['update', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Description

Identifies the most recent Windows Cumulative Update (CU) installed on your system and its official release date. It matches your current OS build number against a structured dataset to instantly retrieve patch details. If your build is not in the dataset, such as a recent out-of-band update, it identifies the update from the machine itself.

## What you need

- **Administrator privileges** to read system update logs.
- **PowerShell 5.1** or later.
- A supported operating system:
  - Windows 10 or Windows 11
  - Windows Server 2016, 2019, 2022, or 2025
- **HTTPS access** to:
  - `contentrepo.net`, for the Strapper logging module
  - `api.datafornerds.io`, for the update history dataset

## Check your latest update

Use this script to verify patch compliance, audit fleet health, or generate system reports.

1. Open PowerShell as an Administrator.
2. Run the script:

   ```powershell
   .\Get-LatestInstalledCU.ps1
   ```

3. Review the returned object to confirm your KB article ID and release date.

**You'll know it worked when** you see a formatted summary of your latest Cumulative Update, including the `KBid` and `ReleaseDate`.

**Example output:**

```text
LastInstalledCU : 2026-07-18 KB5121768 July Cumulative Update
OSBuild         : 10.0.26200.8893
ReleaseDate     : 2026-07-18
KBid            : KB5121768
Title           : 2026-07-18 Cumulative Update for Windows (OS Build 26200.8893) (KB5121768)
```

## Update history dataset

The script relies on a machine-readable update history dataset to map build numbers to KB articles.

- **Default URL**: `https://api.datafornerds.io/v2/microsoft/windows-update-history.json`
- **Offline Support**: The dataset is cached locally on your machine. If the download fails, the script uses this cached file.
- **Builds missing from the dataset**: The script finds the KB from the update packages and update history on the machine. `ReleaseDate` then shows the date the update was installed, not the date Microsoft released it.
- **Customization**: Point the script to an internal mirror using the `-UpdateHistoryUrl` parameter if you prefer to host the dataset internally.

## Troubleshooting

- **`ReleaseDate` shows the install date**: The dataset on the machine does not include your build, usually because the download is blocked. Allow HTTPS access to `api.datafornerds.io` and run the script again.
- **`KBid` and `LastInstalledCU` are empty**: The dataset on the machine does not include your build, and Windows has no usable record of the update. Allow HTTPS access to `api.datafornerds.io` and run the script again. If they are still empty, check that the latest update finished installing.
- **`The underlying connection was closed`**: A firewall or security application is usually blocking `contentrepo.net`. Allow HTTPS access to it and run the script again.
- **Unsupported OS**: The script only supports operating systems that receive modern Cumulative Updates from Microsoft.

## Changelog

### 2026-12-31

- Fixed an older update being reported when the installed update, such as an out-of-band release, was missing from the cached dataset.
- The script now identifies the installed update from the machine when it is missing from the dataset. If it cannot, `KBid` and `LastInstalledCU` are left empty instead of showing an older update.
- Fixed the local lookup for Windows versions delivered by an enablement package, such as Windows 11 25H2 and Windows 10 22H2, and for hotpatches.
- Added the required network access.

### 2026-12-16

- Updated Strapper module installation method

### 2026-08-10

- Replaced web-scraping logic with a fast, cached JSON dataset lookup.
- Added local Windows Update Agent and CBS log fallbacks for offline reliability.
- Simplified documentation to focus on practical usage and outcomes.

### 2025-04-10

- Initial version of the document.
