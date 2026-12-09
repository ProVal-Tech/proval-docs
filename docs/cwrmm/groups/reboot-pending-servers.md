---
id: 'd6235892-7f62-4a75-83ef-c6c01cc43898'
slug: /d6235892-7f62-4a75-83ef-c6c01cc43898
title: 'Reboot Pending Servers'
title_meta: 'Reboot Pending Servers'
keywords: ['reboot', 'servers', 'windows', 'dynamic', 'group', 'endpoint']
description: 'This document outlines the configuration and details for the Reboot Pending Servers group within ConnectWise RMM. It specifies the criteria for detecting supported Windows servers that require a reboot and the dependencies necessary for its functionality.'
tags: ['reboot', 'windows']
draft: false
unlisted: true
last_update:
  date: 2025-08-18
---

## Summary

This group contains the server endpoints where a reboot is pending. It detects only supported Windows servers, specifically 2016, 2019, and 2022. It only works when the Reboot Prompter Solution is activated and `Auto_RebootPendingCheck` custom field is enabled on servers.

## Dependencies

- [CW RMM - Custom Fields - Reboot Prompter](/docs/7876f32c-a5ec-4b58-9f7e-b60b710e19d5)
- [Solution - Reboot Prompter](/docs/5b376f62-e977-4feb-b523-b133d2ef5722) 

## Details

| Group Name                 | Group Type | Description                                                                                                                                                                                                                                                                                                                                                                         |
|----------------------------|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Reboot Pending Servers      | Dynamic Group                          | This group contains the server endpoints where a reboot is pending. It detects only supported Windows servers, specifically 2016, 2019, and 2022, and it only works when the Reboot Prompter Solution is activated.                                                                                                                                                                 |

## Group Creation

### 1. Create Dynamic Groups:

![Create Dynamic Groups](../../../static/img/docs/9be930d0-0f3e-40c2-8135-3a77e59a1e9e/image_1.webp)

### 2. Reboot Pending Servers

![Reboot Pending Servers](../../../static/img/docs/9be930d0-0f3e-40c2-8135-3a77e59a1e9e/image_2.webp)

**Criteria:**

- `Auto_RebootPendingCheck` custom field equals `True`.
- The agent `Available` equals `True`.
- The `OS` contains any of `Windows 2016`, `Windows 2019`, or `Windows 2022`.
- The `Exclude reboot` custom field equals `False`.

## Changelog

### 2026-12-07

- Deprecated

### 2025-04-10

- Initial version of the document
