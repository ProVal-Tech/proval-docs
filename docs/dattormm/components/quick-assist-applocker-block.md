---
id: '70bdcac2-05ae-4d42-86d3-03ab8a3cf7d8'
slug: /70bdcac2-05ae-4d42-86d3-03ab8a3cf7d8
title: 'Quick Assist AppLocker Block'
title_meta: 'Quick Assist AppLocker Block'
keywords: ['quick-assist', 'applocker', 'block', 'remote-access', 'application-identity']
description: 'Blocks Microsoft Quick Assist on Windows devices with a local AppLocker policy, so it cannot open even if a user reinstalls it.'
tags: ['security', 'application', 'access-management', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-10
---

## Overview

Blocks Microsoft Quick Assist on Windows devices with a local AppLocker policy. Both the Microsoft Store version and the older built-in version are blocked, so Quick Assist cannot open even if a user reinstalls it. Quick Assist is often abused in tech support scams to take remote control of a device.

Run it once per device. The block stays in place after restarts. To remove it, run the component again with `Action` set to `Unblock`.

- The component does not uninstall Quick Assist. To remove it, use [Uninstall Quick Assist](/docs/74ba1c2f-b743-4d15-8e01-6e9ee764b22b). The two components can run in either order.
- Existing AppLocker rules on the device are kept. The component adds only its own Quick Assist rules and never turns on enforcement for an existing policy.
- Before every change, the current local AppLocker policy is backed up on the device.

## Dependencies

- Windows 10 version 2004 or later, or Windows 11, any edition. On older builds, AppLocker only blocks apps on Enterprise and Education editions.
- The Application Identity service must be able to run. The component sets it to start automatically and starts it.

## Implementation

1. Download the component [Quick Assist AppLocker Block](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/quick-assist-applocker-block.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/70bdcac2-05ae-4d42-86d3-03ab8a3cf7d8/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/70bdcac2-05ae-4d42-86d3-03ab8a3cf7d8/image1.webp)

## Examples

### Scenario 1: Standard Deployment

Run with all variables left at their defaults.

Expected output:

- No user on the device can open Quick Assist. Any Quick Assist window that is already open is closed.
- The Application Identity service is set to start automatically and is running.
- StdOut ends with `Success: Quick Assist is blocked by AppLocker on <computer name>.`


### Scenario 2: `Action`

Run with user parameter `Action = Unblock`.

Expected output:

- Only the Quick Assist rules added by this component are removed. Other AppLocker rules on the device are not changed.
- The Application Identity service is left running.
- StdOut ends with `Success: Removed <number> Quick Assist AppLocker rule(s) from <computer name>.`
- If the device has no rules from this component, StdOut ends with `Success: No Quick Assist AppLocker rules from this component were found on <computer name>. Nothing was changed.`

### Scenario 3: Device With an Existing AppLocker Policy

Run with all variables left at their defaults on a device that already has AppLocker rules, for example from a Group Policy.

Expected output:

- Only the Quick Assist block rules are added. The existing rules and their enforcement settings are not changed.
- If the existing policy enforces its rules, Quick Assist is blocked.
- If the existing policy is set to audit only or not configured, the job fails. The output states that Quick Assist is not blocked. Enforce the existing policy, then run the component again.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `Action` | `Selection` | `Block` | Action to perform. `Block` adds the Quick Assist AppLocker deny rules and enforces them. `Unblock` removes only the rules this component added. |

## Output

- StdOut  
- StdErr  
  - If the component fails, the job is marked as failed and StdErr shows a line that starts with `Failure:` and the reason.

- Backup of the local AppLocker policy, saved on the device before every change:
  - `C:\ProgramData\QuickAssistBlock\LocalAppLockerPolicy-<yyyyMMdd-HHmmss>.xml`

## Attachments

- [Quick Assist AppLocker Block](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/quick-assist-applocker-block.cpt)

## Changelog

### 2026-12-10

- Initial version of the document
