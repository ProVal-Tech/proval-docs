---
id: 'ad1fa082-a18e-4451-8948-5ae3cddc1097'
slug: /ad1fa082-a18e-4451-8948-5ae3cddc1097
title: 'SVE_Last_Run'
title_meta: 'SVE_Last_Run'
keywords: ['software', 'winget', 'update', 'run-time', 'status', 'endpoint']
description: 'Endpoint-level local time of the last Software Version Enforcement [Winget] task run. Written by the task.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Holds the local time of the last run of the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task on the endpoint, as `yyyy-MM-dd HH:mm:ss`. Written by the task together with [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) and [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9).

The task writes it after every completed run, manual runs and the daily settings reads included, so it is rarely more than a day old on an online endpoint of the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)
- [Custom Field: SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411)
- [Custom Field: SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Last_Run | Endpoint-level local time of the last Software Version Enforcement [Winget] task run. Written by the task. | `Endpoint` | `Text Box` | Filled in by the Software Version Enforcement [Winget] task. Do not edit. |  | `Yes` |

## Creation Process

### Step 1

Navigate to `Settings` ➞ `Custom Fields`  

### Step 2

Locate the `Add Field` button on the right-hand side of the screen and click on it.  

## Step 3

The `Add new custom field` dialog box will occur

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

## Completed Custom Field

![Image](../../../static/img/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097/sve_cwrmm1.webp)

## Changelog

### 2026-12-15

- Initial version of the document
