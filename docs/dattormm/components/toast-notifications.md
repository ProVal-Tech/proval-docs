---
id: '9c8aeac2-15b6-46e4-91c3-d393a6a0bff3'
slug: /9c8aeac2-15b6-46e4-91c3-d393a6a0bff3
title: 'Toast Notification'
title_meta: 'Toast Notification'
keywords: ['toast', 'notification', 'reminder', 'reboot', 'password-expiration', 'datto']
description: 'Datto RMM component that creates and schedules customizable Windows toast notifications, with optional buttons, images, deadlines and recurring delivery.'
tags: ['notifications', 'reboot', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Overview

Creates and schedules a Windows toast notification for the logged-on user, using the [Invoke-ToastNotification](/docs/426118d9-ff83-444e-9744-30a0e26cb490) agnostic script. It supports four notification types: Generic, PendingRebootUptime, PendingRebootCheck and ADPasswordExpiration. Notifications can include Reboot Now, Learn More, Snooze, Dismiss and Run Script buttons, custom images and a deadline.

Run it once per notification you want to set up. The notification itself is shown by a scheduled task on the device, which repeats on its own according to the `Repeat` variable and removes itself after `MaxOccurrences` (or after the first display when `Repeat` is `Once`). For the PendingRebootUptime, PendingRebootCheck and ADPasswordExpiration types, the notification is only shown on devices that meet the condition (uptime over `MaxUptimeDays`, a pending reboot, or a password expiring within `ADPasswordExpirationDays`). Devices that do not meet it get the scheduled task but no notification.

## Dependencies

- [Invoke-ToastNotification](/docs/426118d9-ff83-444e-9744-30a0e26cb490)

## Implementation

1. Download the component [Toast Notification](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/toast-notifications.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/add-to-group-pval.webp)

For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/sample-run.webp)

## Examples

### Example 1

Creates a generic notification with a reboot button, a "Learn More" button linking to a specified URL, and custom dismiss button text. Includes a deadline 30 days from the run time and a repeat setting of "Once."

```
Scenario          = Generic
RebootButton      = True
LearnMoreButton   = True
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

![Example 1](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example-1.webp)

### Example 2

Creates a generic notification with a reboot button, a "Learn More" button, and custom images for the logo and hero image sections. Images are supplied as URLs and downloaded locally before the notification is rendered.

```text
Scenario          = Generic
RebootButton      = True
LearnMoreButton   = True
LearnMoreUrl      = https://www.provaltech.com
DismissButtonText = Ignore
TitleText         = A Generic Notification
AttributionText   = www.provaltech.com
BodyText1         = First Line of generic notification
LogoImage         = https://labtech.provaltech.com/labtech/transfer/images/alogo.jpg
HeroImage         = https://labtech.provaltech.com/labtech/transfer/images/alogo.jpg
```

**Screenshot:**

![Example 2](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example-2.webp)

### Example 3

Creates a generic notification with a custom application name. The logo and hero images are supplied as bare file names and resolved from the built-in images in the package.

```text
Scenario            = Generic
RebootButton        = True
TitleText           = Your Feline Overlord
AttributionText     = TheLazyCat
BodyText1           = I've been lounging around and noticed that you haven't given me enough attention today.
BodyText2           = Please rectify this immediately by providing ample belly rubs and treats. Also, don't forget to fluff my favorite pillow.
NotificationAppName = Purrfect Alerts
LogoImage           = lazyCat.jpg
HeroImage           = lazyCat.jpg
```

**Screenshot:**

![Example 3](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example3.webp)

### Example 4

Creates a generic notification that repeats every 15 minutes and automatically stops after being displayed 5 times.

```text
Scenario            = Generic
RebootButton        = True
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

![Example 3](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example6.webp)

### Example 5

Creates a cat-themed notification with two options:

- "Restart Now" (reboot button) to feed the cat immediately by restarting the computer.
- "Feed at 8" (custom button) to run a script that schedules a forced restart at 8:00 PM.

The dismiss button is hidden, so the user must choose one of the two actions.

The script run by the "Feed at 8" button must already exist on the device. For this example, `C:\Temp\TimeToFeedCat.ps1` was created first with the following content:

### Powershell Example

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

Datto variables:

```
Scenario            = Generic
TitleText           = Your Cat Is Hungry!
AttributionText     = TheLazyCat
BodyText1           = It's time to feed your feline overlord.
BodyText2           = Restart now to feed me immediately, or schedule a restart at 8:00 PM by clicking 'Feed at 8'.
NotificationAppName = Hunger Alerts
LogoImage           = lazyCat.jpg
HeroImage           = lazyCat.jpg
RebootButton        = True
RunScriptButton     = True
RunScriptButtonText = Feed at 8
ScriptPath          = C:\Temp\TimeToFeedCat.ps1
ScriptContext       = System
ScriptStyle         = Hidden
HideDismissButton   = True
```

**Screenshot:**

![Example 7](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example4.webp)

- Windows notification when you click `Feed at 8`: 

![Feed on 8](../../../static/img/docs/9c8aeac2-15b6-46e4-91c3-d393a6a0bff3/example5.webp)

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `Scenario` | Selection | `Generic` | Notification type. Options: `Generic`, `PendingRebootUptime`, `PendingRebootCheck`, `ADPasswordExpiration`. |
| `RebootButton` | Boolean | `False` | Adds a `Reboot Now` button. Not supported with `ADPasswordExpiration`; the component fails if both are set. |
| `RunScriptButton` | Boolean | `False` | Adds a button that runs a PowerShell script when clicked. Requires `ScriptPath`. |
| `RunScriptButtonText` | String | -- | Label of the Run Script button. Blank uses the default. |
| `ScriptPath` | String | -- | Full path to the `.ps1` file to run when the Run Script button is clicked, for example `C:\Scripts\MyScript.ps1`. The file must exist on the device. |
| `ScriptContext` | Selection | `System` | Account the Run Script button's script runs as. Options: `User`, `System`. |
| `ScriptStyle` | Selection | `Interactive` | Whether the Run Script button's script shows a window. Options: `Hidden`, `Interactive`. |
| `LearnMoreButton` | Boolean | `False` | Adds a `Learn More` button. Requires `LearnMoreUrl`. |
| `LearnMoreUrl` | String | -- | URL opened by the `Learn More` button. Must start with `http://` or `https://`. |
| `SnoozeButton` | Boolean | `False` | Adds a `Snooze` button. Ignored when `LearnMoreButton` is `True`. |
| `DismissButtonText` | String | -- | Text of the dismiss button. Blank uses the default. |
| `HideDismissButton` | Boolean | `False` | Hides the dismiss button. |
| `TitleText` | String | -- | **Required.** Title of the notification. |
| `AttributionText` | String | | **Required.** Attribution text, such as a company name or website. |
| `BodyText1` | String | -- | **Required.** Main text of the notification body. |
| `BodyText2` | String | -- | Second line of text, shown below `BodyText1`. Blank shows no second line. |
| `LogoImage` | String | -- | URL, local path or built-in image name (for example `lazyCat.jpg`) for the logo image. A URL is downloaded to the component's working folder first; if the download fails, the URL is passed as-is. Blank uses the default logo. |
| `HeroImage` | String | | URL, local path or built-in image name for the large image at the top of the notification. Handled the same way as `LogoImage`. Blank uses the default image. |
| `Deadline` | String | -- | Deadline shown in the notification. Enter a date (`yyyy-MM-dd HH:mm:ss`, `yyyy-MM-dd HH:mm` or `yyyy-MM-dd`) or a whole number of days from the run time, for example `30`. PowerShell expressions such as `$((Get-Date).AddDays(30))` are not accepted. |
| `NotificationAppName` | String | `Windows PowerShell` | Application name shown on the notification. |
| `MaxUptimeDays` | String | -- | Whole number. Uptime in days after which the notification is shown. Used only with `PendingRebootUptime`. |
| `ADPasswordExpirationDays` | String | -- | Whole number. Days before password expiration when reminders start. Used only with `ADPasswordExpiration`. |
| `Repeat` | String | -- | How often the notification repeats. Options: `Once`, `Hourly`, `Daily`, `Weekly`, `Monthly`, `AtLogon`, `<n>Minutes`, `<n>Hours`, `<n>Days` (for example `30Minutes`). A minimum of 30 minutes between notifications is recommended. |
| `MaxOccurrences` | String | -- | Whole number. Number of notifications to show before the scheduled tasks are removed. Blank with a recurring `Repeat` means the notification repeats until it is removed manually. Forced to `1` when `Repeat` is `Once`. |

## Output

- Activity Log
- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Invoke-ToastNotification\Invoke-ToastNotification-log.txt`
  - `C:\ProgramData\_Automation\Script\Invoke-ToastNotification\Invoke-ToastNotification-error.txt`
- Notification engine logs on the device:
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\ToastNotification.log`
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\Stop-ToastNotification-log.txt`
  - `C:\ProgramData\_Automation\Script\New-ToastNotification\Stop-ToastNotification-error.txt`

## Attachments

- [Toast Notification](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/toast-notifications.cpt)

## Changelog

### 2026-12-03

- Initial version of the document