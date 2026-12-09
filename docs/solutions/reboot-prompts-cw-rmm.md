---
id: '134a5ffb-0162-459f-b261-a1f0824e0863'
slug: /134a5ffb-0162-459f-b261-a1f0824e0863
title: 'Reboot Prompts'
title_meta: 'Reboot Prompts'
keywords: ['reboot', 'restart', 'reboot-prompt', 'pending-reboot', 'omniprompt', 'monitor', 'autofix', 'parse']
description: 'Prompts users to restart their Windows 10 and 11 workstations when OP_Enable_Reboot_Prompts is set to Enable, tracks the request until the endpoint restarts, then sets the field back to Disable.'
tags: ['reboot', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Purpose

The **Reboot Prompts** solution asks users to restart their Windows 10 and 11 workstations, and keeps asking until the restart happens. It's turned on by one custom field, [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8). A technician can set it by hand, or another solution can set it, for example a task that installs updates with the reboot suppressed.

Every hour, the [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) monitor checks the endpoints in the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group. When the prompts need starting, or the endpoint has restarted, it runs the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task. The task runs [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392), which shows the prompts and schedules its own follow-ups until the endpoint restarts. Once it has, the task sets OP_Enable_Reboot_Prompts back to `Disable`.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **One Field to Turn It On** – Set [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable` and the rest happens on its own. Any task can set it with a **Set Custom Field** row. See [Turning On Prompts From Another Solution](#turning-on-prompts-from-another-solution).
- **Postpone, Reboot Now or Schedule** – Users can postpone, restart straight away, or pick a restart time on the final prompt. By default they get three prompts four hours apart, then a final prompt where they schedule the restart within the next 48 hours.
- **Runs Itself Once Started** – After the first prompt, [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) schedules its own follow-ups on the endpoint. The task doesn't run again until the endpoint restarts or the prompts stop.
- **Clears Itself** – Any restart after the prompts started completes the request, whether the prompts or the user started it. The task then sets the field back to `Disable`, and the endpoint leaves the group.
- **Status on the Endpoint** – Each task run writes its status and a short log to [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4).
- **Recovers a Stopped Cycle** – If the prompts stop without a restart, for example because their scheduled task was removed, the monitor starts them again at its next check.
- **Company Settings with Visible Defaults** – 24 company fields set how often users are prompted, when prompts are held back, and how the prompts look and read. A field left empty uses the task parameter of the same name, whose default value is the script's own default.
- **English or Dutch** – The built-in prompt text and buttons follow the user's display language.

### Important Caveats & Behavior

- **Any Restart Counts** – The request is complete as soon as the endpoint restarts after the prompts started. Updates installed after that restart, but before the monitor's next check, are covered by the same request, which is then closed. Set the field to `Enable` again if they need another restart.
- **Disable Doesn't Stop Running Prompts** – Setting OP_Enable_Reboot_Prompts to `Disable` stops new prompts from starting. A prompt cycle that's already running keeps prompting until the endpoint restarts.
- **Settings Apply When the Prompts Start** – A running prompt cycle keeps the settings it started with. To apply new settings straight away, run the task on the endpoint with `Force` set to `Enable`.
- **Hourly Checks** – An endpoint gets its first prompt at the monitor's first check after it joins the group, so within an hour.
- **Workstations Only** – Invoke-RebootWithPrompt supports Windows 10 and 11, so the group leaves out servers and other operating systems.
- **The User Must Be Present** – Prompts are only shown to a user at an unlocked desktop. While the endpoint is locked or nobody is logged in, a prompt is skipped and tried again after the prompt interval.
- **Restarts Without the User** – When the final prompt is ignored, a reminder shows the restart time and the endpoint restarts 15 minutes after the prompt timed out, by default. [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) and [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) can also restart an endpoint without a prompt.
- **Suppressed Times** – No prompts are shown inside [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907) or, with [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832), on weekends. A restart the user scheduled on the final prompt still happens at the chosen time.
- **The Task Waits for the First Prompt** – The first prompt is shown while the task runs, so a task run that starts the prompts can take close to half an hour.
- **Single Quotes** – Values reach the script inside single quotes, so a single quote in a text field has to be typed twice, for example `Don''t`.
- **Internet Access** – The task downloads Invoke-RebootWithPrompt, [OmniPrompt](/docs/8ead1ffd-dade-4e17-9958-3313da9a7aa8), [SilentLauncher](/docs/b0b9f423-eee3-4148-b8a0-e99400c45698) and the Strapper module when they're missing or out of date.
- **Security Software** – OmniPrompt shows the prompts and SilentLauncher starts it from a scheduled task. Security software that blocks either one stops the prompts from appearing. The task writes the warnings it gets to OP_Reboot_Prompt_Status.

## How It Works

1. A technician or another solution sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable`, and the endpoint joins the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group.
2. At its next check, the [monitor](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) finds that no prompts have been started and runs the [task](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5).
3. The task records the start time on the endpoint and runs [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392). The first prompt appears, and the task writes `Initiated` to [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4).
4. Invoke-RebootWithPrompt keeps prompting from its own scheduled tasks until the endpoint restarts. Meanwhile the monitor reports the endpoint as healthy and doesn't run the task.
5. At the first check after the endpoint restarts, the monitor runs the task again. The task writes `Completed`, sets OP_Enable_Reboot_Prompts to `Disable`, and the endpoint leaves the group.
6. If the prompts stop without a restart, the monitor runs the task to start them again. After Invoke-RebootWithPrompt has requested a restart, the monitor waits for the restart delay plus 60 minutes first, so a pending restart isn't interrupted.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "basis", "rankSpacing": 55, "nodeSpacing": 40}}}%%
flowchart TD

    A(["OP_Enable_Reboot_Prompts set to Enable"])
    B["Endpoint joins the<br/>Reboot Prompts Enabled group"]
    C{"Hourly monitor check<br/>Prompts started?"}
    D["Task starts Invoke-RebootWithPrompt<br/>Status: Initiated"]
    E{"Restarted since<br/>the prompts started?"}
    F{"Prompts still running,<br/>or restart pending?"}
    G(["Healthy<br/>Nothing to do until the next check"])
    H["Task writes Completed<br/>Sets the field to Disable"]
    I(["Endpoint leaves the group"])

    A --> B --> C
    C -- No --> D --> C
    C -- Yes --> E
    E -- Yes --> H --> I
    E -- No --> F
    F -- Yes --> G --> C
    F -- No, stopped --> D

    classDef start  fill:#16a34a,stroke:#0f7a37,color:#ffffff,stroke-width:2px;
    classDef action fill:#0d9488,stroke:#075e55,color:#ffffff,stroke-width:2px;
    classDef check  fill:#6b7280,stroke:#3f4654,color:#ffffff,stroke-width:2px;

    class A,G,I start;
    class B,D,H action;
    class C,E,F check;
```

The prompts themselves, including what the user sees and when the endpoint restarts without them, are described in the [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) document.

## Prerequisites

- Windows 10 or 11 workstations.
- Internet access from the endpoints to download Invoke-RebootWithPrompt, OmniPrompt, SilentLauncher and the Strapper module the first time.

## Associated Content

### Custom Fields: Enablement and Status

| Name | Level | Type | Purpose |
|---|---|---|---|
| [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) | Endpoint | Dropdown | Turns the prompts on for the endpoint. The task sets it back to `Disable` after the endpoint restarts. |
| [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) | Endpoint | Text Area | The status and a short log of the last task run. Written by the task. |

### Custom Fields: Prompt Schedule

Leave these fields empty to use the task parameter of the same name, which defaults to the value in brackets.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [OP_Max_Postpone](/docs/6eadee07-9850-4dee-8a3f-96f3623f6853) | Company | Text Box | Total number of prompts, including the final prompt (`4`). |
| [OP_Interval_Minutes](/docs/1b092582-a7e4-4b8e-8380-8b77a74e6c21) | Company | Text Box | Minutes between prompts (`240`). |
| [OP_Regular_Timeout_Secs](/docs/c1dc9f32-e33c-42aa-9318-ec331879b11a) | Company | Text Box | Seconds a regular prompt stays open before it counts as missed (`600`). |
| [OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841) | Company | Text Box | Seconds the final prompt stays open before the restart is scheduled without the user (`900`). |
| [OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00) | Company | Text Box | Seconds between the final prompt timing out and the restart (`900`). |
| [OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b) | Company | Text Box | Hours ahead the user can schedule the restart on the final prompt (`48`). |
| [OP_Strict_Date](/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f) | Company | Dropdown | Shows the final prompt's date as a list limited to the scheduling window (`Disable`). |
| [OP_Display_Retry_Count](/docs/ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4) | Company | Text Box | Extra attempts when a prompt fails to appear (`1`). |
| [OP_Display_Retry_Delay_Secs](/docs/fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3) | Company | Text Box | Seconds between those attempts (`30`). |

### Custom Fields: Suppression and Unattended Restarts

| Name | Level | Type | Purpose |
|---|---|---|---|
| [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907) | Company | Text Box | Time window in which no prompts are shown, for example `1800-0800`. |
| [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832) | Company | Dropdown | Skips prompts on Saturdays and Sundays (`Disable`). |
| [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) | Company | Dropdown | Restarts an endpoint without a prompt when nobody is logged in (`Disable`). |
| [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) | Company | Text Box | Prompts in a row that can be missed before the restart is forced (`0`, never). |
| [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) | Company | Dropdown | Lets those unattended and forced restarts happen at suppressed times (`Disable`). |

### Custom Fields: Appearance

| Name | Level | Type | Purpose |
|---|---|---|---|
| [OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3) | Company | Text Box | Icon in the title bar of the prompts. |
| [OP_Header_Image](/docs/ff39e515-6ea0-467f-b8fc-def73e3751a6) | Company | Text Box | Header image at the top of the prompts. |
| [OP_Show_Icon_On_Taskbar](/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc) | Company | Dropdown | Shows the icon on the taskbar instead of the OmniPrompt icon (`Disable`). |
| [OP_Theme](/docs/4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be) | Company | Dropdown | Color theme of the prompts (`Dark`). |
| [OP_Time_Format](/docs/50a29e4b-08cd-44bd-b991-febee076cc39) | Company | Dropdown | Clock format of the final prompt and the reminder (`24Hour`). |

### Custom Fields: Prompt Text

Leave these fields empty to show the built-in English or Dutch text.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [OP_Title](/docs/9340ad17-2c80-40e3-8182-5e94aaeba04d) | Company | Text Box | Title of the regular and final prompts. |
| [OP_Regular_Message](/docs/b5edef55-3d47-4389-9575-b67078161fc4) | Company | Text Area | Message of the prompts the user can postpone. |
| [OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf) | Company | Text Area | Message of the final prompt, where the user schedules the restart. |
| [OP_Reminder_Title](/docs/dcb0f61c-647d-4484-aa6d-31d69c6da5b5) | Company | Text Box | Title of the reminder shown before the restart. |
| [OP_Reminder_Message](/docs/ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029) | Company | Text Area | Message of the reminder shown before the restart. |

### Group

| Name | Type | Purpose |
|---|---|---|
| [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) | Dynamic | Windows 10 and 11 workstations where OP_Enable_Reboot_Prompts is set to `Enable`. |

### Task

| Name | Purpose |
|---|---|
| [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) | Starts the prompts with Invoke-RebootWithPrompt, writes the result of each run to OP_Reboot_Prompt_Status, and sets OP_Enable_Reboot_Prompts to `Disable` after the endpoint restarts. Run by the monitor. |

### Monitor

| Name | Type | Purpose |
|---|---|---|
| [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) | Script | Checks every hour whether the prompts need starting, whether the endpoint has restarted, and whether the prompts stopped. Runs the task as its autofix. Doesn't create tickets. |

### Script

| Name | Purpose |
|---|---|
| [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) | Shows the prompts and schedules its own follow-ups until the endpoint restarts. Downloaded and run by the task. |

## Implementation

Follow these steps in order. Steps 1 to 5 are done once per CW RMM environment.

### Step 1: Install the Custom Fields

Install the 26 custom fields from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

- [Custom Field: OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8)
- [Custom Field: OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4)
- [Custom Field: OP_Max_Postpone](/docs/6eadee07-9850-4dee-8a3f-96f3623f6853)
- [Custom Field: OP_Interval_Minutes](/docs/1b092582-a7e4-4b8e-8380-8b77a74e6c21)
- [Custom Field: OP_Regular_Timeout_Secs](/docs/c1dc9f32-e33c-42aa-9318-ec331879b11a)
- [Custom Field: OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841)
- [Custom Field: OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00)
- [Custom Field: OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907)
- [Custom Field: OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832)
- [Custom Field: OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1)
- [Custom Field: OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53)
- [Custom Field: OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af)
- [Custom Field: OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3)
- [Custom Field: OP_Header_Image](/docs/ff39e515-6ea0-467f-b8fc-def73e3751a6)
- [Custom Field: OP_Show_Icon_On_Taskbar](/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc)
- [Custom Field: OP_Theme](/docs/4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be)
- [Custom Field: OP_Time_Format](/docs/50a29e4b-08cd-44bd-b991-febee076cc39)
- [Custom Field: OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b)
- [Custom Field: OP_Strict_Date](/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f)
- [Custom Field: OP_Display_Retry_Count](/docs/ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4)
- [Custom Field: OP_Display_Retry_Delay_Secs](/docs/fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3)
- [Custom Field: OP_Title](/docs/9340ad17-2c80-40e3-8182-5e94aaeba04d)
- [Custom Field: OP_Regular_Message](/docs/b5edef55-3d47-4389-9575-b67078161fc4)
- [Custom Field: OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf)
- [Custom Field: OP_Reminder_Title](/docs/dcb0f61c-647d-4484-aa6d-31d69c6da5b5)
- [Custom Field: OP_Reminder_Message](/docs/ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029)

### Step 2: Create the Group

Create the dynamic group that holds the endpoints with the prompts turned on.

- [Group: Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31)

### Step 3: Create the Task

Create the task by following its document. The task isn't scheduled. The monitor runs it.

- [Task: Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5)

### Step 4: Create the Monitor

Create the monitor against the group, with the task selected in **Add Automation**.

- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)

### Step 5: Review the Company Settings

This step is optional. Every company field can stay empty, and the prompts then use the default values of the task parameters, which are the defaults of Invoke-RebootWithPrompt.

- Set the fields on companies that need something different, for example [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907) set to `1800-0800` and [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832) set to `Enable` to keep prompts inside working hours.
- To use a setting for every company, set it as the field's default value under **SETTINGS** ➞ **Custom Fields**. A company that has its own value keeps it.
- Type a single quote twice in any text field, for example `Don''t`.

### Step 6: Turn On the Prompts

Set [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable` on an endpoint, or have another solution set it as described in [Turning On Prompts From Another Solution](#turning-on-prompts-from-another-solution).

You'll know it worked when [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) shows `Initiated` within an hour and the user sees the first prompt. After the endpoint restarts, the next check writes `Completed`, and OP_Enable_Reboot_Prompts is back to `Disable`.

## Turning On Prompts From Another Solution

Any CW RMM task can turn on the prompts. For example, a task that installs updates with the reboot suppressed can ask the user to restart once it's done.

1. Open the task and add a row after the row that installs the updates.
2. Select the **Set Custom Field** function.
3. Set **Custom Field** to `OP_Enable_Reboot_Prompts` and **Value** to `Enable`.
4. Save the task.

The endpoint joins the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group and gets its first prompt at the monitor's next check. Setting the field to `Enable` again while the prompts are running changes nothing, so the row can run every time the task runs.

:::note

Only set the field to `Enable` from other solutions. The [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task sets it back to `Disable` after the restart.

:::

## Deprecated Content

The following content from the [Reboot Prompter](/docs/5b376f62-e977-4feb-b523-b133d2ef5722) solution is replaced by this solution and should no longer be used. Remove it from your environment once Reboot Prompts is fully deployed.

Solutions that turned on Reboot Prompter now set [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) instead. For example, the [Autofix - Out of Date Cumulative Update](/docs/6a70396e-c7cc-49d4-9a06-620e2bd462e9) solution sets it after installing a Cumulative Update, and the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution sets it when EP_Reboot_Option is `Reboot Prompts`.

| Type | Name | Replaced By |
| ---- | ---- | ----------- |
| Solution | [Reboot Prompter](/docs/5b376f62-e977-4feb-b523-b133d2ef5722) | [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution |
| Task | [Reboot Prompter](/docs/8d171849-b417-4ce7-a75f-c9294aca045b) | [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) |
| Task | [Reboot Pending Check Automation](/docs/509ed97f-105b-47d7-8a66-f7da58da8138) | [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8), set to Enable by the solution or technician that needs the restart |
| Custom Field | [RebootPromptCount](/docs/7876f32c-a5ec-4b58-9f7e-b60b710e19d5) | [OP_Max_Postpone](/docs/6eadee07-9850-4dee-8a3f-96f3623f6853) |
| Custom Field | [RebootForceTimeDelayMinutes](/docs/7876f32c-a5ec-4b58-9f7e-b60b710e19d5) | [OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00) |
| Custom Field | [Prompter_RebootPending](/docs/7876f32c-a5ec-4b58-9f7e-b60b710e19d5) | [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) |
| Custom Field | [Auto_RebootPendingCheck](/docs/7876f32c-a5ec-4b58-9f7e-b60b710e19d5) | [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) |
| Dynamic Group | [Reboot Prompter Deployment - Manual](/docs/284c0ff4-381a-45c0-8282-aa6ac4c3da20) | [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) |
| Dynamic Group | [Reboot Prompter Deployment - Auto](/docs/93faad94-8731-4fd5-afd0-0ae2a669fc05) | [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) |
| Dynamic Group | [Automatic Reboot Pending Check](/docs/1c798d37-8ff8-4e73-ba39-027e025a3551) | [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) |
| Dynamic Group | [Reboot Pending Servers](/docs/d6235892-7f62-4a75-83ef-c6c01cc43898) | None. The Reboot Prompts solution covers workstations only. |
| Monitor | [Reboot Pending - Servers](/docs/b456d0ae-a456-4a35-85c2-c9b44eef2844) | None. The Reboot Prompts solution covers workstations only. |

## FAQ

### Q: How do I turn on the prompts for one endpoint?

> Set [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable` on the endpoint. The first prompt appears at the monitor's next check, within an hour. To start them straight away, run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint once the field is set.

### Q: What does the user see?

> By default, three prompts four hours apart with **Postpone** and **Reboot Now** buttons, then a final prompt where they choose a restart time within the next 48 hours, and a reminder 10 minutes before that time. The [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392) document shows each prompt and explains every setting.

### Q: Why did OP_Enable_Reboot_Prompts go back to Disable?

> The endpoint restarted after the prompts started, so the request is complete. Any restart counts, including one the user started. The run that found the restart wrote `Completed` and the restart time to [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4).

### Q: I set the field to Disable, but the user is still prompted. Why?

> `Disable` stops new prompts from starting, but a prompt cycle that's already running carries on until the endpoint restarts. Invoke-RebootWithPrompt runs it from its own scheduled tasks on the endpoint.

### Q: I changed a setting, but the prompts still use the old one. Why?

> A running prompt cycle keeps the settings it started with. Run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint with `Force` set to `Enable`. It resets the cycle and starts again from the first prompt with the new settings.

### Q: How do I see how far the prompts have got?

> [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) is only updated when the task runs, which is when the prompts start, after a restart, or after the prompts stopped. Run the [Reboot Prompts - Start and Track](/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5) task on the endpoint by hand to update it. While the prompts are running, a run only reports their progress, such as the prompts sent and the next check, and doesn't start anything.

### Q: Can one endpoint use different settings from its company?

> No. The settings are company fields. A task parameter only applies when its company field is empty, so a manual run can't override a field that's set.

### Q: Why aren't servers prompted?

> Invoke-RebootWithPrompt supports Windows 10 and 11 only, so the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group leaves out servers and other operating systems. A server with the field set to `Enable` never joins the group.

### Q: Will the endpoint restart without the user?

> Yes, in these cases:
>
> - The final prompt is ignored. A reminder shows the restart time, and the endpoint restarts [OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00) seconds after the prompt timed out, 900 by default.
> - [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) is `Enable` and nobody is logged in.
> - [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) is set and that many prompts in a row were missed because the endpoint was locked or nobody was logged in.
>
> In the last two cases, the restart waits while an installation is running, such as Windows Update or an MSI installer.

### Q: The prompts don't appear. What should I check?

> Work through this list:
>
> 1. [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4). Its document lists every status and what to do about it.
> 2. The endpoint is in the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group: it's a Windows 10 or 11 workstation with OP_Enable_Reboot_Prompts set to `Enable`.
> 3. A user is logged in and the desktop is unlocked. Prompts are never shown on a locked screen.
> 4. The current time isn't inside [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907), and it isn't a weekend when [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832) is `Enable`.
> 5. Security software isn't blocking SilentLauncher or OmniPrompt in `C:\ProgramData\_Automation\App`. A status log with `Prompt attempt ... failed` points to this.
> 6. The logs on the endpoint: `C:\ProgramData\_Automation\Script\Invoke-RebootWithPrompt\Invoke-RebootWithPrompt-log.txt` for the run started by the task, and `C:\ProgramData\_Automation\Script\Invoke-RebootPrompt\Invoke-RebootWithPrompt-log.txt` for the follow-up prompts.

### Q: Does the solution create tickets?

> No. The monitor only runs the task. The result of each run is on the endpoint in [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4).

## Changelog

### 2026-12-04

- Initial version of the document
