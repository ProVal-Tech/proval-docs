---
id: '56a1dcde-9ea9-4974-a47f-1d1efd1d7792'
slug: /56a1dcde-9ea9-4974-a47f-1d1efd1d7792
title: 'Install ChatGPT Desktop'
title_meta: 'Install ChatGPT Desktop'
keywords: ['chatgpt', 'chatgpt-desktop', 'openai', 'install-chatgpt']
description: 'Installs the ChatGPT desktop app for all users on a Windows device, directly from OpenAI.'
tags: ['application', 'installation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Summary

Installs the ChatGPT desktop app for all users on a Windows device. The app is downloaded directly from OpenAI, so neither winget nor the Microsoft Store app is needed.

If ChatGPT is already installed for all users, the script makes no changes.

**Notes:**

- The download is over 800 MB, so the script can take several minutes to finish.
- Users who are signed in during the install may need to sign out and back in before ChatGPT appears in the Start menu.

**Reference:** [OpenAI Windows deployment guide](https://learn.chatgpt.com/docs/enterprise/windows-deployment)

## Sample Run

![Image](../../../static/img/docs/56a1dcde-9ea9-4974-a47f-1d1efd1d7792/image1.webp)

## Global Variables

| Name | Value | Accepted Values | Description |
| ---- | ----- | --------------- | ----------- |
| ScriptEngineEnableLogger | `False` | `False`, `True` | When `True`, enables final (success/failure) logging; when `False` (default), these logs are suppressed to avoid adding entries to the `h_scripts` table. Set to `True` to assist with troubleshooting. |


## Output

- Script Log

## Changelog

### 2026-12-31

- Initial version of the document
