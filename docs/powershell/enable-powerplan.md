---
id: 'a8da2d1c-395e-49ce-b612-75acc9176f3b'
slug: /a8da2d1c-395e-49ce-b612-75acc9176f3b
title: 'Enable-PowerPlan'
title_meta: 'Enable-PowerPlan'
keywords: ['enable', 'powerplan', 'profile', 'configuration']
description: 'Documentation for the Enable-PowerPlan command to set the specified Power Plan as the active Power Profile.'
tags: ['performance', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description

Sets the specified Power Plan as the active Power Profile.

## Requirements

Ensure that the specified Power Plan is present on the computer before executing the script.

## Usage

- The script expects a mandatory parameter `Name`, which specifies the desired Power Plan's name.
- Retrieves a list of available Power Plans using `powercfg /list`.
- Creates an array of Power Plans, including their names, GUIDs, and active status.
- Verifies if the specified Power Plan (`Name`) exists in the array of available Power Plans.
- If the specified Power Plan exists, retrieves its GUID.
- Attempts to set the identified Power Plan as the active Power Profile using `powercfg /setactive`.
- Logs success or failure messages based on whether the Power Plan activation was successful.

Sets the `High Performance` Power Plan as the active Power Profile.

```powershell
PS C:> .\Enable-PowerPlan.ps1 -Name 'High Performance'
```

## Parameters

| Parameter         | Alias | Required  | Default   | Type      | Description                                                                |
| ----------------- | ----- | --------- | --------- | --------- | -------------------------------------------------------------------------- |
| `Name`            |       | True      |           | String    | Specifies the name of the Power Plan to be set as the active Power Profile. |

## Output

- .\\Enable-PowerPlan-Log.txt
- .\\Enable-PowerPlan-Error.txt

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
