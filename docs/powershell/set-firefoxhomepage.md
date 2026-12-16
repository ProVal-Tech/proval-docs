---
id: '09a48350-5bd8-4d4a-8436-d1aa46bcd92e'
slug: /09a48350-5bd8-4d4a-8436-d1aa46bcd92e
title: 'Set-FirefoxHomepage'
title_meta: 'Set-FirefoxHomepage'
keywords: ['homepage', 'firefox', 'browser', 'configuration']
description: 'Documentation for the Set-FirefoxHomepage command to set and enforce the homepage in Firefox.'
tags: ['firefox', 'web-browser']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
Applies a homepage to Firefox.

## Usage
1. Sets up the JSON item.
2. Applies the JSON item to the Firefox file.

```powershell
.\Set-FirefoxHomepage.ps1 -Homepage "https://duckduckgo.com" -EnforceHomepageStartup
```
This command will set the homepage of Firefox to "https://duckduckgo.com" and configure the browser to display this homepage on startup.

## Parameters
| Parameter                   | Alias | Required | Default | Type   | Description                                                       |
|-----------------------------|-------|----------|---------|--------|-------------------------------------------------------------------|
| `Homepage`                  |       | True     |         | String | The URL to the desired homepage.                                 |
| `EnforceHomepageStartup`     |       | False    |         | Bool   | Sets the browser to display the homepage on startup.            |

## Output
Location of output for log, result, and error files.

```
.\Set-FirefoxHomepage-log.txt
```

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
