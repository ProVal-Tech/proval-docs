---
id: '43472f80-bfce-4ceb-b993-b4222c11c097'
slug: /43472f80-bfce-4ceb-b993-b4222c11c097
title: 'Toast Notification'
title_meta: 'Toast Notification'
keywords: ['toast', 'notification', 'reminder', 'reboot', 'password-expiration', 'vsa']
description: 'Kaseya VSA agent procedure that creates and schedules customizable Windows toast notifications, with optional buttons, images, deadlines and recurring delivery.'
tags: ['notifications', 'reboot', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Summary

Creates and schedules a Windows toast notification for the logged-on user, using the [Invoke-ToastNotification](/docs/426118d9-ff83-444e-9744-30a0e26cb490) agnostic script. It supports four notification types: Generic, PendingRebootUptime, PendingRebootCheck and ADPasswordExpiration. Notifications can include Reboot Now, Learn More, Snooze, Dismiss and Run Script buttons, custom images and a deadline.

Run it once per notification you want to set up. The notification itself is shown by a scheduled task on the device, which repeats on its own according to the `Repeat` prompt and removes itself after `MaxOccurrences` (or after the first display when `Repeat` is `Once`). For the PendingRebootUptime, PendingRebootCheck and ADPasswordExpiration types, the notification is only shown on devices that meet the condition (uptime over `MaxUptimeDays`, a pending reboot, or a password expiring within `ADPasswordExpirationDays`). Devices that do not meet it get the scheduled task but no notification.

The procedure saves the prompt values to a parameter file on the device and runs the `Invoke-ToastNotification-KI.ps1` implementation script from VSA Shared Files. The implementation script checks the values, downloads the agnostic script and verifies its code signature, runs it, and confirms that the notification task was created. An invalid prompt value is reported in the procedure log, and no notification is set up. The procedure supports Windows 10 and later.

## Sample Run

![Sample Run](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Sample-run.webp)

## Dependencies

- [Invoke-ToastNotification](/docs/426118d9-ff83-444e-9744-30a0e26cb490)
- `Invoke-ToastNotification-KI.ps1` in `Manage Files` > `Shared Files` > `PVAL`

## Variables

Leave a prompt blank to use its default. Yes or No prompts accept `Yes`, `No`, `Y`, `N`, `True`, `False`, `1` and `0`, and a blank value means `No`. No prompt value can contain a double quote (`"`), and the text prompts (`TitleText`, `AttributionText`, `BodyText1`, `BodyText2`, `DismissButtonText`, `RunScriptButtonText` and `NotificationAppName`) cannot contain `&`, `<` or `>`.

| Name | Required | Default | Description |
| ---- | -------- | ------- | ----------- |
| `NotificationType` | No | `Generic` | Notification type. Options: `Generic`, `PendingRebootUptime`, `PendingRebootCheck`, `ADPasswordExpiration`. |
| `TitleText` | No | See [Default texts](#default-texts) | Title of the notification. |
| `AttributionText` | No | `IT Support` | Attribution text, such as a company name or website. |
| `BodyText1` | For `Generic` | See [Default texts](#default-texts) | Main text of the notification. Required for `Generic`. The other types use their default text when it is blank. |
| `BodyText2` | No | See [Default texts](#default-texts) | Second line of text, shown below `BodyText1`. The default text is used only when `BodyText1` and `BodyText2` are both blank. |
| `RebootButton` | No | `No` | Adds a `Reboot Now` button. Ignored for `ADPasswordExpiration`, with a note in the procedure log. |
| `LearnMoreButton` | No | `No` | Adds a `Learn More` button. Requires `LearnMoreUrl`. |
| `LearnMoreUrl` | When `LearnMoreButton` is `Yes` | -- | Address opened by the `Learn More` button. Must start with `http://` or `https://` and cannot contain spaces, `&`, `<` or `>`. Use a short link for an address that contains `&`. |
| `SnoozeButton` | No | `No` | Adds a `Snooze` button. Ignored when `LearnMoreButton` is `Yes`, with a note in the procedure log. |
| `DismissButtonText` | No | `Dismiss` | Text of the dismiss button. |
| `HideDismissButton` | No | `No` | Hides the dismiss button. |
| `RunScriptButton` | No | `No` | Adds a button that runs a PowerShell script when clicked. Requires `ScriptPath`. |
| `RunScriptButtonText` | No | `RunScript` | Label of the Run Script button. |
| `ScriptPath` | When `RunScriptButton` is `Yes` | -- | Full path of the `.ps1` file run by the Run Script button, for example `C:\Scripts\MyScript.ps1`. The file must already exist on the device. |
| `ScriptContext` | No | `User` | Account the Run Script button's script runs as. Options: `User`, `System`. |
| `ScriptStyle` | No | `Hidden` | Whether the Run Script button's script shows a window. Options: `Hidden`, `Interactive`. |
| `LogoImage` | No | Built-in logo | URL, local path or built-in image name (for example `lazyCat.jpg`) for the logo image. The agnostic script downloads a URL, copies a local file or finds the built-in image. If that fails, the default logo is used. |
| `HeroImage` | No | Built-in image | URL, local path or built-in image name for the large image at the top of the notification. Handled the same way as `LogoImage`. |
| `Deadline` | No | -- | Deadline shown in the notification. Enter a date (`yyyy-MM-dd HH:mm:ss` or `yyyy-MM-dd HH:mm`) or a whole number of days from the run time, for example `30`. Must be in the future. |
| `NotificationAppName` | No | `Windows PowerShell` | Application name shown on the notification. |
| `MaxUptimeDays` | No | `30` | Whole number from 1 to 3650. Uptime in days after which the notification is shown. Used only with `PendingRebootUptime`. |
| `ADPasswordExpirationDays` | No | `7` | Whole number from 1 to 365. Days before password expiration when reminders start. Used only with `ADPasswordExpiration`. |
| `Repeat` | No | `Once` | How often the notification repeats. Options: `Once`, `Hourly`, `Daily`, `Weekly`, `Monthly`, `AtLogon`, `<n>Minutes`, `<n>Hours`, `<n>Days` (for example `30Minutes`). The interval must be from 1 minute to 31 days. A minimum of 30 minutes between notifications is recommended. |
| `MaxOccurrences` | No | -- | Whole number from 0 to 100000. Number of notifications to show before the scheduled tasks are removed. Blank or `0` with a recurring `Repeat` means the notification repeats until it is removed manually, with a note in the procedure log. Not used when `Repeat` is `Once`. |

### Default texts

| NotificationType | TitleText | BodyText1 | BodyText2 |
| ---------------- | --------- | --------- | --------- |
| `Generic` | IT Notification | None, the prompt is required | None |
| `PendingRebootUptime` | Restart Required | Your computer has not been restarted for a long time. Regular restarts keep it secure and running smoothly. | Please save your work and restart your computer as soon as possible. |
| `PendingRebootCheck` | Restart Required | Updates or changes that need a restart have been installed on your computer. | Please save your work and restart your computer as soon as possible. |
| `ADPasswordExpiration` | Password Expiration | Your password will expire soon. | Please change it before it expires: press Ctrl+Alt+Delete and select Change a password. |

## Examples

### Example 1

Creates a generic notification with a reboot button, a "Learn More" button linking to a specified URL, and custom dismiss button text. Includes a deadline 30 days from the run time and a repeat setting of "Once."

```text
NotificationType  = Generic
RebootButton      = Yes
LearnMoreButton   = Yes
LearnMoreUrl      = https://www.provaltech.com
DismissButtonText = Ignore
TitleText         = A Generic Notification
AttributionText   = www.provaltech.com
BodyText1         = First Line of generic notification
BodyText2         = Second Line of generic notification
Deadline          = 30
Repeat            = Once
```

**Screenshot:**

![Example 1](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Example1.webp)

### Example 2

Creates a generic notification with a reboot button, a "Learn More" button, and custom images for the logo and hero image sections. Images are supplied as URLs and downloaded locally before the notification is rendered.

```text
NotificationType  = Generic
RebootButton      = Yes
LearnMoreButton   = Yes
LearnMoreUrl      = https://www.provaltech.com
DismissButtonText = Ignore
TitleText         = A Generic Notification
AttributionText   = www.provaltech.com
BodyText1         = First Line of generic notification
LogoImage         = https://labtech.provaltech.com/labtech/transfer/images/alogo.jpg
HeroImage         = https://labtech.provaltech.com/labtech/transfer/images/alogo.jpg
```

**Screenshot:**

![Example 2](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Example2.webp)

### Example 3

Creates a generic notification with a custom application name. The logo and hero images are supplied as bare file names and resolved from the built-in images in the package.

```text
NotificationType    = Generic
RebootButton        = Yes
TitleText           = Your Feline Overlord
AttributionText     = TheLazyCat
BodyText1           = I've been lounging around and noticed that you haven't given me enough attention today.
BodyText2           = Please rectify this immediately by providing ample belly rubs and treats. Also, don't forget to fluff my favorite pillow.
NotificationAppName = Purrfect Alerts
LogoImage           = lazyCat.jpg
HeroImage           = lazyCat.jpg
```

**Screenshot:**

![Example 3](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/example3.webp)

### Example 4

Creates a generic notification that repeats every 15 minutes and automatically stops after being displayed 5 times.

```text
NotificationType    = Generic
RebootButton        = Yes
TitleText           = Your Feline Overlord
AttributionText     = TheLazyCat
BodyText1           = I've been lounging around and noticed that you haven't given me enough attention today.
BodyText2           = Please rectify this immediately by providing ample belly rubs and treats. Also, don't forget to fluff my favorite pillow.
NotificationAppName = Purrfect Alerts
LogoImage           = lazyCat.jpg
HeroImage           = lazyCat.jpg
Repeat              = 15Minutes
MaxOccurrences      = 5
```

**Screenshot:**

![Example 4](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Example4.webp)

### Example 5

Creates a cat-themed notification with two options:

- "Restart Now" (reboot button) to feed the cat immediately by restarting the computer.
- "Feed at 8" (custom button) to run a script that schedules a forced restart at 8:00 PM.

The dismiss button is hidden, so the user must choose one of the two actions.

The script run by the "Feed at 8" button must already exist on the device. For this example, `C:\Temp\TimeToFeedCat.ps1` was created first with the following content:

#### PowerShell Example

```PowerShell
$now = Get-Date
$eightPMToday = Get-Date -Hour 20 -Minute 0 -Second 0

if ($now -lt $eightPMToday) {
    $targetTime = $eightPMToday
} else {
    $targetTime = $eightPMToday.AddDays(1)
}

$secondsUntil8PM = [int]($targetTime - $now).TotalSeconds
Shutdown -f -r -t $secondsUntil8PM
```

VSA prompts:

```text
NotificationType    = Generic
TitleText           = Your Cat Is Hungry!
AttributionText     = TheLazyCat
BodyText1           = It's time to feed your feline overlord.
BodyText2           = Restart now to feed me immediately, or schedule a restart at 8:00 PM by clicking 'Feed at 8'.
NotificationAppName = Hunger Alerts
LogoImage           = lazyCat.jpg
HeroImage           = lazyCat.jpg
RebootButton        = Yes
RunScriptButton     = Yes
RunScriptButtonText = Feed at 8
ScriptPath          = C:\Temp\TimeToFeedCat.ps1
ScriptContext       = System
ScriptStyle         = Hidden
HideDismissButton   = Yes
```

**Screenshot:**

![Example 5](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Example5.webp)

- Windows notification when you click `Feed at 8`:

![Feed at 8](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Example6.webp)

## Implementation

1. Export the agent procedure from ProVal's VSA RMM instance.  
   **Name:** `Toast Notification`  

   The export will download the necessary XML file.  

2. Import this XML file into the partner's VSA RMM instance.  

3. Export the `Invoke-ToastNotification-KI.ps1` from the ProVal's Internal VSA. This is also placed under the below path:  
`Manage Files` > `Shared Files` > `PVAL` > `Invoke-ToastNotification-KI.ps1`  

    ![Image 1](../../../static/img/docs/43472f80-bfce-4ceb-b993-b4222c11c097/Managed-files.webp)  

    #### ``Do not edit this file. It is code-signed, and any change makes the procedure stop with an `Invalid File Signature` entry in the procedure log.``

4. Map the `Invoke-ToastNotification-KI.ps1` into the `100th` step of the script in the client's environment.

## Output

- Agent Procedure Log
- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Invoke-ToastNotification\Invoke-ToastNotification-log.txt`
  - `C:\ProgramData\_Automation\Script\Invoke-ToastNotification\Invoke-ToastNotification-error.txt`
- Prompt values saved by the procedure:
  - `C:\ProgramData\_Automation\Script\Invoke-ToastNotification\Invoke-ToastNotification-Param.Json`
- Notification engine logs on the device:
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\ToastNotification.log`
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\Stop-ToastNotification-log.txt`
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\Stop-ToastNotification-error.txt`

### Procedure log entries

| Entry | Meaning |
| ----- | ------- |
| `Success: ...` | The notification is scheduled. The entry names the scheduled task and the repeat setting. |
| `Failure: ...` | The agnostic script ran, but the notification was not scheduled. The `Log Content:` and `ERROR:` entries show why. |
| `Invalid Parameter: ...` | A prompt value cannot be used. The entry names the prompt. No notification is set up; correct the value and run the procedure again. |
| `Note: ...` | An option was ignored (for example `SnoozeButton` together with `LearnMoreButton`), `MaxOccurrences` is not set for a recurring notification, or no user is logged on. |
| `Log Content: ...` | The lines the agnostic script wrote to its log during this run. |
| `ERROR: ...` | Errors logged by the agnostic script, such as an image that could not be downloaded. The notification can still be scheduled; the `Success:` or `Failure:` entry gives the result. |
| `Invalid File Signature. ...` | The implementation script or the agnostic script failed its code-signature check, so neither ran. |
| `Failed to download the agnostic script. ...` | The device could not download the agnostic script and has no local copy of it. |
| `Unsupported operating system. ...` | The device runs a Windows version older than Windows 10. |

## Changelog

### 2026-12-16

- Initial version of the document