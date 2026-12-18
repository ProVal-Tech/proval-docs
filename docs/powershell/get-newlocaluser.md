---
id: 'bf4e1dbe-fa6a-48f5-8434-4d6933fa2616'
slug: /bf4e1dbe-fa6a-48f5-8434-4d6933fa2616
title: 'Get-NewLocalUser'
title_meta: 'Get-NewLocalUser'
keywords: ['new', 'local', 'user', 'account']
description: 'Documentation for the Get-NewLocalUser command to get newly added local users since the last run of the script.'
tags: ['security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
Gets newly added users since the last run of the script.

## Requirements
- Run as administrator
- PowerShell v5

If the script has not been run previously, the user data is saved to the table and the script exits. If a new user is detected from a previous run, it returns the new users (if any).

```powershell
.\Get-NewLocalUser.ps1
```

## Output

### Log Files
- .\Get-NewLocalUser-log.txt

### Tables
- Get-NewLocalUser_log
- Get-NewLocalUser_users

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
