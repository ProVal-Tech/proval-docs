---
id: 'f77489aa-f239-481f-9394-7572d4b09de7'
slug: /f77489aa-f239-481f-9394-7572d4b09de7
title: 'Drive Error and Raid failure - NinjaOne'
title_meta: 'Drive Error and Raid failure - NinjaOne'
keywords: ['disk', 'raid', 'drive error', 'bad block', 'controller error', 'event log', 'condition', 'connectwise manage']
description: 'Detects drive and RAID errors on Windows devices from the System event log every hour and raises a NinjaOne alert and ConnectWise Manage ticket, with thresholds and exclusions set through custom fields.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-18
---

## Purpose

This solution warns you about failing disks before they cause an outage. Every hour, it checks each Windows server's System event log for disk errors and warnings, filters out known noise, and raises a NinjaOne alert with a ConnectWise Manage ticket when real drive or RAID errors appear.

It is made of one automation, six custom fields, one condition and one ConnectWise Manage ticket template. The [Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) condition runs the [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) automation every 60 minutes. The automation reads its thresholds and exclusions from the `cPVAL Drive Errors` custom fields, checks the event log, and returns a result code. The condition alerts on result code `1` and creates the ticket through its dedicated ticket template.

**Platform:** `NinjaOne`

### Key Capabilities

- **Hourly drive error check** – Reads Critical, Error and Warning events from the `disk` source in the System event log, so disk problems are caught within the hour.
- **Thresholds for frequent errors** – Controller errors (Event ID 11) and bad blocks (Event ID 7) alert only after a set number in the lookback window, which cuts noise from one-off errors.
- **Noise filtering** – Ignores retried reads and writes, paging errors, surprise removals, duplicate disk identifiers, capacity changes and drives that are not ready yet.
- **Optional exclusions** – Can skip virtual machines, ignore removable drives that are still attached, and ignore disks that are no longer attached.
- **Settings per client, site or device** – Values set in custom fields at the organization level can be overridden at the location or device level, or on the condition with the automation's script variables. The exclusions use Enable/Disable drop-downs in both places, so any level can switch a setting on or off explicitly.
- **Dedicated ticket template** – Tickets for this alert use their own ConnectWise Manage ticket template instead of Default, so they stay separate and can be customized without affecting other alerts.
- **Clear output** – Each run lists every setting and where its value came from, any disks it ignored, and the details of the errors it found.

### Important Caveats & Behavior

- **Result codes** – `0` = no drive errors (or a skipped virtual machine), `1` = drive errors found (alert), `2` = generic script failure. Result code `2` does not raise the drive error alert.
- **Number settings have no default** – Allowed Controller Errors, Allowed Bad Blocks and Lookback Minutes must each be set in a custom field or a script variable. If one is missing, the run stops with result code `2`, names the setting, and does not check the event log.
- **Lookback must match the schedule** – Keep Lookback Minutes at `60` for the hourly condition. A shorter lookback misses events; a longer one counts the same events in more than one run.
- **Exclude Disconnected Disks can hide a failed disk** – A failed internal disk that has dropped off the system also counts as no longer attached, so its errors are ignored while this is set to `Enable`. Set it to `Disable` for devices with standalone internal disks or software RAID.
- **Empty drop-downs count as Disable** – An Enable/Disable custom field with no value at any level is treated as `Disable`.
- **Script variables override custom fields** – A script variable that is filled in, or set to `Enable` or `Disable`, overrides the custom field on every device the condition runs on. Leave the script variables empty to let each client's custom fields decide.
- **RAID controller logs are not read** – The automation reads only the `disk` source. A degraded array is reported only when Windows also logs a disk error for it. Use the RAID vendor's own monitoring for array health.
- **Set values at the organization level** – Devices read the nearest value set on the device, its location or its organization. Values set only at the System level may not reach the automation; confirm on one device before relying on them.
- **Virtual machine detection** – Virtual machines are recognized from the device's manufacturer and model.

## How It Works

1. The condition runs the automation every 60 minutes on each Windows server in the policy.
2. The automation reads each setting from its script variable or, when that is empty, from its custom field.
3. If Skip Virtual Machines is on and the device is a virtual machine, the automation reports it as healthy and stops.
4. The automation reads Critical, Error and Warning events from the `disk` source in the System event log for the lookback window.
5. If the exclusions are on, it drops events from removable drives and from disks that are no longer attached, and lists those disks in the output.
6. It drops known-noise messages, groups the remaining events by Event ID, and applies the controller error and bad block thresholds.
7. It returns result code `0` when nothing is left, or `1` with the details of each error. If the check cannot run, it returns `2`.
8. On result code `1`, the condition raises an alert and creates a ConnectWise Manage ticket from the dedicated ticket template.

## Configuration Options

| | Custom Fields | Script Variables |
|---|---|---|
| **Where the value is set** | On the organization, location or device | On the condition or a single automation run |
| **Scope** | Every device under that organization, location or device | Every device the condition or run applies to |
| **Priority** | Used when the script variable is empty | Overrides the custom field |
| **Best for** | Standard values per client, with exceptions per site or device | Testing, or one condition that must use different values |

**How to choose:**

- Pick **Custom Fields** if you want each client to have its own values and the condition to stay the same everywhere.
- Pick **Script Variables** if you are testing on one device, or need a separate condition with fixed values.

## Prerequisites

- A NinjaOne account with permission to create custom fields, automations and conditions
- The ConnectWise Manage integration enabled in NinjaOne, with a service board that has a default team assigned
- Windows devices with PowerShell 5.1
- An agent policy for Windows servers to add the condition to

## Associated Content

### Automation

| Name | Purpose |
|---|---|
| [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) | Checks the System event log for drive and RAID errors and returns the result code the condition alerts on. Runs every 60 minutes from the condition. |

### Custom Fields

The automation reads these fields when its script variables are empty. They appear on the **Drive Errors and RAID Failures** tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b) | System, Organization, Location, Device | Integer | Controller errors (Event ID 11) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa) | System, Organization, Location, Device | Integer | Bad block errors (Event ID 7) allowed in the lookback window before alerting. |
| [cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09) | System, Organization, Location, Device | Integer | How far back, in minutes, the System event log is searched. |
| [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3) | System, Organization, Location, Device | Drop-down | Enable skips virtual machines and reports them as healthy. |
| [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d) | System, Organization, Location, Device | Drop-down | Enable ignores errors from drives attached by USB, SD, MMC or FireWire. |
| [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) | System, Organization, Location, Device | Drop-down | Enable ignores errors from disks that are no longer attached. |

### Condition

| Name | Type | Purpose |
|---|---|---|
| [Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) | Script Result Condition | Runs the automation every 60 minutes on Windows servers and alerts on result code `1` (drive errors found). |

### Ticket Template

| Name | Purpose |
|---|---|
| [Drive Error and Raid failure](/docs/8aef258f-fba2-45ae-9fc9-31940fe270ce) | ConnectWise Manage ticket template used by the condition instead of Default, so drive error tickets stay separate and can be customized. |

## Implementation

### Step 1: Create the custom fields

Create the six custom fields at **Administration > Devices > Device Custom Fields**, with the Automation permission set to Read Only. The three exclusion fields are drop-downs with the options `Enable` and `Disable`. Add all six to the **Drive Errors and RAID Failures** tab on the Windows Server and Windows Desktops and Laptops roles, and on the organization, location and system custom field tabs.

- [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
- [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
- [Custom Field: cPVAL Drive Errors Lookback Minutes](/docs/7fa4cf6e-875a-4d50-9e92-cf88f3be8c09)
- [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
- [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
- [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)

### Step 2: Set the values for each client

On each organization's **Drive Errors and RAID Failures** tab, set Allowed Controller Errors and Allowed Bad Blocks (for example `20`), set Lookback Minutes to `60`, and set each exclusion to `Enable` or `Disable`. Override any value on a location or device where it should differ.

### Step 3: Import the automation

Import the automation and leave its script variables empty so the custom field values are used.

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)

### Step 4: Create the ConnectWise Manage ticket template

In the NinjaOne ConnectWise Manage integration settings, open **Ticket Templates** and click **New Ticket Template**. Name it `Drive Error and Raid failure`, choose the service board (it must have a default team in ConnectWise Manage), and set the status, type, subtype, item and priority you use for hardware alerts. Choose what happens to the ticket when the condition resets.

- [CW Manage Ticket Template: Drive Error and Raid failure](/docs/8aef258f-fba2-45ae-9fc9-31940fe270ce)

### Step 5: Add the condition to your Windows server policies

Import the condition and add it to the agent policies for your Windows servers. Confirm it runs every 60 minutes and alerts on result code `1`, and select the **Drive Error and Raid failure** ticket template for ConnectWise Manage instead of Default.

- [Condition: Drive Error and Raid failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)

### Step 6: Test on one server

Run the automation on one physical server from the device's **Run Automation** menu.

You'll know it worked when the output lists every setting with `(custom field cpvalDriveErrors…)` after it and ends with `OK: No drive errors have been detected in the last 60 minutes.` and result code `0`. On a server with drive errors, the run ends with the error details and result code `1`, and a ticket is created from the **Drive Error and Raid failure** ticket template.

## FAQ

### Q: The run stopped with result code 2 and says a setting is missing. What should I check?

> One of the number settings has no value. Check these in order:
>
> 1. The custom field names match exactly, for example `cpvalDriveErrorsLookbackMinutes`.
> 2. The custom fields' Automation permission is Read Only or Read/Write.
> 3. The value is set on the organization, location or device, not only at the System level.
> 4. The output for that setting shows `not set`, not a warning that the custom field could not be read.

### Q: A server logged a few controller errors but no alert was raised. Why?

> Controller errors (Event ID 11) and bad blocks (Event ID 7) alert only when their count in the lookback window goes above the allowed number. Lower the value, or set it to `0` to alert on the first one.

### Q: I keep getting alerts for a USB drive that is no longer plugged in. How do I stop them?

> Set [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) to `Enable` for that device, location or organization. Read the warning on that field first: a failed internal disk that has dropped off is ignored too.

### Q: An exclusion shows "custom field … has no value, counted as Disable". Is that a problem?

> No. The setting is treated as `Disable`. If you meant to turn it on, set the custom field to `Enable` at the organization, location or device level.

### Q: Tickets for this alert are created with the wrong board or settings. What should I check?

> Make sure the condition uses the **Drive Error and Raid failure** ticket template and not Default, and that the template's service board has a default team assigned in ConnectWise Manage.

### Q: Does this detect a degraded RAID array?

> Only when Windows also logs a disk error for it. The automation reads the `disk` source in the System event log, not the RAID controller's own logs.

## Changelog

### 2026-12-18

- Initial version of the document