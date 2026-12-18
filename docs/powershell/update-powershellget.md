---
id: '2d70b4e9-8f4b-44f5-9a12-24a1ca67e9e2'
slug: /2d70b4e9-8f4b-44f5-9a12-24a1ca67e9e2
title: 'Update-PowerShellGet'
title_meta: 'Update-PowerShellGet'
keywords: ['update', 'powershellget', 'installation', 'nuget']
description: 'Documentation for the Update-PowerShellGet command to install or update PowerShellGet to the latest version available in the PowerShell Gallery.'
tags: ['installation', 'software', 'update']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
Installs or updates PowerShellGet to the latest version available in the PowerShell Gallery.

## Requirements
- PowerShell v5
- Desktop edition of PowerShell

## Usage
- If the NuGet package provider is not installed, it will be installed.
- Sets PSGallery as a trusted repository.
- Installs or updates PowerShellGet.

```powershell
.\Update-PowerShellGet.ps1
```

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
