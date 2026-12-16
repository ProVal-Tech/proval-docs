---
id: '8c68f90b-3bd8-4c83-9383-f939460f36df'
slug: /8c68f90b-3bd8-4c83-9383-f939460f36df
title: 'Clear-ChromiumHomepage'
title_meta: 'Clear-ChromiumHomepage'
keywords: ['clear', 'homepage', 'chromium', 'browser']
description: 'Documentation for the Clear-ChromiumHomepage command to clear enforced homepages in Chromium-based browsers.'
tags: ['chrome', 'setup', 'web-browser']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
Clears enforced homepages in Chromium-based browsers.

## Usage
1. Reads the `$Target` parameter and prepares a list of registry keys to edit.
2. Removes specific registry keys that enforce homepage selection, new tab page control, and session restoration.
3. Validates that the registry keys either did not exist or were successfully removed.

```powershell
.\\Clear-ChromiumHomepage.ps1 -Target 'Chrome','Edge'
```
Removes enforced homepages in Chrome and Edge. After running, user configuration of browser homepages will be available.

## Parameters
| Parameter | Alias | Required | Default | Type     | Description                                                                           |
| --------- | ----- | -------- | ------- | -------- | ------------------------------------------------------------------------------------- |
| `Target`  |       | False    | All     | String[] | The target type(s) of Chromium-based browser(s) to remove homepage enforcement for.  |

## Output
`.\\Set-ChromiumHomepage-log.txt`

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
