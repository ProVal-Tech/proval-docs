---
id: '30e21411-6c67-4cb9-be52-59d946fc3411'
slug: /30e21411-6c67-4cb9-be52-59d946fc3411
title: 'SVE_Last_Result'
title_meta: 'SVE_Last_Result'
keywords: ['software', 'winget', 'update', 'result', 'status', 'endpoint']
description: 'Endpoint-level result of the last Software Version Enforcement [Winget] task run: Success, Waiting, Restart Pending or Failed. Written by the task.'
tags: ['software', 'update', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Summary

Holds the result of the last run of the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task on the endpoint. Written by the task after every completed run, together with [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097) and [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9).

| Result | Meaning | What to do |
|---|---|---|
| `Success` | Every listed application is current, or isn't installed where only updates are requested. Applications that were due were updated or installed. | Nothing. |
| `Waiting` | An application is due, but the run was outside the installation window, or reached its time limit. | Nothing. The monitor runs the task again when the window opens. |
| `Restart Pending` | winget finished, but the endpoint still reports the old version of an application. | Nothing, unless the update is needed now. It usually completes when the application or the endpoint restarts. |
| `Failed` | winget isn't available, an application couldn't be checked, or an update or install failed. | Read SVE_Last_Details or the task's script log. The monitor tries again after `RetryHours`, and the [Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e) monitor creates a ticket if it is in place. |

When several apply, the first in this order wins: `Failed`, `Restart Pending`, `Waiting`, `Success`.

## Dependencies

- [Solution: Software Version Enforcement](/docs/0f63cc23-eb68-4f78-8152-edd7ef2c2ec7)
- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)
- [Monitor: Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e)
- [Custom Field: SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097)
- [Custom Field: SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9)

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| SVE_Last_Result | Endpoint-level result of the last Software Version Enforcement [Winget] task run: Success, Waiting, Restart Pending or Failed. Written by the task. | `Endpoint` | `Text Box` | Filled in by the Software Version Enforcement [Winget] task. Do not edit. |  | `Yes` |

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

![Image](../../../static/img/docs/30e21411-6c67-4cb9-be52-59d946fc3411/image.webp)

## Changelog

### 2026-12-15

- Initial version of the document
