---
id: 'ffac4670-f9ec-4896-8338-78c92669ee53'
slug: /ffac4670-f9ec-4896-8338-78c92669ee53
title: 'Remove-PowerPlan'
title_meta: 'Remove-PowerPlan'
keywords: ['remove', 'powerplan', 'configuration', 'energy']
description: 'Documentation for the Remove-PowerPlan command to remove a specified Power Plan from the computer.'
tags: ['performance', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description

Removes the specified Power Plan from the computer.

## Requirements

The Power Plan should exist on the computer.

## Usage

- The script expects a mandatory parameter `Name`, which specifies the desired Power Plan's name.
- Retrieves a list of available Power Plans using `powercfg /list`.
- Creates an array of Power Plans, including their names, GUIDs, and active status.
- Verifies if the specified Power Plan (`Name`) exists in the array of available Power Plans.
- If the specified Power Plan exists, retrieves its GUID.
- Attempts to remove the Power Plan using `powercfg /delete $planGUID`.
- Handles errors and exceptions during the removal process.

Removes the `Balanced` Power Plan from the computer.

```powershell
PS C:> .\Remove-PowerPlan.ps1 -Name 'Balanced'
```

## Parameters

| Parameter         | Alias | Required  | Default   | Type      | Description                                    |
| ----------------- | ----- | --------- | --------- | --------- | ---------------------------------------------- |
| `Name`            |       | True      |           | String    | Name of the existing Power Plan to be removed. |

## Output

- .\Remove-PowerPlan-log.txt
- .\Remove-PowerPlan-Error.txt

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
