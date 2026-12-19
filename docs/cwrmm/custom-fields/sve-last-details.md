---
id: '1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9'
slug: /1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9
title: 'SVE_Last_Details'
title_meta: 'SVE_Last_Details'
keywords: ['software', 'winget', 'update', 'details', 'status', 'endpoint']
description: 'Endpoint-level summary of the last Software Version Enforcement [Winget] task run: which applications were updated, installed, current, waiting or failed, and why. Written by the task.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Holds a summary of the last run of the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task on the endpoint, per application. Written by the task after every completed run, together with [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097) and [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411).

The summary lists the groups that apply, separated by semicolons, in this order:

| Part | Content |
|---|---|
| `Failed: <id> (<reason>)` | Applications whose update or install failed, with the winget result, or that wait for their retry. |
| `Check failed: <id> (<reason>)` | Applications that couldn't be checked with winget. |
| `Restart pending: <id> (<reason>)` | Applications that finish updating after a restart. |
| `Updated: <id> (<version>)` | Applications updated in this run, with their new version. |
| `Installed: <id> (<version>)` | Applications installed in this run, with their version. |
| `Waiting: <id> (<reason>)` | Applications due outside the installation window, or after the run's time limit. |
| `Current: <count>` | Number of applications that were already current. |
| `Not installed: <count>` | Number of listed applications without `+` that aren't installed. |
| `Ignored entries: <entry> (<level>)` | List entries that aren't winget IDs, with the field they came from. |

**Example:** `Failed: Zoom.Zoom (The application is running (0x8A150101)); Installed: Landis.AttendantPro (1.0.7394.19963); Current: 3; Ignored entries: +SyncUploader (Company)`

The field holds 300 characters. Longer summaries are cut and end with `...`. The task's script log has the full detail.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)
- [Custom Field: SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097)
- [Custom Field: SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Last_Details | Endpoint-level summary of the last Software Version Enforcement [Winget] task run, per application. Written by the task. | `Endpoint` | `Text Box` | Filled in by the Software Version Enforcement [Winget] task. Do not edit. |  | `Yes` |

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

![Image](../../../static/img/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9/image.webp)

## Changelog

### 2026-12-15

- Initial version of the document
