---
id: '4637f69e-5c11-4d67-b070-d6a0fcf406d5'
slug: /4637f69e-5c11-4d67-b070-d6a0fcf406d5
title: 'Reboot Prompts - Start and Track'
title_meta: 'Reboot Prompts - Start and Track'
keywords: ['reboot', 'restart', 'reboot-prompt', 'omniprompt', 'autofix', 'parse', 'custom-fields']
description: 'Starts reboot prompts with Invoke-RebootWithPrompt on endpoints where OP_Enable_Reboot_Prompts is set to Enable, writes each run to OP_Reboot_Prompt_Status, and sets the field back to Disable after the endpoint restarts.'
tags: ['reboot', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

The **Reboot Prompts - Start and Track** task starts the prompts of the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution on Windows 10 and 11 workstations, and tracks the request until the endpoint restarts. It runs [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392), which shows the prompts with [OmniPrompt](/docs/8ead1ffd-dade-4e17-9958-3313da9a7aa8) and schedules its own follow-ups. Each run writes its status and a short log to [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4), and the task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) back to `Disable` once the endpoint has restarted.

The [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) monitor runs this task as its autofix. Run it by hand to update OP_Reboot_Prompt_Status, or with `Force` to restart the prompts with new settings.

### How it works

1. **Read the settings.** Rows 1 to 25 read the OP_ custom fields. Each setting comes from its custom field and, when the field is empty, from the task parameter of the same name. A value that isn't accepted is ignored.
2. **Check the endpoint.** The first script compares the start time it recorded with the last restart, checks the scheduled tasks of Invoke-RebootWithPrompt, and does the first of these that applies:
   - **Completed:** the endpoint restarted after the prompts started. The start time is cleared.
   - **Disabled:** OP_Enable_Reboot_Prompts isn't set to `Enable`. Nothing is started.
   - **InProgress:** the prompts are running, or Invoke-RebootWithPrompt requested a restart that hasn't happened yet. Nothing is started.
   - **Initiated** or **Failed:** in any other case, or when `Force` is `Enable`, the script downloads Invoke-RebootWithPrompt, checks its digital signature and runs it. The first prompt is shown while the task runs.
3. **Report the result.** The second script returns the status and the log as JSON. The **Parse** row reads it, the log is written to OP_Reboot_Prompt_Status, and when the status is `Completed`, OP_Enable_Reboot_Prompts is set to `Disable`.

The [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) document explains every status and what to do about it.

**Requirements:** Windows 10 or 11, PowerShell 5.1, and internet access to download Invoke-RebootWithPrompt, OmniPrompt, [SilentLauncher](/docs/b0b9f423-eee3-4148-b8a0-e99400c45698) and the Strapper module when they're missing.

:::note

The start time is recorded before Invoke-RebootWithPrompt runs. If the user clicks **Reboot Now** on the first prompt, the endpoint restarts before the task finishes, and the next run reports the request as `Completed`.

:::

## Sample Run

The task only starts prompts on an endpoint where OP_Enable_Reboot_Prompts is set to `Enable`. The parameter values below only apply where the matching OP_ company fields are empty.

### Start the Prompts, or Update the Status

Leave every parameter at its default value. The run starts the prompts with the default settings or, when they're already running, writes their progress to OP_Reboot_Prompt_Status.

![Image1](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image1.webp)

### Fast Test Cycle

Set `MaxPostpone` to `3`, `IntervalMinutes` to `3`, `RegularPromptTimeout` to `30`, `FinalPromptTimeout` to `60` and `DelayAfterFinalPrompt` to `30`. Set `Icon` to `https://content.provaltech.com/attachments/4637f69e-5c11-4d67-b070-d6a0fcf406d5/icon.png` and `HeaderImage` to `https://content.provaltech.com/attachments/4637f69e-5c11-4d67-b070-d6a0fcf406d5/header-image.png`, and leave the other parameters at their defaults. Use short values like these on a test endpoint only.

![Image2](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image2.webp)

The user then sees:

1. **Prompt 1 (Regular):** appears while the task runs. The user clicks **Postpone**, and the next prompt is due 3 minutes later.

   ![Image3](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image3.webp)

2. **Prompt 2 (Regular):** appears 3 minutes later. The user clicks **Postpone** again.

   ![Image4](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image4.webp)

3. **Prompt 3 (Final):** appears 3 minutes later with a date and time picker. The user picks a restart time within the next 48 hours and clicks **Schedule Reboot**. If the prompt is ignored for 60 seconds, the endpoint restarts 30 seconds after it closes.

   ![Image5](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image5.webp)

4. **Reminder:** appears 10 minutes before the chosen time, straight away when the chosen time is closer, or when the final prompt times out. Clicking **OK** only closes it.

   ![Image6](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image6.webp)

5. **Windows Restart Warning:** Windows counts down to the restart for the rest of the delay. The warning says the computer will shut down, but the endpoint restarts.

   ![Image7](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image7.webp)

After the restart, the monitor's next check runs the task, which writes `Completed` to OP_Reboot_Prompt_Status and sets OP_Enable_Reboot_Prompts to `Disable`. Run the task by hand to see it straight away.

### Date List and Taskbar Icon

Set `StrictDate` and `ShowIconOnTaskbar` to `Enable`, and `Icon` to an `.ico` or `.png` image, such as the logo above.

![Image8](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image8.webp)

The final prompt shows the date as a list that only offers times inside the scheduling window, instead of a calendar:

![Image9](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image9.webp)

Every prompt shows the icon on the taskbar, in place of the OmniPrompt icon:

![Image10](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image10.webp)

### Restart the Prompts With New Settings

Set `Force` to `Enable`. The running prompt cycle is reset, and a new one starts from the first prompt with the current settings.

![Image11](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image11.webp)

## Dependencies

- [PowerShell: Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392)
- [PowerShell: Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- [Application: OmniPrompt](/docs/8ead1ffd-dade-4e17-9958-3313da9a7aa8)
- [Application: SilentLauncher](/docs/b0b9f423-eee3-4148-b8a0-e99400c45698)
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
- [Group: Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31)
- [Monitor: Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931)
- [Solution: Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863)

## User Parameters

Each parameter applies only when its custom field is empty. The default values are the defaults of Invoke-RebootWithPrompt, so a run with every parameter left at its default uses the script's own settings wherever no custom field is set.

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| `MaxPostpone` | `3` | 0 to 9999 | False | `4` | Number Value | Total number of prompts, including the final prompt. `4` gives three prompts the user can postpone, then the final prompt. |
| `IntervalMinutes` | `120` | 1 to 99999 | False | `240` | Number Value | Minutes between prompts. |
| `RegularPromptTimeout` | `300` | 1 to 99999 | False | `600` | Number Value | Seconds a regular prompt stays open before it counts as missed. |
| `FinalPromptTimeout` | `600` | 1 to 99999 | False | `900` | Number Value | Seconds the final prompt stays open before the restart is scheduled without the user. |
| `DelayAfterFinalPrompt` | `600` | 0 to 99999 | False | `900` | Number Value | Seconds between the final prompt timing out and the restart. `0` restarts as soon as the final prompt times out. |
| `SuppressPopupTimeWindows` | `1800-0800` | `HHmm-HHmm` in 24-hour time | False |  | Text String | Time window in which no prompts are shown. Empty shows prompts at any time. |
| `SkipWeekends` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | Skips prompts on Saturdays and Sundays. |
| `IfNotLoggedIn` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | Restarts the endpoint without a prompt when nobody is logged in, unless an installation is running. |
| `MaxMissedPromptsBeforeForce` | `3` | 0 to 999 | False | `0` | Number Value | Prompts in a row that can be missed because the endpoint was locked or nobody was logged in, before the restart is forced without a prompt. `0` never forces it. |
| `RebootDuringSuppress` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | Lets the restarts from `IfNotLoggedIn` and `MaxMissedPromptsBeforeForce` happen inside the suppress window or on a weekend. |
| `Icon` | `https://example.com/logo.png` | URL, local path or UNC path to an image | False |  | Text String | Icon in the title bar of the prompts. |
| `HeaderImage` | `https://example.com/banner.png` | URL, local path or UNC path to an image | False |  | Text String | Header image at the top of the prompts. |
| `ShowIconOnTaskbar` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | Shows the `Icon` image on the taskbar instead of the OmniPrompt icon. The image must be an `.ico` or `.png` file. |
| `Theme` | `Light` | `Dark`, `Light` | False | `Dark` | Dropdown | Color theme of the prompts. |
| `TimeFormat` | `12Hour` | `24Hour`, `12Hour`, `Auto` | False | `24Hour` | Dropdown | Clock format of the final prompt and the reminder. `Auto` follows the time format of the logged-in user. |
| `ScheduleWindowHours` | `72` | 1 to 720 | False | `48` | Number Value | Hours ahead the user can schedule the restart on the final prompt. |
| `StrictDate` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | Shows the date on the final prompt as a list limited to the scheduling window instead of a calendar. |
| `PromptDisplayRetryCount` | `2` | 0 to 5 | False | `1` | Number Value | Extra attempts when a prompt fails to appear. |
| `PromptDisplayRetryDelay` | `60` | 0 to 600 | False | `30` | Number Value | Seconds between attempts to display a prompt. |
| `Title` | `IT Maintenance - Restart Required` | Any text | False |  | Text String | Title of the regular and final prompts. Empty uses the built-in English or Dutch title. |
| `RegularPromptMessage` | `Hi %UserName%, please restart.\n\nPrompts left: %PromptsLeft%` | Any text, with `\n` and substitution variables | False |  | Text String | Message of the prompts the user can postpone. Empty uses the built-in English or Dutch message. |
| `FinalPromptMessage` | `Choose a restart time within %ScheduleWindowHours% hours.` | Any text, with `\n` and substitution variables | False |  | Text String | Message of the final prompt. Empty uses the built-in English or Dutch message. |
| `ReminderPromptTitle` | `Restart in %MinutesUntilReboot% Minutes` | Any text | False |  | Text String | Title of the reminder shown before the restart. Empty uses the built-in English or Dutch title. |
| `ReminderPromptMessage` | `Your restart starts at %ScheduledRebootTime%.` | Any text, with `\n` and substitution variables | False |  | Text String | Message of the reminder shown before the restart. Empty uses the built-in English or Dutch message. |
| `Force` | `Enable` | `Enable`, `Disable` | False | `Disable` | Dropdown | `Enable` resets the running prompt cycle and starts a new one with the current settings. Has no custom field. |

Text values reach the script inside single quotes, so type a single quote twice, for example `Don''t`. The messages accept `\n` for a line break and the substitution variables listed in the [Invoke-RebootWithPrompt](/docs/1ff05046-df36-4692-80a7-36458aa43392#substitution-variables) document.

:::warning

`Force` resets the prompt cycle, including the postponements the user has already used. Keep its default value at `Disable`. The monitor runs the task with the default values, so a default of `Enable` would restart the prompts every hour.

:::

## Custom Fields

| Name | Example | Level | Type | Default Value | Description |
| --- | --- | --- | --- | --- | --- |
| [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) | `Enable`, `Disable` | `Endpoint` | `Dropdown` | `Disable` | Endpoint-level switch for the Reboot Prompts solution. Enable starts reboot prompts on this endpoint through the Reboot Prompts monitor and task, which set it back to Disable after the endpoint restarts. |
| [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4) | `2026-12-04 07:30:12 \| Initiated \| Reboot prompts started at 2026-12-04 07:29:58. Prompts sent: 1 of 4.` | `Endpoint` | `Text Area` |  | Endpoint-level result of the last Reboot Prompts task run: the run time, the status (Initiated, InProgress, Completed, Disabled, Failed or Unknown) and a short log. Written by the task. |
| [OP_Max_Postpone](/docs/6eadee07-9850-4dee-8a3f-96f3623f6853) | `3` | `Company` | `Text Box` |  | Company-level total number of reboot prompts, including the final prompt where the user schedules the restart. Overrides the `MaxPostpone` task parameter. |
| [OP_Interval_Minutes](/docs/1b092582-a7e4-4b8e-8380-8b77a74e6c21) | `120` | `Company` | `Text Box` |  | Company-level number of minutes between reboot prompts. Overrides the `IntervalMinutes` task parameter. |
| [OP_Regular_Timeout_Secs](/docs/c1dc9f32-e33c-42aa-9318-ec331879b11a) | `300` | `Company` | `Text Box` |  | Company-level number of seconds a regular reboot prompt stays open before it counts as missed. Overrides the `RegularPromptTimeout` task parameter. |
| [OP_Final_Timeout_Secs](/docs/c465623a-d457-40b7-86af-435b8999f841) | `600` | `Company` | `Text Box` |  | Company-level number of seconds the final prompt stays open before the restart is scheduled without the user. Overrides the `FinalPromptTimeout` task parameter. |
| [OP_Delay_After_Final_Secs](/docs/f728529c-2ab3-45c2-a2a9-f61992430f00) | `600` | `Company` | `Text Box` |  | Company-level number of seconds between the final prompt timing out and the forced restart. A reminder shows the restart time during this period. Overrides the `DelayAfterFinalPrompt` task parameter. |
| [OP_Suppress_Time_Window](/docs/b853fd36-08d8-4bdf-8e4d-b4e0d6d8f907) | `1800-0800` | `Company` | `Text Box` |  | Company-level time window in which no reboot prompts are shown. Does not apply to a restart the user scheduled on the final prompt. Overrides the `SuppressPopupTimeWindows` task parameter. |
| [OP_Skip_Weekends](/docs/ad5e673c-8f5f-4431-9710-df812ef83832) | `Enable`, `Disable` | `Company` | `Dropdown` |  | Company-level setting that skips reboot prompts on Saturdays and Sundays. Does not apply to a restart the user scheduled on the final prompt. Overrides the `SkipWeekends` task parameter. |
| [OP_Reboot_If_Not_Logged_In](/docs/4dd0f1bf-e80d-4b56-a1f3-2be8d785b6f1) | `Enable`, `Disable` | `Company` | `Dropdown` |  | Company-level setting that restarts an endpoint without a prompt when no user is logged in, unless an installation is in progress. Overrides the `IfNotLoggedIn` task parameter. |
| [OP_Max_Missed_Prompts](/docs/571c4224-fb5f-4df6-8d4b-98d5bd67bd53) | `3` | `Company` | `Text Box` |  | Company-level number of prompt attempts in a row that can be missed because the endpoint was locked or nobody was logged in, before the restart is forced without a prompt. Overrides the `MaxMissedPromptsBeforeForce` task parameter. |
| [OP_Reboot_During_Suppress](/docs/5a7facaa-9e79-4801-88ee-2c009717c2af) | `Enable`, `Disable` | `Company` | `Dropdown` |  | Company-level setting that lets an unattended or forced restart happen inside the suppress window or on a weekend. Reboot prompts are still never shown at those times. Overrides the `RebootDuringSuppress` task parameter. |
| [OP_Icon](/docs/8f2ad018-46cf-4012-b873-f9085c9c3bd3) | `https://example.com/logo.png` | `Company` | `Text Box` |  | Company-level icon shown in the title bar of the reboot prompts. Overrides the `Icon` task parameter. |
| [OP_Header_Image](/docs/ff39e515-6ea0-467f-b8fc-def73e3751a6) | `https://example.com/banner.png` | `Company` | `Text Box` |  | Company-level header image shown at the top of the reboot prompts. Overrides the `HeaderImage` task parameter. |
| [OP_Show_Icon_On_Taskbar](/docs/889a43c6-0f9f-4e53-972c-c72d99e0e2dc) | `Enable`, `Disable` | `Company` | `Dropdown` |  | Company-level setting that shows the OP_Icon image as the taskbar icon of the reboot prompts instead of the OmniPrompt icon. Overrides the `ShowIconOnTaskbar` task parameter. |
| [OP_Theme](/docs/4b95bd8e-c0a5-4d25-9d23-9bcb8e79c8be) | `Dark`, `Light` | `Company` | `Dropdown` |  | Company-level color theme of the reboot prompts. Overrides the `Theme` task parameter. |
| [OP_Time_Format](/docs/50a29e4b-08cd-44bd-b991-febee076cc39) | `24Hour`, `12Hour`, `Auto` | `Company` | `Dropdown` |  | Company-level clock format of the date and time picker on the final prompt and of the restart time on the reminder. Overrides the `TimeFormat` task parameter. |
| [OP_Schedule_Window_Hours](/docs/ef76591a-b43d-4f56-ba0f-a57e7c413d2b) | `72` | `Company` | `Text Box` |  | Company-level number of hours ahead the user can schedule the restart on the final prompt. Overrides the `ScheduleWindowHours` task parameter. |
| [OP_Strict_Date](/docs/148a3117-79ed-43f3-a8cc-69a1d1299d6f) | `Enable`, `Disable` | `Company` | `Dropdown` |  | Company-level setting that shows the date on the final prompt as a list limited to the scheduling window instead of a calendar. Overrides the `StrictDate` task parameter. |
| [OP_Display_Retry_Count](/docs/ea8ad3a6-2bec-4d06-bc0e-f9889c7f85f4) | `2` | `Company` | `Text Box` |  | Company-level number of extra attempts when a reboot prompt fails to display. Overrides the `PromptDisplayRetryCount` task parameter. |
| [OP_Display_Retry_Delay_Secs](/docs/fd85ad00-43f2-43ff-bd28-9cc01e7ea7b3) | `60` | `Company` | `Text Box` |  | Company-level number of seconds between attempts to display a reboot prompt. Overrides the `PromptDisplayRetryDelay` task parameter. |
| [OP_Title](/docs/9340ad17-2c80-40e3-8182-5e94aaeba04d) | `IT Maintenance - Restart Required` | `Company` | `Text Box` |  | Company-level title of the regular and final reboot prompts. Overrides the `Title` task parameter. |
| [OP_Regular_Message](/docs/b5edef55-3d47-4389-9575-b67078161fc4) | `Hi %UserName%, please restart.\n\nPrompts left: %PromptsLeft%` | `Company` | `Text Area` |  | Company-level message of the regular reboot prompts, which the user can postpone. Overrides the `RegularPromptMessage` task parameter. |
| [OP_Final_Message](/docs/cf9921b2-e220-4a77-85dd-6b62636a7abf) | `Choose a restart time within %ScheduleWindowHours% hours.` | `Company` | `Text Area` |  | Company-level message of the final prompt, where the user schedules the restart. Overrides the `FinalPromptMessage` task parameter. |
| [OP_Reminder_Title](/docs/dcb0f61c-647d-4484-aa6d-31d69c6da5b5) | `Restart in %MinutesUntilReboot% Minutes` | `Company` | `Text Box` |  | Company-level title of the reminder shown before the restart starts. Overrides the `ReminderPromptTitle` task parameter. |
| [OP_Reminder_Message](/docs/ac17b01c-86f4-4fcf-8c9d-9e2a2f8e3029) | `Your restart starts at %ScheduledRebootTime%.` | `Company` | `Text Area` |  | Company-level message of the reminder shown before the restart starts. Overrides the `ReminderPromptMessage` task parameter. |

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`
- **Task Type:** `Script Editor`

## Task Creation

### Description

- **Name:** `Reboot Prompts - Start and Track`
- **Description:**

```PlainText
Prompts the logged-in user to reboot the endpoint with Invoke-RebootWithPrompt and tracks the request until the endpoint restarts. Settings come from the OP_ custom fields; a field left empty uses the task parameter of the same name, which defaults to the script's own default. Each run writes its result to OP_Reboot_Prompt_Status, and the task sets OP_Enable_Reboot_Prompts to Disable once the endpoint has restarted. The Reboot Prompts - Cycle Check monitor runs this task as its autofix.
```

- **Category:** `Custom`

![Image12](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image12.webp)

### Parameters

Add the parameters in this order. Leave **Required Field** off for all of them, and turn on **Default Value** for every parameter that has one.

#### MaxPostpone

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxPostpone` | `False` | `Number Value` | `4` |

![Image13](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image13.webp)

#### IntervalMinutes

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `IntervalMinutes` | `False` | `Number Value` | `240` |

![Image14](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image14.webp)

#### RegularPromptTimeout

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RegularPromptTimeout` | `False` | `Number Value` | `600` |

![Image15](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image15.webp)

#### FinalPromptTimeout

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `FinalPromptTimeout` | `False` | `Number Value` | `900` |

![Image16](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image16.webp)

#### DelayAfterFinalPrompt

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `DelayAfterFinalPrompt` | `False` | `Number Value` | `900` |

![Image17](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image17.webp)

#### SuppressPopupTimeWindows

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `SuppressPopupTimeWindows` | `False` | `Text String` |  |

![Image18](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image18.webp)

#### SkipWeekends

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `SkipWeekends` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image19](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image19.webp)

#### IfNotLoggedIn

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `IfNotLoggedIn` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image20](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image20.webp)

#### MaxMissedPromptsBeforeForce

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `MaxMissedPromptsBeforeForce` | `False` | `Number Value` | `0` |

![Image21](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image21.webp)

#### RebootDuringSuppress

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RebootDuringSuppress` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image22](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image22.webp)

#### Icon

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Icon` | `False` | `Text String` |  |

![Image23](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image23.webp)

#### HeaderImage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `HeaderImage` | `False` | `Text String` |  |

![Image24](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image24.webp)

#### ShowIconOnTaskbar

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ShowIconOnTaskbar` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image25](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image25.webp)

#### Theme

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Theme` | `False` | `Dropdown` | `Dark` |

- **Option Type:** `String`
- **Options:** `Dark`, `Light`

![Image26](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image26.webp)

#### TimeFormat

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `TimeFormat` | `False` | `Dropdown` | `24Hour` |

- **Option Type:** `String`
- **Options:** `24Hour`, `12Hour`, `Auto`

![Image27](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image27.webp)

#### ScheduleWindowHours

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ScheduleWindowHours` | `False` | `Number Value` | `48` |

![Image28](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image28.webp)

#### StrictDate

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `StrictDate` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image29](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image29.webp)

#### PromptDisplayRetryCount

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `PromptDisplayRetryCount` | `False` | `Number Value` | `1` |

![Image30](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image30.webp)

#### PromptDisplayRetryDelay

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `PromptDisplayRetryDelay` | `False` | `Number Value` | `30` |

![Image31](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image31.webp)

#### Title

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Title` | `False` | `Text String` |  |

![Image32](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image32.webp)

#### RegularPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `RegularPromptMessage` | `False` | `Text String` |  |

![Image33](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image33.webp)

#### FinalPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `FinalPromptMessage` | `False` | `Text String` |  |

![Image34](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image34.webp)

#### ReminderPromptTitle

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ReminderPromptTitle` | `False` | `Text String` |  |

![Image35](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image35.webp)

#### ReminderPromptMessage

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `ReminderPromptMessage` | `False` | `Text String` |  |

![Image36](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image36.webp)

#### Force

| Parameter Name | Required Field | Parameter Type | Default Value |
| --- | --- | --- | --- |
| `Force` | `False` | `Dropdown` | `Disable` |

- **Option Type:** `String`
- **Options:** `Enable`, `Disable`

![Image37](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image37.webp)

### Completed Parameters Section

![Image38](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image38.webp)

:::note

Name the parameters exactly as shown. The first script reads them by these names.

:::

### Script Editor

Add one row per subsection, in this order.

#### Row 1 Function: Set Pre-defined Variable ( @OP_Enable_Reboot_Prompts@ = OP_Enable_Reboot_Prompts )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Enable_Reboot_Prompts`
- **Custom Field:** `OP_Enable_Reboot_Prompts (ENUM - ENDPOINT)`

![Image39](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image39.webp)

#### Row 2 Function: Set Pre-defined Variable ( @OP_Max_Postpone@ = OP_Max_Postpone )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Max_Postpone`
- **Custom Field:** `OP_Max_Postpone (STRING - COMPANY)`

![Image40](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image40.webp)

#### Row 3 Function: Set Pre-defined Variable ( @OP_Interval_Minutes@ = OP_Interval_Minutes )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Interval_Minutes`
- **Custom Field:** `OP_Interval_Minutes (STRING - COMPANY)`

![Image41](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image41.webp)

#### Row 4 Function: Set Pre-defined Variable ( @OP_Regular_Timeout_Secs@ = OP_Regular_Timeout_Secs )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Regular_Timeout_Secs`
- **Custom Field:** `OP_Regular_Timeout_Secs (STRING - COMPANY)`

![Image42](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image42.webp)

#### Row 5 Function: Set Pre-defined Variable ( @OP_Final_Timeout_Secs@ = OP_Final_Timeout_Secs )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Final_Timeout_Secs`
- **Custom Field:** `OP_Final_Timeout_Secs (STRING - COMPANY)`

![Image43](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image43.webp)

#### Row 6 Function: Set Pre-defined Variable ( @OP_Delay_After_Final_Secs@ = OP_Delay_After_Final_Secs )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Delay_After_Final_Secs`
- **Custom Field:** `OP_Delay_After_Final_Secs (STRING - COMPANY)`

![Image44](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image44.webp)

#### Row 7 Function: Set Pre-defined Variable ( @OP_Suppress_Time_Window@ = OP_Suppress_Time_Window )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Suppress_Time_Window`
- **Custom Field:** `OP_Suppress_Time_Window (STRING - COMPANY)`

![Image45](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image45.webp)

#### Row 8 Function: Set Pre-defined Variable ( @OP_Skip_Weekends@ = OP_Skip_Weekends )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Skip_Weekends`
- **Custom Field:** `OP_Skip_Weekends (ENUM - COMPANY)`

![Image46](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image46.webp)

#### Row 9 Function: Set Pre-defined Variable ( @OP_Reboot_If_Not_Logged_In@ = OP_Reboot_If_Not_Logged_In )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Reboot_If_Not_Logged_In`
- **Custom Field:** `OP_Reboot_If_Not_Logged_In (ENUM - COMPANY)`

![Image47](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image47.webp)

#### Row 10 Function: Set Pre-defined Variable ( @OP_Max_Missed_Prompts@ = OP_Max_Missed_Prompts )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Max_Missed_Prompts`
- **Custom Field:** `OP_Max_Missed_Prompts (STRING - COMPANY)`

![Image48](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image48.webp)

#### Row 11 Function: Set Pre-defined Variable ( @OP_Reboot_During_Suppress@ = OP_Reboot_During_Suppress )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Reboot_During_Suppress`
- **Custom Field:** `OP_Reboot_During_Suppress (ENUM - COMPANY)`

![Image49](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image49.webp)

#### Row 12 Function: Set Pre-defined Variable ( @OP_Icon@ = OP_Icon )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Icon`
- **Custom Field:** `OP_Icon (STRING - COMPANY)`

![Image50](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image50.webp)

#### Row 13 Function: Set Pre-defined Variable ( @OP_Header_Image@ = OP_Header_Image )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Header_Image`
- **Custom Field:** `OP_Header_Image (STRING - COMPANY)`

![Image51](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image51.webp)

#### Row 14 Function: Set Pre-defined Variable ( @OP_Show_Icon_On_Taskbar@ = OP_Show_Icon_On_Taskbar )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Show_Icon_On_Taskbar`
- **Custom Field:** `OP_Show_Icon_On_Taskbar (ENUM - COMPANY)`

![Image52](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image52.webp)

#### Row 15 Function: Set Pre-defined Variable ( @OP_Theme@ = OP_Theme )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Theme`
- **Custom Field:** `OP_Theme (ENUM - COMPANY)`

![Image53](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image53.webp)

#### Row 16 Function: Set Pre-defined Variable ( @OP_Time_Format@ = OP_Time_Format )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Time_Format`
- **Custom Field:** `OP_Time_Format (ENUM - COMPANY)`

![Image54](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image54.webp)

#### Row 17 Function: Set Pre-defined Variable ( @OP_Schedule_Window_Hours@ = OP_Schedule_Window_Hours )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Schedule_Window_Hours`
- **Custom Field:** `OP_Schedule_Window_Hours (STRING - COMPANY)`

![Image55](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image55.webp)

#### Row 18 Function: Set Pre-defined Variable ( @OP_Strict_Date@ = OP_Strict_Date )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Strict_Date`
- **Custom Field:** `OP_Strict_Date (ENUM - COMPANY)`

![Image56](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image56.webp)

#### Row 19 Function: Set Pre-defined Variable ( @OP_Display_Retry_Count@ = OP_Display_Retry_Count )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Display_Retry_Count`
- **Custom Field:** `OP_Display_Retry_Count (STRING - COMPANY)`

![Image57](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image57.webp)

#### Row 20 Function: Set Pre-defined Variable ( @OP_Display_Retry_Delay_Secs@ = OP_Display_Retry_Delay_Secs )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Display_Retry_Delay_Secs`
- **Custom Field:** `OP_Display_Retry_Delay_Secs (STRING - COMPANY)`

![Image58](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image58.webp)

#### Row 21 Function: Set Pre-defined Variable ( @OP_Title@ = OP_Title )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Title`
- **Custom Field:** `OP_Title (STRING - COMPANY)`

![Image59](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image59.webp)

#### Row 22 Function: Set Pre-defined Variable ( @OP_Regular_Message@ = OP_Regular_Message )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Regular_Message`
- **Custom Field:** `OP_Regular_Message (STRING - COMPANY)`

![Image60](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image60.webp)

#### Row 23 Function: Set Pre-defined Variable ( @OP_Final_Message@ = OP_Final_Message )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Final_Message`
- **Custom Field:** `OP_Final_Message (STRING - COMPANY)`

![Image61](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image61.webp)

#### Row 24 Function: Set Pre-defined Variable ( @OP_Reminder_Title@ = OP_Reminder_Title )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Reminder_Title`
- **Custom Field:** `OP_Reminder_Title (STRING - COMPANY)`

![Image62](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image62.webp)

#### Row 25 Function: Set Pre-defined Variable ( @OP_Reminder_Message@ = OP_Reminder_Message )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `OP_Reminder_Message`
- **Custom Field:** `OP_Reminder_Message (STRING - COMPANY)`

![Image63](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image63.webp)

#### Row 26 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `1800`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/reboot-prompts-start-and-track/script1.ps1)

![Image64](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image64.webp)

:::note

This row waits while the first prompt is shown, so it can take close to half an hour with the default settings. Raise the expected time if you raise OP_Regular_Timeout_Secs, OP_Display_Retry_Count or OP_Display_Retry_Delay_Secs.

:::

#### Row 27 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

![Image65](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image65.webp)

#### Row 28 Function: PowerShell script

- **Notes:** `<Leave it Blank>`
- **Use Generative AI Assist for script creation:** `False`
- **Expected time of script execution in seconds:** `300`
- **Continue on Failure:** `False`
- **Run As:** `System`
- **Operating System:** `Windows`
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/reboot-prompts-start-and-track/script2.ps1)

![Image66](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image66.webp)

#### Row 29 Function: Script Log

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Script Log Message:** `%Output%`

![Image67](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image67.webp)

#### Row 30 Function: Parse

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Variable Name:** `rebootPrompt`
- **Value:** `%Output%`

![Image68](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image68.webp)

:::note

The Parse function reads the JSON returned by Row 28. The later rows use its values as `@rebootPrompt:status@` and `@rebootPrompt:log@`.

:::

#### Row 31 Function: Set Custom Field ( OP_Reboot_Prompt_Status = @rebootPrompt:log@ )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `OP_Reboot_Prompt_Status`
- **Value:** `@rebootPrompt:log@`

![Image69](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image69.webp)

#### Row 32 Logic: If/Then

- **Logic Setup:** `Value` `@rebootPrompt:status@` `Contains` `Completed`

![Image70](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image70.webp)

Add one row inside the **If** block:

##### Row 32.1 Function: Set Custom Field ( OP_Enable_Reboot_Prompts = Disable )

- **Notes:** `<Leave it Blank>`
- **Continue on Failure:** `False`
- **Operating System:** `Windows`
- **Custom Field:** `OP_Enable_Reboot_Prompts`
- **Value:** `Disable`

![Image71](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image71.webp)

## Completed Task

![Image72](../../../static/img/docs/4637f69e-5c11-4d67-b070-d6a0fcf406d5/image72.webp)

## Attach the Task to the Monitor

The task isn't scheduled. The monitor runs it whenever the prompts need starting, the endpoint has restarted, or the prompts stopped.

1. Create the [Reboot Prompts Enabled](/docs/384f5044-5801-469b-be2d-6ad5b576fc31) group.
2. Create the [Reboot Prompts - Cycle Check](/docs/eb21bed4-fa1e-43be-b45e-f9a1aa769931) monitor, and select this task in its **Add Automation** setting.

## Output

- Script Log
- [OP_Reboot_Prompt_Status](/docs/dd631701-8ff8-43bc-9e46-8f7e797be3c4): the status and a short log of the run
- [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8): set to `Disable` after the endpoint restarts
- Log files of the run started by the task, in `C:\ProgramData\_Automation\Script\Invoke-RebootWithPrompt`: `Invoke-RebootWithPrompt-log.txt`, `Invoke-RebootWithPrompt-error.txt` and `Invoke-RebootWithPrompt-stderr.txt`
- Log files of the follow-up prompts, in `C:\ProgramData\_Automation\Script\Invoke-RebootPrompt`

## Changelog

### 2026-12-04

- Initial version of the document
