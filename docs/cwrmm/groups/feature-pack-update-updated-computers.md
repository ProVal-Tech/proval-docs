---
id: '72490aca-9d0d-47b9-88a9-437279e21d7a'
slug: /72490aca-9d0d-47b9-88a9-437279e21d7a
title: 'Feature Pack Update - Updated Computers'
title_meta: 'Feature Pack Update - Updated Computers'
keywords: ['windows', 'update', 'group', 'criteria', 'custom', 'field', 'install', 'failure', 'reboot', 'pending']
description: 'This document outlines the process to classify Windows 10 and 11 computers that are on the latest build version while still having values in associated custom fields. It includes dependencies, criteria setup, and group creation steps for effective management in ConnectWise RMM.'
tags: ['software', 'update', 'windows']
draft: false
unlisted: true
last_update:
  date: 2025-05-09
---

## Summary

This document explains how to classify Windows 10 and 11 computers that are already using the latest build version but still possess a value in any of the associated custom fields.

## Dependencies

- [CW RMM - Task - Feature Update Install With Tracking](/docs/5244ac77-6926-4902-a183-b4b2aac18e2b)
- [CW RMM - Custom Field - WinFeatUpgradeAttempts](/docs/58b312bd-f26c-4b05-ab92-c184520d05de)
- [CW RMM - Custom Field - Feature Update Reboot Pending](/docs/45e14854-ba83-4737-8264-b5cd809fca56)
- [CW RMM - Custom Field - Feature Update Install Failure](/docs/1c9abaeb-17f0-4a3b-86ee-953b5b713dc3)
- [CW RMM - Task - Feature Update Install with Tracking (Reset Custom Fields)](/docs/40144621-2d0b-4294-b5cb-cec356cf9d74)

## Group Details

**Group Type:** Dynamic

**Group Name:** Feature Pack Update - Updated Computers

**Description:** Categorize the Windows 10 and 11 computers that are already on the latest build version.

## Criteria

- Select `OS Build Number` for the criteria:
  - Contains any of `19045` and `22631` in the condition box.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_1.webp)

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_2.webp)

- Click the `Add Criteria` button to add another criterion.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_3.webp)

- Select `OS` for the criteria:
  - Contains any of `Microsoft Windows 10 and 11` for the condition.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_4.webp)

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_5.webp)

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_6.webp)

- Add an outer block by clicking the `Add Outer Block` button.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_7.webp)

- The main outer block should use AND and not OR.

- In the `Outer Block`, select the `Feature Update Install Failure` custom field for criteria:
  - Contains any of `Error` in the condition box.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_8.webp)

- Select the `Feature Update Reboot Pending` custom field for criteria, `Equal` for comparator, and type `True` in the condition box.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_9.webp)

- Add another criterion by clicking the `Add Criteria` button inside the outer block.

- Choose the `WinFeatUpgradeAttempts` custom field for criteria:
  - Contains any of the integers from 1 to 15 in the condition field. Enter each number individually, pressing Enter after each one: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_10.webp)

- Now, change the comparators from `AND` to `OR` inside the outer block.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_11.webp)

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_12.webp)

## Group Creation

Click the Save button to save the group.

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_13.webp)

![Image](../../../static/img/docs/72490aca-9d0d-47b9-88a9-437279e21d7a/image_14.webp)

## Changelog

### 2026-12-07

- Deprecated

### 2025-04-10

- Initial version of the document
