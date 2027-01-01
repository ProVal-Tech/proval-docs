---
id: '2e4642db-a053-4c97-9f9a-06628038be5b'
slug: /2e4642db-a053-4c97-9f9a-06628038be5b
title: 'AD - Password Expiration Notification'
title_meta: 'AD - Password Expiration Notification'
keywords: ['active-directory', 'ad', 'password-expiration', 'notification', 'email', 'graph', 'datto']
description: 'Datto RMM component that emails Active Directory users through Microsoft Graph when their password expires within the notification window.'
tags: ['active-directory', 'access-management', 'datto', 'email', 'notifications']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Overview

Emails every enabled Active Directory user whose password expires within the notification window (7 days by default), through Microsoft Graph. Users without an email address are reported to the helpdesk address.

Run it daily on all domain controllers. Only the PDC emulator does the work. Other domain controllers and other devices finish successfully without changes to Active Directory or any email.

## Dependencies

- [Solution - AD Password Expiration Notification - Datto RMM](/docs/82763498-698a-4eff-8637-cc2c37ff37de)
- [Strapper](/docs/8cde08f1-4884-4c86-ad94-12912392399f), installed automatically. If the server can't reach ProVal's File Server or can't load Strapper, the component still sends the emails and writes the same log files without it.

## Implementation

1. Download the component [AD - Password Expiration Notification](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-password-expiration-notification.cpt) from the attachments.
2. After downloading the file, click on the `Import` button in the Datto RMM interface.
3. Select the component just downloaded and add it to the Datto RMM interface.
4. Add the component to the `PVAL` group.
5. Open the component and check that all nine `cpvalAdPasswordExpiry` variables are selected under `Global & Site`. A variable that isn't selected reaches the component as blank.
6. Set the default value of the input variable `UdfNumber` to the number of the UDF reserved for this component, for example `29`. The UDF must be renamed to `AD Password Expiry` first. See [Step 2 of the solution document](/docs/82763498-698a-4eff-8637-cc2c37ff37de#step-2-reserve-a-user-defined-field).

For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

### Component Settings

| Setting | Value |
|---|---|
| Category | `Scripts` |
| Script type | `PowerShell` |
| Timeout | `1800` seconds |
| Post-condition | StdOut contains `ISSUES FOUND`. Optional. Shows the job as Warning. |

## Examples

### Scenario 1: Standard Deployment

Run with all variables left at their defaults, on a site where notifications are enabled.

![Image](../../../static/img/docs/2e4642db-a053-4c97-9f9a-06628038be5b/image.webp)

Expected output:

- Each user in the window gets one email per password cycle.
- StdOut lists every user in the window with a status, followed by the totals.

### Scenario 2: ReportOnly

Run with `ReportOnly = True`.

![Image](../../../static/img/docs/2e4642db-a053-4c97-9f9a-06628038be5b/image-1.webp)

Expected output:

- StdOut lists who would be notified. No email is sent, and the state file and monitor result don't change.
- Graph settings aren't needed, and notifications don't have to be enabled for the site.

### Scenario 3: TestRecipient

Run with `TestRecipient = you@yourdomain.com`.

![Image](../../../static/img/docs/2e4642db-a053-4c97-9f9a-06628038be5b/image-2.webp)

Expected output:

- Every email goes to that address, with `[TEST - intended for <address>]` in the subject.
- The state file and monitor result don't change, so users still get their real email later.

### Scenario 4: EmailReport

Run with `EmailReport = True`.

![Image](../../../static/img/docs/2e4642db-a053-4c97-9f9a-06628038be5b/image-3.webp)

Expected output:

- After the user emails, the helpdesk address gets the report as a table. It isn't sent on days when no user is in the window.

## Datto Variables

### Input Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `ReportOnly` | Boolean | `False` | Reports without sending email or changing the state file. |
| `TestRecipient` | String | -- | Sends every email to this address instead of the user or helpdesk. The state file isn't changed. Blank means normal delivery. |
| `EmailReport` | Boolean | `False` | Also emails the report to `cpvalAdPasswordExpiryFallbackEmail`. |
| `UdfNumber` | String | Number of the reserved UDF, for example `29` | UDF number from 1 to 300 that receives a one-line summary of the run. Enter the number only, not the label. **Each run overwrites that UDF**, so don't share it with another component. Blank means no UDF is used. |

### Global & Site Variables

See the table in the [solution document](/docs/82763498-698a-4eff-8637-cc2c37ff37de).

## Statuses

| Status | Meaning | Counts as an Issue |
|---|---|---|
| `Emailed user` | Microsoft accepted the email to the user. | No |
| `No email address - helpdesk emailed` | The user has no email address, so the helpdesk address was emailed. | No |
| `Already notified` | Notified in an earlier run of this password cycle. | No |
| `No email address - NOT NOTIFIED` | No email address, and no helpdesk address is set. | Yes |
| `FAILED: <reason>` | The email was refused. The next run tries again. | Yes |

A configuration, sign-in or script error also counts as an issue. The job finishes as failed when any email failed or an error occurred.

## UDF Values

Each domain controller has its own value in the UDF `AD Password Expiry`.

| Device | Value |
|---|---|
| PDC emulator | Run time, issue count and totals |
| PDC emulator, notifications off | `Notifications disabled` |
| Other domain controllers | `Not the PDC emulator` |

Runs with `ReportOnly` or `TestRecipient` don't update the UDF.

## Output

- Job StdOut and StdErr
- UDF `AD Password Expiry`, when `UdfNumber` is set
- Files on the PDC emulator, in `C:\ProgramData\_Automation\Script\AD-PasswordExpirationNotification\`:
  - `NotificationState.json`
  - `AD-PasswordExpirationNotification-log.txt`
  - `AD-PasswordExpirationNotification-error.txt`

## Attachments

- [AD - Password Expiration Notification](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-password-expiration-notification.cpt)

## Changelog

### 2026-12-31

- Initial version of the document