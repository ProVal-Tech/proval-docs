---
id: 'c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2'
slug: /c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2
title: 'Windows 11 Compatibility Validation'
title_meta: 'Windows 11 Compatibility Validation'
keywords: ['windows', 'compatibility', 'validation', 'upgrade', 'task', 'windows-11', 'windows-10']
description: 'Checks every month whether Windows 10 and Windows 11 computers meet the requirements of the latest Windows 11 version, and records the result on each endpoint for upgrade solutions to use.'
tags: ['windows', 'audit', 'upgrade']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Purpose

Checks whether Windows 10 and Windows 11 computers meet the requirements of the latest Windows 11 version, and records the result on each endpoint. The [Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff) task runs every month against the [Windows 10 Machines](/docs/8d5c2d6a-5bb8-4720-bd11-4fa7396fbf7a) and [Windows 11 Machines](/docs/a3cdc948-d650-413e-8c02-3b549403f88f) groups. It sets [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) to `Yes` or `No`, and writes the output of the check to [Windows 11 Incompatibility Base](/docs/7894870c-b7e8-44e0-806c-c948f151fc49).

Upgrade solutions rely on this result. The monitors of the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution only upgrade endpoints marked `Yes`, and the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task should only run on them.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **Windows 10 and Windows 11** – Checks Windows 10 computers before an upgrade to Windows 11, and Windows 11 computers before their next feature update.
- **Result on Every Endpoint** – Windows 11 Compatible shows `Yes`, `No`, or `NA` when the endpoint hasn't been checked yet.
- **The Reason Is Kept** – Windows 11 Incompatibility Base holds the output of the last check, including what makes an endpoint incompatible.
- **Ready-Made Groups** – The [Windows 11 Compatible Machines](/docs/9bfa70b2-a410-45d7-a8cc-a75c8e90c6f5) and [Windows 11 Incompatible Machines](/docs/6b52f66a-4b64-4d36-9f9f-74379510cf68) groups list the endpoints by result.

### Important Caveats & Behavior

- **Schedule It on Both Groups** – Schedule the task on the Windows 11 Machines group as well as the Windows 10 Machines group. Windows 11 endpoints that are never checked stay at `NA`, and the Windows 11 Enablement Package Upgrade solution never upgrades them.
- **Monthly Checks** – A new endpoint shows `NA` until the next scheduled run. Run the task on it by hand to check it straight away.
- **Free Disk Space Counts** – Besides the total disk size, the check needs 64 GB free on the system drive. An endpoint that's short of space is marked `No` until space is freed and the check runs again.
- **Check Only** – The task changes nothing on the endpoint. It only reads the hardware and writes the custom fields.

## How It Works

1. The task runs once a month against the Windows 10 Machines and Windows 11 Machines groups.
2. Its script checks the endpoint against the Windows 11 requirements, including the processor, TPM, Secure Boot, memory and disk space.
3. The task writes the output to Windows 11 Incompatibility Base, and sets Windows 11 Compatible to `Yes` when the output contains `Result=CAPABLE`, or to `No` otherwise.
4. The endpoint joins the Windows 11 Compatible Machines or the Windows 11 Incompatible Machines group, and upgrade solutions read Windows 11 Compatible before they act.

## Associated Content

### Custom Fields

| Name | Level | Type | Purpose |
|---|---|---|---|
| [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) | Endpoint | Dropdown | Whether the endpoint meets the Windows 11 requirements: `Yes`, `No`, or `NA` when it hasn't been checked. Set by the task. |
| [Windows 11 Incompatibility Base](/docs/7894870c-b7e8-44e0-806c-c948f151fc49) | Endpoint | Text Box | Output of the last check, including what makes the endpoint incompatible. Written by the task. |

### Groups

| Name | Type | Purpose |
|---|---|---|
| [Windows 10 Machines](/docs/8d5c2d6a-5bb8-4720-bd11-4fa7396fbf7a) | Dynamic | Windows 10 computers. The task is scheduled against this group. |
| [Windows 11 Machines](/docs/a3cdc948-d650-413e-8c02-3b549403f88f) | Dynamic | Windows 11 computers. The task is scheduled against this group. |
| [Windows 11 Compatible Machines](/docs/9bfa70b2-a410-45d7-a8cc-a75c8e90c6f5) | Dynamic | Windows 10 and 11 computers where Windows 11 Compatible is `Yes`. |
| [Windows 11 Incompatible Machines](/docs/6b52f66a-4b64-4d36-9f9f-74379510cf68) | Dynamic | Windows 10 and 11 computers where Windows 11 Compatible is `No`. |

### Task

| Name | Purpose |
|---|---|
| [Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff) | Checks whether a Windows 10 or 11 computer meets the Windows 11 requirements, and writes the result to the custom fields. Scheduled monthly. |

## Implementation

### Step 1: Create the Custom Fields

- [Custom Field: Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf)
- [Custom Field: Windows 11 Incompatibility Base](/docs/7894870c-b7e8-44e0-806c-c948f151fc49)

### Step 2: Create the Groups

- [Group: Windows 10 Machines](/docs/8d5c2d6a-5bb8-4720-bd11-4fa7396fbf7a)
- [Group: Windows 11 Machines](/docs/a3cdc948-d650-413e-8c02-3b549403f88f)
- [Group: Windows 11 Compatible Machines](/docs/9bfa70b2-a410-45d7-a8cc-a75c8e90c6f5)
- [Group: Windows 11 Incompatible Machines](/docs/6b52f66a-4b64-4d36-9f9f-74379510cf68)

### Step 3: Create and Schedule the Task

Create the task, then schedule it to run once a month against both the Windows 10 Machines and the Windows 11 Machines groups, as described in its document.

- [Task: Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff)

You'll know it worked when Windows 11 Compatible shows `Yes` or `No` instead of `NA` on the endpoints after the first run, and the Windows 11 Compatible Machines and Windows 11 Incompatible Machines groups list them.

## FAQ

### Q: Does the task need to run on Windows 11 computers too?

> Yes. Microsoft checks the system requirements before it offers a feature update, so an incompatible Windows 11 computer can fail its next upgrade, especially one that was forced onto Windows 11 by installing it from an ISO. Checking Windows 11 computers finds these before an upgrade is attempted. The [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution also only upgrades Windows 11 endpoints marked `Yes`.

### Q: Why does an endpoint show NA?

> The task hasn't checked it yet. It's either new since the last monthly run, or not in the Windows 10 Machines or Windows 11 Machines group when the task ran. Run the task on it by hand.

### Q: Why is an endpoint marked No?

> Read [Windows 11 Incompatibility Base](/docs/7894870c-b7e8-44e0-806c-c948f151fc49) on the endpoint. It holds the output of the check, including the requirement that failed, such as the processor, TPM, Secure Boot, or less than 64 GB free on the system drive.

### Q: I fixed the problem. How do I check the endpoint again?

> Run the [Windows 11 Compatibility Validation](/docs/676de0c3-b6a2-4a82-bf87-6d00395a7dff) task on it by hand. The fields are updated straight away, without waiting for the monthly run.

### Q: Which solutions use the result?

> The [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) monitors only act on endpoints where Windows 11 Compatible is `Yes`. Run the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task only on Windows 10 and older Windows 11 endpoints marked `Yes`.

### Q: Does the task change anything on the endpoint?

> No. It only checks the hardware and writes the two custom fields.

## Changelog

### 2026-12-07

- Rewrote the document in the current solution format and added FAQs.
- Added the Windows 11 Incompatibility Base custom field to the associated content.
- Added the solutions that use the compatibility result.

### 2025-08-21

- Initial version of the document
