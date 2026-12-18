---
id: 'd53bd821-ed9a-4779-8113-2994eaa7197c'
slug: /d53bd821-ed9a-4779-8113-2994eaa7197c
title: 'Set-DisplayScaling'
title_meta: 'Set-DisplayScaling'
keywords: ['display', 'scaling', 'resolution', 'windows']
description: 'Documentation for the Set-DisplayScaling command to set custom display scaling for Windows machines.'
tags: ['windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
Set custom display scaling for Windows machines.

## Requirements
- Windows OS
- PowerShell 5

## Usage
1. Set the registry path.
2. Calculate the display scale value.
3. Modify the `LogPixels` and `Win8DpiScaling` registry keys with the calculated value and enable DPI scaling.

To set the custom display scaling, use the following command:

```powershell
.\Set-DisplayScaling.ps1 -Scale '150'
```

## Parameters

| Parameter         | Alias | Required | Validate Set        | Type  | Description                         |
| ----------------- | ----- | -------- | ------------------- | ----- | ------------------------------------|
| `Scale`           |       | True     | 100, 125, 150, 175, 200 | Int32 | Percentage to set the display scale |

## Output
- `.\Set-DisplayScaling-log.txt`
- `.\Set-DisplayScaling-Error.txt`

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
