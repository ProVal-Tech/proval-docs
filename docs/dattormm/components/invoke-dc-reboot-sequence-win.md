---
id: 'e49ffe2e-9644-4f2d-a825-2279d54dabfd'
slug: /e49ffe2e-9644-4f2d-a825-2279d54dabfd
title: 'Invoke - DC Reboot Sequence [WIN]'
title_meta: 'Invoke - DC Reboot Sequence [WIN]'
keywords: ['domain controller', 'reboot', 'fsmo', 'pdc emulator', 'active directory', 'maintenance']
description: 'Reboots domain controllers one at a time with a gap between them, and only when the partner DC(s) are online.'
tags: ['active-directory', 'datto', 'reboot', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-23
---

## Overview

Reboots domain controllers one at a time with a gap between reboots (30 minutes by default). Before each DC reboots, it checks that its partner DC(s) are online; if they are not, that reboot is skipped and the DC stays up.

Run it as **one job that targets all the DCs at the same time**, on whatever schedule the maintenance window needs (for example, monthly). Each DC works out its own place in the reboot order, waits for its turn, and reboots only itself. The component first checks that the device is a domain controller. On a device that is not, or on a DC that is not in the reboot order, it makes no change and exits with code `1`. With `RunMode` left at its default (`Validate only - no reboot`), nothing is ever rebooted.

The reboot order is:

- **`DCRebootOrder` set:** the DCs in the order listed (names or IP addresses).
- **`DCRebootOrder` blank:** by FSMO role. DCs that hold no FSMO role (ADCs) go first, other FSMO role holders next, and the PDC Emulator last.

## Dependencies

- Windows Server domain controllers with the Datto RMM agent and PowerShell 5.1 or later.
- Ping (ICMP) allowed between the domain controllers.
- TCP 53, 88 and 389 between the domain controllers when `CheckADServicePorts = True`. AD replication already needs these ports.
- The ActiveDirectory PowerShell module, which is normally present on domain controllers. If it is missing, the component reads the DC list through .NET instead.

## Implementation

1. Download the component [Invoke - DC Reboot Sequence [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/invoke-dc-reboot-sequence-win.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/add-to-group-.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/pval.webp)
5. Create the job that runs the component on the domain controllers, and set its variables.  
    i. Create a scheduled job (or a quick job for an immediate run) that targets **every DC in the reboot order**. Each DC can only reboot itself, so a DC that does not run the job is not rebooted.  
    ii. Add the component `Invoke - DC Reboot Sequence [WIN]`, then close the component pane to return to the job page. The component's variables are shown there with their default values.  
    iii. Change the variables for this run. See [Examples](#examples) for common settings and [Datto Variables](#datto-variables) for every variable. Values set on a job apply to that job only; the component's defaults do not change.  
    iv. Set the schedule and save the job, or run it now.  
    v. To change the settings later, go to `Automation` > `Jobs`, edit the job, and update the variable values. The next run uses the new values.

`Important` Run the job once with `RunMode = WhatIf - dry run, no reboot` before the first live run (see [Example 5](#example-5)).

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/sample-run.webp)

## Examples

Unless an example says otherwise, the domain has two DCs, `DCServer1` (no FSMO role) and `DCServer2` (PDC Emulator), and one job targets both at 02:00. Variables not listed are left at their defaults. Every variable appears in at least one example; see [Using variables together](#using-variables-together) for which ones combine.

### Example 1

Validates the reboot plan without rebooting anything. Each DC shows the component variables, the reboot order (by FSMO role, because `DCRebootOrder` is blank), each DC's partners, a reachability check of every DC, and a summary with `Ready` or `WouldSkip` for each DC. The job ends with exit code `0` when all checks pass for that DC, or `1` when one would fail.

```text
RunMode = Validate only - no reboot
```

**Screenshot:**

![Example 1](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example1.webp)

### Example 2

Reboots both DCs in FSMO role order. `DCServer1` checks that `DCServer2` answers ping and restarts about one minute later. `DCServer2` waits 30 minutes, checks that `DCServer1` is back online, then restarts at about 02:30. If `DCServer1` is not back online after 3 attempts, `DCServer2` skips its reboot and stays up, and its job ends with exit code `1` (`SKIPPED DCServer2: Partner check failed`).

```text
RunMode               = Live - reboot
MinutesBetweenReboots = 30
WaitForTurnInOrder    = True
```

**Screenshot:**

![Example 2](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example2.webp)

### Example 3

Reboots the DCs in a fixed order given by name, instead of FSMO role order. The `Ordering` line in the log shows `Manual order (role-based ordering suspended)`. If the PDC Emulator is not last in the list, the log shows a note and the listed order is still followed.

```text
RunMode       = Live - reboot
DCRebootOrder = DCServer1,DCServer2
```

**Screenshot:**

![Example 3](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example3.webp)

### Example 4

Same as Example 3, with IP addresses instead of names; names and IP addresses can also be mixed. Use each DC's main IP address (the one registered in DNS) so the component can match it to the DC in Active Directory. Each DC recognises itself by any IP address on its network adapters.

```text
RunMode       = Live - reboot
DCRebootOrder = 10.0.0.11,10.0.0.12
```

**Screenshot:**

![Example 4](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example4.webp)

### Example 5

Dry run before the first live run. Every check runs, but nothing is rebooted and the turn wait is skipped: a DC whose turn is later shows `WhatIf: would wait 30 minute(s) for this DC's turn.`, and each DC ends with `What if: Performing the operation "Restart domain controller"` and exit code `0` when its checks pass. Check that each DC shows the expected place in the order (for example `#1 of 2`) and that the `Partners` column of the reboot plan is filled for every DC.

```text
RunMode       = WhatIf - dry run, no reboot
DCRebootOrder = DCServer1,DCServer2
```

**Screenshot:**

![Example 5](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example5.webp)

### Example 6

Three DCs with a 45-minute gap: `DCServer1` and `DCServer3` hold no FSMO role, and `DCServer2` is the PDC Emulator. One job targets all three at 02:00. The order by FSMO role is `DCServer1`, `DCServer3`, `DCServer2` (DCs with no FSMO role alphabetically, PDC Emulator last), so they restart at about 02:00, 02:45 and 03:30, each after checking that the other two DCs are online. `DCServer2`'s job runs for about 92 minutes, inside the 2-hour component timeout. Keep (number of DCs - 1) x `MinutesBetweenReboots` under about 110 minutes, or raise the timeout.

```text
RunMode               = Live - reboot
MinutesBetweenReboots = 45
```

**Screenshot:**

![Example 6](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example6.webp)

### Example 7

Uses two separate jobs at their own times instead of one job, with each job naming the other DC as its partner. `WaitForTurnInOrder = False` makes each DC run its checks as soon as its job starts (`No turn wait (WaitForTurnInOrder = False): running the checks now.`), so the 30-minute gap comes from the job schedules. Leaving `PartnerDCsToCheck` blank in both jobs works the same way, because each DC then checks the other DC in `DCRebootOrder`. Leaving `WaitForTurnInOrder = True` would make `DCServer2` wait another 30 minutes after its job starts, a 60-minute gap.

Job 1 - targets `DCServer1`, scheduled at 02:00:

```text
RunMode            = Live - reboot
DCRebootOrder      = DCServer1,DCServer2
WaitForTurnInOrder = False
PartnerDCsToCheck  = DCServer2
```

Job 2 - targets `DCServer2`, scheduled at 02:30:

```text
RunMode            = Live - reboot
DCRebootOrder      = DCServer1,DCServer2
WaitForTurnInOrder = False
PartnerDCsToCheck  = DCServer1
```

**Screenshot:**

![Example 7](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example7.webp)

### Example 8

Adds a DC outside the reboot plan as a partner. The HQ site has `DCServer1` (PDC Emulator), and the site `Branch-Site` has `DCServer3` and `DCServer4` (no FSMO roles). One job targets `DCServer3` and `DCServer4`. `LimitToADSite` keeps the plan to the branch DCs (`DCServer3` first, then `DCServer4`), and `PartnerDCsToCheck` makes each branch DC reboot only when `DCServer1` **and** the other branch DC are online. List the plan's own DCs as well as the extra server: if `PartnerDCsToCheck` named only `DCServer1`, the branch DCs would no longer check each other.

```text
RunMode           = Live - reboot
LimitToADSite     = Branch-Site
PartnerDCsToCheck = DCServer1,DCServer3,DCServer4
```

**Screenshot:**

![Example 8](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example8.webp)

### Example 9

Three DCs in a fixed order, where it is enough for one other DC to be online. If `DCServer3` is already offline (for example, under repair), `DCServer1` and `DCServer2` still reboot in turn, because each finds at least one other DC online. With the default `All`, both would be skipped. The check stops at the first partner that answers.

```text
RunMode                = Live - reboot
DCRebootOrder          = DCServer1,DCServer2,DCServer3
PartnersRequiredOnline = Any - at least one partner DC online
```

**Screenshot:**

![Example 9](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example9.webp)

### Example 10

Checks that the partner DC's Active Directory services are answering, not just that it answers ping. A partner passes only when it also accepts connections on DNS (53), Kerberos (88) and LDAP (389), shown as `Partner DCServer1: ping OK, TCP 53/88/389 OK`. If a port is still closed after all attempts (for example, AD is still starting), the reboot is skipped with `ping OK but TCP 389 not answering`.

```text
RunMode             = Live - reboot
CheckADServicePorts = True
ADServicePortList   = 53,88,389
```

**Screenshot:**

![Example 10](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example10.webp)

### Example 11

Same as Example 10 for DCs that do not run DNS (DNS is hosted elsewhere). Only Kerberos (88) and LDAP (389) are tested. `ADServicePortList` is used only when `CheckADServicePorts = True`.

```text
RunMode             = Live - reboot
CheckADServicePorts = True
ADServicePortList   = 88,389
```

**Screenshot:**

![Example 11](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example11.webp)

### Example 12

Gives a slow-starting partner DC more time before the next DC gives up: up to 10 attempts, 60 seconds apart (about 10 minutes), instead of the default 3 attempts, 30 seconds apart. Each attempt sends 4 pings. Both variables apply to every check, including the AD port check when `CheckADServicePorts = True`.

```text
RunMode                = Live - reboot
OnlineCheckAttempts    = 10
SecondsBetweenAttempts = 60
```

**Screenshot:**

![Example 12](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example12.webp)

### Example 13

Reboots only the DCs in one AD site, in FSMO role order, leaving one of them out. `Branch-Site` has `DCServer3`, `DCServer4` and `DCServer5`; `DCServer5` is left out, so the job targets `DCServer3` and `DCServer4`, which check each other as partners. The log shows `Filtered to AD site 'Branch-Site'` and an `Excluded DCServer5...` line. A targeted DC that is left out of the plan exits with code `1` (`This computer (...) is not in the reboot plan`) and is not rebooted. Both variables apply only when `DCRebootOrder` is blank.

```text
RunMode       = Live - reboot
LimitToADSite = Branch-Site
ExcludeDCs    = DCServer5
```

**Screenshot:**

![Example 13](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example13.webp)

### Example 14

Reads the DCs and their FSMO roles from a named domain, here `example.local`, instead of the DC's own domain. Each server in `DCRebootOrder` is matched to a DC of that domain to show its role. A server that is not found (for example a typing mistake or a member server) shows as `Unverified` with the warning `'<name>' could not be confirmed as a DC of 'example.local'`, and the listed order is still followed. That server is never rebooted: if the job runs on it, the job stops at the domain controller check with exit code `1` (`This computer (...) is not a domain controller`). A `Validate only - no reboot` run shows that server as `WouldSkip` (`not confirmed as a DC`), so run it first to catch typing mistakes. `DomainName` blank means the DC's own domain.

```text
RunMode       = Live - reboot
DomainName    = example.local
DCRebootOrder = DCServer1,DCServer2
```

**Screenshot:**

![Example 14](../../../static/img/docs/e49ffe2e-9644-4f2d-a825-2279d54dabfd/Example14.webp)

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `RunMode` | Selection | `Validate only - no reboot` | `Validate only`: show the plan, roles and reachability, no reboot. `WhatIf`: run every check and the turn logic without rebooting. `Live`: reboot this DC when its turn comes and the checks pass. |
| `DCRebootOrder` | String | *(blank)* | DC names or IP addresses in reboot order, comma-separated, e.g. `DCServer1,DCServer2`. Blank = order by FSMO role (ADCs first, PDC Emulator last). |
| `MinutesBetweenReboots` | String | `30` | Minutes between DC reboots (0-1440). Each DC waits (its place in the order - 1) x this value. `0` = no gap. |
| `WaitForTurnInOrder` | Selection | `True` | `True`: one job runs on all DCs at the same time and each DC waits for its turn. `False`: no wait; use when each DC has its own job at its own time. |
| `PartnerDCsToCheck` | String | *(blank)* | Servers that must be online before this DC reboots, comma-separated. Blank = all the other DCs in the plan. A DC never checks itself, so in a job that targets several DCs either leave it blank, or list **every DC in the plan** plus any extra servers (Example 8). If it names only some of them, the DCs left out are not checked, and a DC whose only listed partner is itself has nothing to check, so its reboot is skipped. |
| `PartnersRequiredOnline` | Selection | `All - every partner DC must be online` | `All`: every partner DC must be online. `Any`: at least one partner DC must be online. |
| `CheckADServicePorts` | Selection | `False` | `True`: partners must also accept connections on the ports in `ADServicePortList`, not just answer ping. |
| `ADServicePortList` | String | `53,88,389` | TCP ports tested when `CheckADServicePorts = True`, comma-separated. Remove `53` if a DC does not run DNS. |
| `DomainName` | String | *(blank)* | Domain to read the DCs and FSMO roles from. Blank = the DC's own domain. |
| `LimitToADSite` | String | *(blank)* | Role-based order only. Limit the plan to the DCs in this AD site. Blank = all sites. Ignored when `DCRebootOrder` is set. |
| `ExcludeDCs` | String | *(blank)* | Role-based order only. DCs to leave out, comma-separated. Blank = none. Ignored when `DCRebootOrder` is set. |
| `OnlineCheckAttempts` | String | `3` | Attempts per server before it counts as offline (1-10). Each attempt sends 4 pings. |
| `SecondsBetweenAttempts` | String | `30` | Seconds between attempts (0-600). |

> **Job timeout:** the component timeout is 2 hours. The last DC's job runs for about (number of DCs - 1) x `MinutesBetweenReboots` minutes plus a few minutes of checks, so with a 30-minute gap it covers up to 4 DCs. Raise the timeout in the component for more DCs or a longer gap.

### Using variables together

| Variable | Use it together with | Has no effect when | Example |
| -------- | -------------------- | ------------------ | ------- |
| `RunMode` | Every other variable | - | 1, 2, 5 |
| `DCRebootOrder` | `PartnerDCsToCheck`, `PartnersRequiredOnline`, `DomainName` | - (when set, `LimitToADSite` and `ExcludeDCs` are ignored) | 3, 4, 9, 14 |
| `MinutesBetweenReboots` | `WaitForTurnInOrder = True` | `WaitForTurnInOrder = False` (the job schedules set the gap) | 2, 6 |
| `WaitForTurnInOrder` | `True`: one job on all DCs at the same time. `False`: one job per DC at its own time | - | 2, 7 |
| `PartnerDCsToCheck` | `PartnersRequiredOnline`, `LimitToADSite`, separate jobs per DC | - | 7, 8 |
| `PartnersRequiredOnline` | Two or more partners (other DCs in the plan, or `PartnerDCsToCheck`) | Only one partner (`All` and `Any` then mean the same) | 9 |
| `CheckADServicePorts` | `ADServicePortList`, `OnlineCheckAttempts`, `SecondsBetweenAttempts` | - | 10, 11 |
| `ADServicePortList` | `CheckADServicePorts = True` | `CheckADServicePorts = False` | 10, 11 |
| `DomainName` | Role-based order, `DCRebootOrder` | - | 14 |
| `LimitToADSite` | `ExcludeDCs`, `PartnerDCsToCheck` | `DCRebootOrder` is set | 8, 13 |
| `ExcludeDCs` | `LimitToADSite` | `DCRebootOrder` is set | 13 |
| `OnlineCheckAttempts` | `SecondsBetweenAttempts`, `CheckADServicePorts` | - | 12 |
| `SecondsBetweenAttempts` | `OnlineCheckAttempts`, `CheckADServicePorts` | `OnlineCheckAttempts = 1` (there is no second attempt) | 12 |

Combinations to avoid:

- **`PartnerDCsToCheck` naming only some of the DCs in a shared job.** A DC never checks itself, so a DC whose only listed partner is itself has nothing to check and is skipped, and the DCs no longer check each other. Leave it blank, or list every DC in the plan plus any extra servers (Example 8).
- **`WaitForTurnInOrder = True` with separate jobs at staggered times.** The two gaps add up, so 30-minute schedules become a 60-minute gap (Example 7).
- **`DCRebootOrder` together with `LimitToADSite` or `ExcludeDCs`.** The site filter and exclusions are ignored, with a warning in the log.
- **A job that does not target every DC in the plan.** Each DC can only reboot itself, so a DC that does not run the job is not rebooted.
- **(number of DCs - 1) x `MinutesBetweenReboots` over about 110 minutes** without raising the 2-hour component timeout. The last DC's job is stopped before its turn, and that DC is not rebooted.

## Output

- Activity Log  
  - Component variables and the values used for the run.
  - `This computer :` every name and IPv4 address the DC is recognised by.
  - The domain controller check, for example `Domain controller check passed: DomainRole 5, primary domain controller.` On a device that is not a DC: `This computer (...) is not a domain controller (DomainRole 3, member server). Nothing to do.`
  - The reboot plan (order, role, FSMO roles, site, partners), the turn wait, the target and partner checks, and the reboot result.
  - A summary table and the exit code:

    | Exit code | Meaning |
    | --------- | ------- |
    | `0` | Reboot scheduled, or `Validate only` / `WhatIf` found no issues |
    | `1` | Skipped (a check failed), this device is not a domain controller, or it is not in the reboot plan |
    | `2` | The reboot command failed |
    | `3` | Invalid variable value or configuration error |

- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\DCRebootSequence\DCReboot_<yyyyMMdd_HHmmss>.log`
  - `C:\ProgramData\_Automation\Script\DCRebootSequence\DCReboot_<yyyyMMdd_HHmmss>.csv`

- Windows System event log: event ID `1074` records each restart with the comment `Invoke-DCRebootSequence: partner DC check passed, planned maintenance restart`.

## Attachments

- [Invoke - DC Reboot Sequence [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/invoke-dc-reboot-sequence-win.cpt)

## Changelog

### 2026-12-21

- Initial version of the document