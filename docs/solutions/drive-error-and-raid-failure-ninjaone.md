---
id: 'f77489aa-f239-481f-9394-7572d4b09de7'
slug: /f77489aa-f239-481f-9394-7572d4b09de7
title: 'Drive Error and Raid Failure - NinjaOne'
title_meta: 'Drive Error and Raid Failure - NinjaOne'
keywords: ['disk', 'raid', 'drive error', 'bad block', 'controller error', 'event log', 'condition', 'connectwise manage']
description: 'Checks the System event log on Windows servers for drive and RAID errors every hour and raises a NinjaOne alert and ConnectWise Manage ticket.'
tags: ['disk', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Purpose

This solution warns you about failing disks before they cause an outage. Every hour, it checks each Windows server's System event log for new disk errors, and raises a NinjaOne alert with a ConnectWise Manage ticket when it finds them.

It is made of one automation, six custom fields, one condition and one ConnectWise Manage ticket template.

**Platform:** `NinjaOne`

### Key Capabilities

- **Hourly check** – Finds new disk errors within the hour.
- **No missed events** – Each check starts from the time of the last run, so a server that was offline is checked from where it left off.
- **Allowed counts** – Controller errors and bad blocks alert only when they go above the number you allow.
- **Noise filtering** – Ignores known harmless disk messages.
- **Optional exclusions** – Can skip virtual machines, removable drives and disconnected disks.
- **Settings per client, site or device** – Set values on the organization and override them on a location or device.

### Important Caveats & Behavior

- **Two values are required** – Set Allowed Controller Errors and Allowed Bad Blocks. If either is missing, the check does not run.
- **Do not edit Last Runtime** – The automation fills in this field. If it is empty, the last 1 hour is checked.
- **Manual runs count as a check** – The condition does not check the same events again after a manual run.
- **Exclude Disconnected Disks can hide a failed disk** – A failed internal disk can also show as disconnected. Set this to `Disable` for devices with standalone internal disks or software RAID.
- **RAID controller logs are not read** – A degraded array is reported only when Windows also logs a disk error for it. Use the RAID vendor's own monitoring for array health.

## How It Works

1. The condition runs the automation every 60 minutes on each Windows server in the policy.
2. The automation reads its settings and the time of its last run from the custom fields.
3. It checks the System event log for disk errors logged since the last run.
4. It ignores known harmless messages and the disks you chose to exclude.
5. If the errors are above the allowed counts, the condition raises an alert and creates a ConnectWise Manage ticket.
6. The automation saves the time of this run for the next check.

## Prerequisites

- A NinjaOne account with permission to create custom fields, automations and conditions
- The ConnectWise Manage integration enabled in NinjaOne, with a service board that has a default team assigned
- Windows devices with PowerShell 5.1
- An agent policy for Windows servers

## Associated Content

### Automation

| Name | Purpose |
|---|---|
| [Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497) | Checks the System event log for drive and RAID errors logged since its last run. |

### Custom Fields

These fields appear on the **Drive Errors and RAID Failures** tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b) | System, Organization, Location, Device | Integer | Controller errors allowed since the last run before alerting. |
| [cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa) | System, Organization, Location, Device | Integer | Bad block errors allowed since the last run before alerting. |
| [cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3) | System, Organization, Location, Device | Drop-down | Enable skips virtual machines. |
| [cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d) | System, Organization, Location, Device | Drop-down | Enable ignores errors from drives attached by USB, SD, MMC or FireWire. |
| [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) | System, Organization, Location, Device | Drop-down | Enable ignores errors from disks that are no longer attached. |
| [cPVAL Drive Errors Last Runtime](/docs/80d05cab-37af-4bac-a129-463fed671d6e) | Device | Text | Stores the time of the last run. Filled in by the automation. |

### Condition

| Name | Type | Purpose |
|---|---|---|
| [Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e) | Script Result Condition | Runs the automation every 60 minutes on Windows servers and alerts when drive errors are found. |

### Ticket Template

| Name | Purpose |
|---|---|
| [Drive Error and Raid Failure](/docs/8aef258f-fba2-45ae-9fc9-31940fe270ce) | ConnectWise Manage ticket template used by the condition instead of Default. |

## Implementation

### Step 1: Create the custom fields

Create the six custom fields at **Administration > Devices > Device Custom Fields** and add them to the **Drive Errors and RAID Failures** tab. Set the Automation permission to **Read/Write** for Last Runtime and **Read Only** for the other five.

- [Custom Field: cPVAL Drive Errors Allowed Controller Errors](/docs/ce8294c6-49f9-4467-b144-27a21e4f3f8b)
- [Custom Field: cPVAL Drive Errors Allowed Bad Blocks](/docs/c701ccfc-1890-424a-b9c7-6c6f335497fa)
- [Custom Field: cPVAL Drive Errors Skip Virtual Machines](/docs/a2858624-4268-4e86-b1df-0943a5b2cfb3)
- [Custom Field: cPVAL Drive Errors Exclude Removable Media](/docs/b9179baa-5e3f-4aa2-8bb5-b433ea7fc36d)
- [Custom Field: cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93)
- [Custom Field: cPVAL Drive Errors Last Runtime](/docs/80d05cab-37af-4bac-a129-463fed671d6e)

### Step 2: Set the values for each client

On each organization's **Drive Errors and RAID Failures** tab, set Allowed Controller Errors and Allowed Bad Blocks (for example `20`), and set each exclusion to `Enable` or `Disable`. Override any value on a location or device where it should differ. Leave Last Runtime empty.

### Step 3: Import the automation

Import the automation and leave its script variables empty so the custom field values are used.

- [Automation: Drive Error and Raid Failure](/docs/b592c941-008e-4963-9fac-758aaf295497)

### Step 4: Create the ConnectWise Manage ticket template

In the NinjaOne ConnectWise Manage integration settings, open **Ticket Templates** and click **New Ticket Template**. Name it `Drive Error and Raid Failure`, choose the service board, and set the status, type and priority you use for hardware alerts.

- [CW Manage Ticket Template: Drive Error and Raid Failure](/docs/8aef258f-fba2-45ae-9fc9-31940fe270ce)

### Step 5: Add the condition to your Windows server policies

Import the condition and add it to the agent policies for your Windows servers. Select the **Drive Error and Raid Failure** ticket template instead of Default.

- [Condition: Drive Error and Raid Failure - Servers](/docs/4e712e69-4c89-4909-bdc6-e318cf27df3e)

### Step 6: Test on one server

Run the automation on one physical server from the device's **Run Automation** menu.

You'll know it worked when the last line of the output starts with `Success:` and cPVAL Drive Errors Last Runtime has a value on that device. If the server has drive errors, the last line starts with `Failure: Drive Error Detected on` instead.

## FAQ

### Q: The output says "Settings without a valid number". What should I check?

> 1. Allowed Controller Errors and Allowed Bad Blocks are set on the organization, location or device.
> 2. The custom field names match exactly, for example `cpvalDriveErrorsAllowedBadBlocks`.
> 3. The Automation permission is Read Only or Read/Write.

### Q: The output says the time of this check could not be saved. What should I check?

> Make sure cPVAL Drive Errors Last Runtime is a Text field and its Automation permission is Read/Write.

### Q: A server logged a few errors but no alert was raised. Why?

> The errors did not go above the allowed count. Lower the value, or set it to `0` to alert on the first error.

### Q: I keep getting alerts for a USB drive that is no longer plugged in. How do I stop them?

> Set [cPVAL Drive Errors Exclude Disconnected Disks](/docs/6a13596a-81c3-429f-89da-cf4c13b84d93) to `Enable` for that device. Read the warning on that field first.

## Changelog

### 2026-12-31

- Removed cPVAL Drive Errors Lookback Minutes. Each check now covers the time since the last run.
- Added cPVAL Drive Errors Last Runtime.
- Removed the log files from the device.
- Simplified the document.

### 2026-12-21

- Initial version of the document