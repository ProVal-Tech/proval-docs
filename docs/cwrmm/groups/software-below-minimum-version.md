---
id: '90aa2a23-7f3a-41a7-bc10-f8d528a12b84'
slug: /90aa2a23-7f3a-41a7-bc10-f8d528a12b84
title: '<Software> - Below Minimum Version'
title_meta: '<Software> - Below Minimum Version'
keywords: ['software', 'version', 'minimum-version', 'compliance', 'audit', 'dynamic-groups', 'cw-rmm']
description: 'Dynamic group, one per software, of the endpoints where the lowest installed version of the software is below the minimum version set in its Software Minimum Version Audit task.'
tags: ['software', 'audit', 'compliance', 'dynamic-groups', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Summary

Endpoints where the lowest installed version of a software is below the minimum version set in row 2 of its [Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6) task copy. Create one for each software checked, named `<Software> - Below Minimum Version`, such as `Google Chrome - Below Minimum Version`.

Use it to report the endpoints that need the update, or as the target of an update task.

## Dependencies

- [Custom Field: `MinVer_<Software>`](/docs/f69f6274-fbe2-4822-9021-4f04f0fba44c)
- [Solution: Software Minimum Version Audit (ConnectWise RMM)](/docs/153e4669-bc2b-49e3-9d2f-a6d9376d8bce)
- [Task: Software Minimum Version Audit](/docs/cfe59443-6518-4d10-a216-3c85b84a58f6)

## Group Setup Location

- **Group Path:** `ENDPOINTS` ➞ `Groups`  
- **Group Type:** `Dynamic Group`

## Group Summary

- **Group Name:** `<Software> - Below Minimum Version`, such as `Google Chrome - Below Minimum Version`  
- **Category:** `Custom`  
- **Description:** `Endpoints where the lowest installed version of <Software> is below the minimum version.`  

![Image](../../../static/img/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84/image.webp)

## Criteria

The group is defined by a single **criteria block**.

| Block | Criteria Name | Operator | Value(s) |
|-------|---------------|----------|----------|
| 1 | `MinVer_<Software>`, such as `MinVer_Google_Chrome` | Contains any of | `Below Minimum` |

**Logic:**  
A device matches the group if the software's `MinVer_<Software>` custom field contains `Below Minimum`.

![Image](../../../static/img/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84/image-1.webp)

## Completed Group

![Image](../../../static/img/docs/90aa2a23-7f3a-41a7-bc10-f8d528a12b84/image-2.webp)

## Changelog

### 2026-12-17

- Initial version of the document
