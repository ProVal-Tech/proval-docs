---
id: '9241f0b5-66dd-450f-8fb3-8dd413442743'
slug: /9241f0b5-66dd-450f-8fb3-8dd413442743
title: 'Remove HP Wolf Security - NinjaOne'
title_meta: 'Remove HP Wolf Security - NinjaOne'
keywords: ['hp', 'wolf', 'security', 'uninstall', 'remove', 'bloatware', 'ninjaone']
description: 'NinjaOne solution that finds and removes HP Wolf Security from Windows workstations and servers, controlled by a custom field on the organization, location, or device.'
tags: ['hp', 'security', 'software', 'solution', 'uninstallation', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-29
---

## Purpose

HP Wolf Security often comes preinstalled on HP business computers. It can be unwanted when you already use another security product. This solution finds it on Windows workstations and servers and removes it without user involvement.

You choose where removal happens with the [cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50) custom field. Two compound conditions, one for workstations and one for servers, check that field and look for the software. When both match, they run the [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e) automation.

**Platform:** `NinjaOne`

### Key Capabilities

- **Removes all three components** – Uninstalls HP Wolf Security, HP Wolf Security - Console, and HP Security Update Service.
- **Organization, location, and device control** – Turn removal on for a whole organization, then exclude individual locations or devices.
- **Runs only where needed** – Devices without the software are skipped.
- **Confirms the result** – Checks the device again after removal and shows as failed if anything is left.

### Important Caveats & Behavior

- **Removal starts automatically** – Once the field is set to `Uninstall`, removal starts at the next check, which can take up to 12 hours. Set it on a test device before a whole organization.
- **Disable does not turn off HP Wolf Security** – `Disable` only stops this solution from acting. The software stays installed and keeps running.
- **Check your antivirus** – HP Wolf Security may be providing protection. Make sure Microsoft Defender or another antivirus is active after removal.
- **Restarts are not automatic** – Some devices need a restart to finish. The automation output shows `REBOOT REQUIRED`, and you schedule the restart.
- **Other HP Wolf products are included** – Once the automation runs, it also removes other products whose names start with "HP Wolf", such as HP Wolf Pro Security. Check for paid licenses first.
- **It can come back** – If HP Wolf Security is deployed by a policy or an HP management console, remove that assignment first.
- **Failed removals may not retry** – The condition can stay triggered after a failure. Review failed automations and run them again manually.

## How It Works

1. A technician sets the custom field to `Uninstall` on an organization, location, or device.
2. Every 12 hours, the compound condition in the device's policy checks the field and looks for the HP Wolf components.
3. If the field is `Uninstall` and any component is found, the condition runs the removal automation.
4. The automation removes each component, then checks that they are gone.
5. The result appears in the device's activities. The condition resets once the software is no longer found.

## Prerequisites

- Windows workstations or servers with the NinjaOne agent
- Permission in NinjaOne to create custom fields, automations, and policy conditions
- An active antivirus to protect devices after removal

## Associated Content

### Custom Field

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50) | `Organization, Location, Device` | `Dropdown` | Controls removal. `Uninstall` removes the software. `Disable` or blank does nothing. |

### Automation

| Name | Purpose |
|---|---|
| [Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e) | Uninstalls the HP Wolf components and confirms they are gone. Runs when a compound condition triggers. |

### Compound Conditions

| Name | Type | Purpose |
|---|---|---|
| [Uninstall - HP Wolf Security - Workstations](/docs/8268f5fc-98c7-4837-bf80-04ee08d706e2) | Compound Condition | Checks Windows workstations every 12 hours and runs the automation when removal is needed. |
| [Uninstall - HP Wolf Security - Servers](/docs/eca2f8d1-d50f-4595-a3e3-6552f6c3665e) | Compound Condition | Checks Windows servers every 12 hours and runs the automation when removal is needed. |

## Implementation

### Step 1: Create the custom field

Create the dropdown field for organizations, locations, and devices. Add it to a custom tab named `HP Wolf Security`. For devices, create the tab on the **Windows devices** role, not **Managed devices**, so it does not appear on Mac devices.

- [Custom Field: cPVAL HP Wolf Security Removal](/docs/20d70632-57fe-490b-b88d-e933c9b3bb50)

### Step 2: Import the automation

Add the automation to the Automation Library and set it to run as `System`.

- [Automation: Remove HP Wolf Security](/docs/66395a2a-353a-49ec-ab57-72064da4936e)

### Step 3: Create the compound conditions

Add the workstation condition to your Windows Workstation policy and the server condition to your Windows Server policy.

- [Compound Condition: Uninstall - HP Wolf Security - Workstations](/docs/8268f5fc-98c7-4837-bf80-04ee08d706e2)
- [Compound Condition: Uninstall - HP Wolf Security - Servers](/docs/eca2f8d1-d50f-4595-a3e3-6552f6c3665e)

### Step 4: Test on one device

Choose a device that has HP Wolf Security and set its custom field to `Uninstall`. Wait for the condition to run, which can take up to 12 hours, then review the automation output.

### Step 5: Turn it on for organizations

Set the field to `Uninstall` on each organization that wants the software removed. Set a location or an individual device to `Disable` if it should keep the software.

You'll know it worked when the automation finishes successfully and the HP Wolf components no longer appear in the device's software list.

## FAQ

### Q: What is the difference between Disable and leaving the field blank?

> Neither one removes anything. Use `Disable` on a location or device to make it an exception when its organization is set to `Uninstall`.

### Q: How do I exclude one location?

> Set the field to `Disable` on that location. Its devices are then skipped, even when the organization is set to `Uninstall`. A device with its own setting follows that setting instead.

### Q: Is HP Wolf Security only found on HP computers?

> Usually, but not always. HP also offers a version for other brands. The solution looks for the software, not the manufacturer, so it covers both. On a non-HP device, check whether someone installed it on purpose before removing it.

### Q: Will this restart my devices?

> No. If a restart is needed, the output shows `REBOOT REQUIRED` and you choose when to restart.

### Q: Why didn't the automation run on a device?

> Check the following:
>
> - The custom field is set to `Uninstall` for the device, its location, or its organization, and no `Disable` setting on the device or location overrides it.
> - The device uses a policy that contains the compound condition.
> - At least one HP Wolf component appears in the device's software list.
> - The device is online and at least 12 hours have passed.

### Q: What should I do if the automation fails?

> Restart the device and run the automation again manually. If it still fails, the output lists the error code and the location of the uninstall log on the device.

## Changelog

### 2026-12-25

- Initial version of the document