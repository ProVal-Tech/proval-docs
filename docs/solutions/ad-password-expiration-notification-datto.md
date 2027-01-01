---
id: '82763498-698a-4eff-8637-cc2c37ff37de'
slug: /82763498-698a-4eff-8637-cc2c37ff37de
title: 'AD Password Expiration Notification - Datto RMM'
title_meta: 'AD Password Expiration Notification - Datto RMM'
keywords: ['access-management', 'user-management', 'active-directory', 'ad', 'password-expiration', 'notification', 'datto', 'graph']
description: 'Datto RMM solution that emails Active Directory users before their password expires, using Microsoft Graph, and raises an alert when a user could not be notified.'
tags: ['active-directory', 'access-management', 'datto', 'email', 'notifications']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Purpose

This solution emails Active Directory users when their password is about to expire. A daily component finds the users and sends the emails through Microsoft Graph. A component monitor raises an alert, and a PSA ticket if configured, when someone could not be notified.

**Platform:** `Datto RMM`

### Key Capabilities

- **Email users** – Each user gets one email per password cycle, with optional extra reminders.
- **Helpdesk fallback** – Users without an email address are reported to the helpdesk address.
- **Alerting** – The monitor alerts when an email fails, a user can't be notified, or the setup is broken.
- **Report only** – Shows who would be notified without sending anything.

### Important Caveats & Behavior

- **Graph only** – SMTP is not supported. The domain controller needs outbound HTTPS to `login.microsoftonline.com` and `graph.microsoft.com`.
- **Off by default** – Nothing is sent for a site until `cpvalAdPasswordExpiryNotification` is `Enable` there.
- **Masked variables and extended logging** – If extended logging is turned on for components, Datto RMM writes masked variables to the Agent log in clear text. Rotate the secret if that was done on a domain controller.
- **Masking can't be changed later** – The `Masked` option is fixed once a variable is saved. If the secret was saved unmasked, delete the variable and create it again.
- **State is local** – If the PDC emulator role moves to another server, users in the window can get one more email from the new server.
- **Accepted is not delivered** – `Emailed user` means Microsoft accepted the message. Later bounces go to the sending mailbox.

## How It Works

1. The scheduled job runs on every domain controller of the site. Only the **PDC emulator** does the work, so each domain is processed once.
2. It reads every enabled user and the expiry date from `msDS-UserPasswordExpiryTimeComputed`.
3. For each user expiring within the window that isn't excluded:
   - **Has an email address:** the user gets the email.
   - **No email address:** the helpdesk address gets an email, if one is set. Otherwise the user is counted as an issue.
4. It writes the report to the job StdOut, and the issue count to `%ProgramData%\_Automation\Script\AD-PasswordExpirationNotification\NotificationState.json`. That file also remembers who was notified.
5. The component monitor reads the file and alerts when the issue count is above 0. The alert resolves after a run without issues, if auto-resolve is on.

## Prerequisites

- An app registration in the client's Microsoft Entra tenant with the Microsoft Graph **application** permission `Mail.Send` and admin consent.
- A client secret. Copy the secret **Value**, not the Secret ID. The Secret ID is a 36-character GUID and does not work.
- A sending mailbox in Exchange Online.
- Recommended: limit the app to the sending mailbox. Tenant-wide `Mail.Send` lets the app send as any mailbox. Use [RBAC for Applications](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac) in Exchange Online, and then don't also grant `Mail.Send` in Entra, because the two permissions add up.

## Associated Content

### Component

| Name | Purpose |
|---|---|
| [AD - Password Expiration Notification](/docs/2e4642db-a053-4c97-9f9a-06628038be5b) | Finds the expiring users and sends the emails. Schedule it daily at 6 AM on domain controllers. |

### Monitor

| Name | Type | Purpose |
|---|---|---|
| [AD - Password Expiration Notification Monitor](/docs/923d6154-f0c9-4887-8b06-eeed33db0d39) | Component Monitor | Alerts when the last run recorded one or more issues. |

### Global and Site Variables

Create each variable as a global variable with the value below. Add a site variable with the same name where a site needs its own value. The site value replaces the global value. `NotSet` means blank.

| Name | Global Value | Masked at Site | Purpose |
|---|---|---|---|
| `cpvalAdPasswordExpiryNotification` | `Disable` | No | Set to `Enable` on the site to turn notifications on. |
| `cpvalAdPasswordExpiryDays` | `7` | No | Notification window in days, from 1 to 60. |
| `cpvalAdPasswordExpiryReminderDays` | `NotSet` | No | Optional extra reminders, for example `3,1`. |
| `cpvalAdPasswordExpiryExclusions` | `NotSet` | No | Optional sAMAccountNames, separated by commas or new lines. `*` is allowed, for example `svc_*`. |
| `cpvalAdPasswordExpirySender` | `NotSet` | No | Mailbox that sends the emails. |
| `cpvalAdPasswordExpiryFallbackEmail` | `NotSet` | No | Optional helpdesk or PSA address(es), separated by semicolons. |
| `cpvalAdPasswordExpiryGraphTenantId` | `NotSet` | Optional | Entra tenant ID. |
| `cpvalAdPasswordExpiryGraphClientId` | `NotSet` | Optional | Application (client) ID. |
| `cpvalAdPasswordExpiryGraphClientSecret` | `NotSet` | **Yes** | Client secret Value. Never put a real secret in the global variable. |

### User-Defined Field

| Label | Number | Purpose |
|---|---|---|
| `AD Password Expiry` | Any free UDF, for example `29` | Shows the last run time, issue count and totals on each domain controller. Set the same number as the default of `UdfNumber`. |

### Filter

| Name | Type | Purpose |
|---|---|---|
| `PVAL - Domain Controllers` | Custom Device Filter | Service Name is `NTDS`. Selects every domain controller. |

## Implementation

### Step 1: Create the Global Variables

Go to `Setup > Global Settings > Variables` and add the nine variables with the global values shown above.

### Step 2: Reserve a User-Defined Field

The component writes a one-line summary of the last run to a user-defined field (UDF) on each domain controller. Reserve one UDF for this component only, because each run overwrites it.

1. Go to `Setup > Global Settings` and find the user-defined fields.
2. Pick a UDF that is not in use. A default label, such as `User-defined field 29`, suggests that it is free. Check a few devices to confirm that it holds no values.
3. Rename it to `AD Password Expiry` and save.
4. Note the UDF **number**, for example `29`. You need it in the next step.

The label is only for display. The component uses the number, so the script and the variable name `UdfNumber` must not be changed.

If no UDF is free, skip this step and leave `UdfNumber` blank. Emails and alerts work without it.

### Step 3: Create the Components

- [Component: AD - Password Expiration Notification](/docs/2e4642db-a053-4c97-9f9a-06628038be5b)
- [Component Monitor: AD - Password Expiration Notification Monitor](/docs/923d6154-f0c9-4887-8b06-eeed33db0d39)

The first component has the category `Scripts` and is used in the scheduled job. The second has the category `Monitors` and is used in the monitoring policy.

On the first component, select all nine variables under `Global & Site`. Select the entries with the scope `Global`, so the component works for every site.

On the same component, set the default value of the input variable `UdfNumber` to the number from Step 2, for example `29`. Enter the number only, not the UDF label. New jobs then use this UDF without further input.

### Step 4: Set the Site Variables

On the site, go to `Settings > Variables` and add the sender, helpdesk address, tenant ID, client ID and client secret. Tick `Masked` for the secret before saving. Leave notifications off for now.

### Step 5: Test

1. Run the component as a quick job on the PDC emulator with `ReportOnly` set to `True`. Check that the `Window` line in StdOut shows the **site's** values, for example its helpdesk address, and that the user list is right.
2. Add the site variable `cpvalAdPasswordExpiryNotification` = `Enable`.
3. Run it with `ReportOnly` set to `False` and your own address in `TestRecipient`. Check the emails you receive.
4. Clear `TestRecipient` and run it again. This run sends real emails to every user in the window.
5. Open the PDC emulator in Datto RMM and check that the UDF `AD Password Expiry` shows the summary. It can take a little while to appear. Runs with `ReportOnly` or `TestRecipient` don't update it.

You'll know it worked when StdOut shows `Signed in to Microsoft Graph.` and `No issues found.`

### Step 6: Schedule the Job

Create a scheduled job for the component. Run it daily at 6:00 AM, targeting the filter `PVAL - Domain Controllers`.

### Step 7: Create the Monitoring Policy

Create the policy described in [AD - Password Expiration Notification Monitor](/docs/923d6154-f0c9-4887-8b06-eeed33db0d39), targeting the same filter.

## FAQ

### Q: Can I run this without setting up Graph?

> Yes. Set `ReportOnly` to `True`. It works even when notifications are off for the site.

### Q: Why does the secret sign-in fail with AADSTS7000215?

> The secret is wrong. The usual cause is that the Secret ID was saved instead of the secret Value. Create a new secret and copy its Value.

### Q: Why does Graph return ErrorAccessDenied?

> The app has no `Mail.Send` application permission, admin consent is missing, or the app is limited to a different mailbox.

### Q: Does this cover users with a fine-grained password policy?

> Yes. The expiry date is calculated by Active Directory and includes fine-grained policies.

## Changelog

### 2026-12-31

- Initial version of the document