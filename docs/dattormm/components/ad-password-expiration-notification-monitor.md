---
id: '923d6154-f0c9-4887-8b06-eeed33db0d39'
slug: /923d6154-f0c9-4887-8b06-eeed33db0d39
title: 'AD - Password Expiration Notification Monitor'
title_meta: 'AD - Password Expiration Notification Monitor'
keywords: ['active-directory', 'ad', 'password-expiration', 'monitor', 'alert', 'datto']
description: 'Datto RMM component monitor that alerts when the AD - Password Expiration Notification component could not notify a user or failed.'
tags: ['active-directory', 'alerting', 'datto', 'monitoring']
draft: false
unlisted: false
last_update:
  date: 2027-01-01
---

## Overview

Alerts when the last run of [AD - Password Expiration Notification](/docs/2e4642db-a053-4c97-9f9a-06628038be5b) recorded one or more issues. The alert lists the affected users and any error. The monitor only reads a local file, so it never sends email.

Domain controllers without a recorded result report healthy. That includes servers that aren't the PDC emulator and sites where notifications are off.

## Dependencies

- [Component: AD - Password Expiration Notification](/docs/2e4642db-a053-4c97-9f9a-06628038be5b)
- [Solution - AD Password Expiration Notification - Datto RMM](/docs/82763498-698a-4eff-8637-cc2c37ff37de)

## Implementation

### Step 1: Add the Component

**Import it**

1. Download the component [AD - Password Expiration Notification Monitor](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-password-expiration-notification-monitor.cpt) from the attachments.
2. Go to `Automation > Components`, click on the `Import` button and select the downloaded file.
3. Add the component to the `PVAL` group.

### Step 2: Create the Monitoring Policy

1. Go to `Policies > Monitoring` and create the policy `xPVAL - AD Password Expiration Notification`.
2. Click `Add Monitor` and select the monitor type `Component`.
3. Click `Select a Component Monitor`, search for `AD - Password Expiration Notification Monitor` and select it.
4. Configure the monitor:

   | Setting | Value |
   |---|---|
   | Execute the Component Monitor every (minutes) | `60` |
   | Raise an alert of priority | `Moderate` |
   | Auto resolve the alert if it is no longer applicable | On, with the shortest interval |
   | Create ticket | On, if the PSA integration is configured |
   | Ticket subject | `AD password expiration notification issue` |

5. Click `Add Monitor`.
6. Add the target `Domain Controllers`, then click `Save and Deploy Now`.

If the component is edited later, push the policy again so the change reaches the devices.

### Step 3: Check the Result

Open the monitor on the PDC emulator. After a live run of the notification component without issues, it shows `Healthy. Last run ...`.

Runs with `ReportOnly` or `TestRecipient` don't record a result, so they neither raise nor clear an alert.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `StaleAfterHours` | String | -- | Also alerts when the last recorded run is older than this many hours. Blank or `0` means off. For a daily job, use `48`. |

The monitor doesn't use any global or site variables.

## When It Alerts

| Condition | Alert |
|---|---|
| The last run recorded one or more issues | Yes |
| The last run is older than `StaleAfterHours` | Yes, if the variable is set |
| The monitor can't read the state file, or `StaleAfterHours` isn't a whole number | Yes |
| The last run had no issues | No |
| The server isn't the PDC emulator, notifications are off, or no live run has happened yet | No |

The alert clears after the next live run without issues. Issues are users who couldn't be notified, emails that failed, and configuration, sign-in or script errors.

## Output

Healthy, after a live run:

```text
STATUS=Healthy. Last run 2027-01-01 06:00. Expiring: 2 | Emailed: 1 | Helpdesk: 0 | Already notified: 1 | No email: 0 | Failed: 0 | Script errors: 0
```

Healthy, with no recorded result:

```text
STATUS=Healthy. No active result on this domain controller.
```

Alert, with the details shown in the diagnostic text:

```text
STATUS=AD password expiration notifications for contoso.local: 1 issue(s) in the run of 2027-01-01 06:00
Expiring: 1 | Emailed: 0 | Helpdesk: 0 | Already notified: 0 | No email: 1 | Failed: 0 | Script errors: 0
jdoe: No email address - NOT NOTIFIED
```

## FAQ

### Q: Why can't I find the component when I add the monitor to a policy?

> Search for the name that ends in `Monitor`. The component `AD - Password Expiration Notification` has the category `Scripts` and is used in the scheduled job, so it isn't listed there. If the monitor component is missing too, check that its category is `Monitors` and that its component level isn't above your own.

### Q: What do I do when it alerts?

> Read the diagnostic text. For `NOT NOTIFIED`, add an email address to the user in Active Directory or set `cpvalAdPasswordExpiryFallbackEmail`. For a sign-in or send error, see the FAQ in the [solution document](/docs/82763498-698a-4eff-8637-cc2c37ff37de).

## Attachments

- [AD - Password Expiration Notification Monitor](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/ad-password-expiration-notification-monitor.cpt)

## Changelog

### 2027-01-01

- Initial version of the document