---
id: 'f77489aa-f239-481f-9394-7572d4b09de7'
slug: /f77489aa-f239-481f-9394-7572d4b09de7
title: 'Drive Error and Raid failure - NinjaOne'
title_meta: 'Drive Error and Raid failure - NinjaOne'
keywords: ['disk', 'raid', 'drive error', 'bad block', 'controller error', 'event log', 'condition']
description: 'Detects drive and RAID errors on Windows devices from the System event log every hour and raises a NinjaOne alert, with thresholds and exclusions set through custom fields.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-17
---

## Purpose

This solution warns you about failing disks before they cause an outage. Every hour, it checks each Windows server's System event log for disk errors and warnings, filters out known noise, and raises a NinjaOne alert when real drive or RAID errors appear.

It is made of one automation, six custom fields and one condition. The [Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition runs the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation every 60 minutes. The automation reads its thresholds and exclusions from the `cPVAL Drive Errors` custom fields, checks the event log, and returns a result code that the condition alerts on.

**Platform:** `NinjaOne`

### Key Capabilities

- **Hourly drive error check** – Reads Critical, Error and Warning events from the `disk` source in the System event log, so disk problems are caught within the hour.
- **Thresholds for frequent errors** – Controller errors (Event ID 11) and bad blocks (Event ID 7) alert only after a set number in the lookback window, which cuts noise from one-off errors.
- **Noise filtering** – Ignores retried reads and writes, paging errors, surprise removals, duplicate disk identifiers, capacity changes and drives that are not ready yet.
- **Optional exclusions** – Can skip virtual machines, ignore removable drives that are still attached, and ignore disks that are no longer attached.
- **Settings per client, site or device** – Values set in custom fields at the organization level can be overridden at the location or device level, or on a single run with the automation's script variables.
- **Clear output** – Each run lists every setting and where its value came from, any disks it ignored, and the details of the errors it found.

### Important Caveats & Behavior

- **Number settings have no default** – Allowed Controller Errors, Allowed Bad Blocks and Lookback Minutes must each be set in a custom field or a script variable. If one is missing, the run stops with result code `1`, names the setting, and does not check the event log.
- **Lookback must match the schedule** – Keep Lookback Minutes at `60` for the hourly condition. A shorter lookback misses events; a longer one counts the same events in more than one run.
- **Exclude Disconnected Disks can hide a failed disk** – A failed internal disk that has dropped off the system also counts as no longer attached, so its errors are ignored while this is checked. Leave it unchecked for devices with standalone internal disks or software RAID.
- **Checkbox script variables can only turn a setting on** – An unchecked script variable falls back to the custom field. To turn a setting off, uncheck the custom field.
- **RAID controller logs are not read** – The automation reads only the `disk` source. A degraded array is reported only when Windows also logs a disk error for it. Use the RAID vendor's own monitoring for array health.
- **Set values at the organization level** – Devices read the nearest value set on the device, its location or its organization. Values set only at the System level may not reach the automation; confirm on one device before relying on them.
- **Virtual machine detection** – Virtual machines are recognized from the device's manufacturer and model.

## How It Works

1. The condition runs the automation every 60 minutes on each Windows server in the policy.
2. The automation reads each setting from its script variable or, when that is empty or unchecked, from its custom field.
3. If Skip Virtual Machines is on and the device is a virtual machine, the automation reports it as healthy and stops.
4. The automation reads Critical, Error and Warning events from the `disk` source in the System event log for the lookback window.
5. If the exclusions are on, it drops events from removable drives and from disks that are no longer attached, and lists those disks in the output.
6. It drops known-noise messages, groups the remaining events by Event ID, and applies the controller error and bad block thresholds.
7. It returns result code `0` when nothing is left, or `2` with the details of each error. The condition raises an alert on result code `2`.

## Configuration Options

| | Custom Fields | Script Variables |
|---|---|---|
| **Where the value is set** | On the organization, location, or device | On the condition or a single automation run |
| **Scope** | Every device under that organization, location, or device | Every device the condition or run applies to |
| **Priority** | Used when the script variable is empty or unchecked | Overrides the custom field |
| **Best for** | Standard values per client, with exceptions per site or device | Testing, or one condition that must use different values |

**How to choose:**

- Pick **Custom Fields** if you want each client to have its own values and the condition to stay the same everywhere.
- Pick **Script Variables** if you are testing on one device, or need a separate condition with fixed values.

## Prerequisites

- A NinjaOne account with permission to create custom fields, automations and conditions
- Windows devices with PowerShell 5.1
- An agent policy for Windows servers to add the condition to

## Associated Content

### Automation

| Name | Purpose |
|---|---|
| [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) | Checks the System event log for drive and RAID errors and returns the result code the condition alerts on. Runs every 60 minutes from the condition. |

### Custom Fields

The automation reads these fields when its script variables are empty or unchecked. They appear on the **Drive Errors and RAID Failures** tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b) | System, Organization, Location, Device | Integer | Controller errors (Event ID 11) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa) | System, Organization, Location, Device | Integer | Bad block errors (Event ID 7) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09) | System, Organization, Location, Device | Integer | How far back, in minutes, the System event log is searched. |
| [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3) | System, Organization, Location, Device | Checkbox | Skips virtual machines and reports them as healthy. |
| [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d) | System, Organization, Location, Device | Checkbox | Ignores errors from drives attached by USB, SD, MMC or FireWire. |
| [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) | System, Organization, Location, Device | Checkbox | Ignores errors from disks that are no longer attached. |

### Condition

| Name | Type | Purpose |
|---|---|---|
| [Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) | Script Result Condition | Runs the automation every 60 minutes on Windows servers and alerts on result code `2` (drive errors found). |

## Implementation

### Step 1: Create the custom fields

Create the six custom fields at **Administration > Devices > Device Custom Fields**, with the Automation permission set to Read Only. Add them to the **Drive Errors and RAID Failures** tab on the Windows Server and Windows Desktops and Laptops roles, and on the organization, location and system custom field tabs.

- [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
- [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
- [Custom Field: cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09)
- [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
- [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
- [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)

### Step 2: Set the values for each client

On each organization's **Drive Errors and RAID Failures** tab, set Allowed Controller Errors and Allowed Bad Blocks (for example `20`), set Lookback Minutes to `60`, and check the exclusions you want. Override any value on a location or device where it should differ.

### Step 3: Import the automation

Import the automation and leave its script variables empty so the custom field values are used.

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)

### Step 4: Add the condition to your Windows server policies

Import the condition and add it to the agent policies for your Windows servers. Confirm it runs every 60 minutes and alerts on result code `2`, and set its severity, priority and ticketing to match your alerting process.

- [Condition: Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)

### Step 5: Test on one server

Run the automation on one physical server from the device's **Run Automation** menu.

You'll know it worked when the output lists every setting with `(custom field cpvalDriveErrors…)` after it and ends with `OK: No drive errors have been detected in the last 60 minutes.`, or with the details of the drive errors found.

## FAQ

### Q: The run stopped with result code 1 and says a setting is missing. What should I check?

> One of the number settings has no value. Check these in order:
>
> 1. The custom field names match exactly, for example `cpvalDriveErrorsLookbackMinutes`.
> 2. The custom fields' Automation permission is Read Only or Read/Write.
> 3. The value is set on the organization, location or device, not only at the System level.
> 4. The output for that setting shows `not set`, not a warning that the custom field could not be read.

### Q: A server logged a few controller errors but no alert was raised. Why?

> Controller errors (Event ID 11) and bad blocks (Event ID 7) alert only when their count in the lookback window goes above the allowed number. Lower the value, or set it to `0` to alert on the first one.

### Q: I keep getting alerts for a USB drive that is no longer plugged in. How do I stop them?

> Check [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) for that device, location or organization. Read the warning on that field first: a failed internal disk that has dropped off is ignored too.

### Q: A checkbox shows "custom field … has no value". Is that a problem?

> No. The setting is treated as off. If you meant to turn it on, check the custom field and save it.

### Q: Does this detect a degraded RAID array?

> Only when Windows also logs a disk error for it. The automation reads the `disk` source in the System event log, not the RAID controller's own logs.

## Changelog

### 2026-12-17

- Initial version of the document