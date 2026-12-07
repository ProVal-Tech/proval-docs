---
id: '9f4e5abb-f533-456c-944f-0af960278681'
slug: /9f4e5abb-f533-456c-944f-0af960278681
title: 'Windows 11 Enablement Package Upgrade'
title_meta: 'Windows 11 Enablement Package Upgrade'
keywords: ['windows-11', '25h2', '26h2', 'enablement-package', 'feature-update', 'upgrade', 'complex-monitor', 'reboot-prompts', 'custom-fields']
description: 'Automatically upgrades eligible Windows 11 24H2 endpoints to 25H2 and 25H2 endpoints to 26H2 with Microsoft enablement packages, inside an installation window, with company, site and endpoint settings, optional reboot prompts and failure tickets.'
tags: ['update', 'upgrade', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Purpose

Keeps Windows 11 endpoints on a supported version by upgrading them automatically with Microsoft's enablement packages. Endpoints on 24H2 move to 25H2, and endpoints on 25H2 move to 26H2. Each upgrade needs one restart, and apps, files and settings stay in place.

Every hour, the [Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e) and [Windows 11 Enablement Package - 26H2 Upgrade](/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff) monitors check the compatible endpoints in the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group. When an upgrade is due, they run the [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) or [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) task. The [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor creates a ticket when an upgrade fails, and the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view shows the progress.

Older endpoints, on Windows 10 or Windows 11 before 24H2, are upgraded to 24H2 with the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task first.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **Two Upgrade Paths** – Moves 24H2 endpoints to 25H2 and 25H2 endpoints to 26H2, one version per run. With both turned on, an endpoint moves on to 26H2 at least 3 days after its 25H2 install.
- **Approved Hours Only** – Upgrades start only inside the installation window, in the local time of each endpoint. The default is 9:00 PM to 5:00 AM.
- **Settings at Every Level** – Turn the upgrades on for a company, then override them per site or endpoint. The most specific setting wins.
- **Restart Control** – Restart after a short delay, leave the endpoint running, or let the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution ask the user to restart.
- **Failure Tickets** – Choose an option ending in `with Tickets` to get a ticket with the failure reason when an upgrade fails. The ticket closes on its own once a later run succeeds.
- **Retries Without Noise** – An endpoint with a pending restart is left alone until it restarts, and a failed upgrade is tried again after 7 days.
- **Manual Runs** – Run a task with `ManualRun` to upgrade an endpoint straight away. Manual runs are recorded like the monitor's runs, so the monitors respect them.

### Important Caveats & Behavior

- **Windows 11 Compatibility Validation Is Required** – The monitors only act on endpoints where [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) is `Yes`. Schedule the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution on Windows 11 endpoints too, or they're never upgraded.
- **Settings Reach the Monitors Within 24 Hours** – CW RMM monitor scripts can't read custom fields. The tasks save the settings on each endpoint, and the monitors run a task to read them again when they're more than 24 hours old. Turning an upgrade on can take up to a day to reach an endpoint. Turning it off applies at the next task run, because the task always reads the fields before it upgrades.
- **The Installation Window Is a Task Parameter** – `InstallationWindow`, `RebootDelaySeconds` and `IgnoreSafeguardHold` are task parameters. The monitors run the tasks with their default values, so the default values apply to every endpoint. Keep them the same on both tasks.
- **Keep ManualRun Off by Default** – A default of on would make every monitor run upgrade the endpoint, whatever the settings and the installation window.
- **No Reboot Doesn't Keep the Endpoint Up** – `No Reboot` and `Reboot Prompts` only stop the task from restarting the endpoint. Windows Update, patch policies or users can still restart it, and any restart completes the upgrade.
- **Reboot Prompts Needs Its Solution** – Without the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution, `Reboot Prompts` works like `No Reboot`.
- **One Version at a Time** – A 24H2 endpoint needs the 25H2 upgrade turned on first. `26H2 Only` doesn't upgrade 24H2 endpoints.
- **Windows 11 Workstations Only** – Windows 10, Windows 11 before 24H2, LTSC editions and Windows Server aren't upgraded by this solution.
- **Avoid Overlap With Other Feature Update Solutions** – Don't run another solution that installs Windows 11 feature updates on the same endpoints.

## How It Works

1. A company, site or endpoint has an upgrade turned on in EP_Enable_Upgrades, and its Windows 11 endpoints join the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group.
2. Every hour, each upgrade monitor checks the endpoints of the group where Windows 11 Compatible is `Yes`. Its script reads the Windows version, the settings the task saved, and the result of the last run.
3. When the settings are more than 24 hours old, or the endpoint is ready for the upgrade inside its installation window, the monitor runs the upgrade task.
4. The task reads the custom fields. It upgrades the endpoint when the upgrade is turned on and the local time is inside the installation window, and otherwise only saves the settings.
5. EP_Reboot_Option decides what happens after the install: a restart after the delay, no restart, or reboot prompts through the Reboot Prompts solution.
6. The task writes the run time, the result and the source version to the `EP_Autofix_` custom fields. The monitor leaves the endpoint alone until it restarts, or for 7 days after any other result.
7. When an upgrade fails and the setting ends in `with Tickets`, the failure monitor creates a ticket. It closes once a later run succeeds.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "basis", "rankSpacing": 50, "nodeSpacing": 40}}}%%
flowchart TD

    A(["EP_Enable_Upgrades turns an upgrade on"])
    B["Windows 11 endpoint joins the group"]
    C{"Hourly monitor check<br/>Windows 11 Compatible = Yes?"}
    D{"Restart pending, or a run<br/>in the last 7 days?"}
    E{"Settings older<br/>than 24 hours?"}
    F{"Upgrade turned on and<br/>inside the window?"}
    G(["Healthy<br/>Nothing to do"])
    H["Task reads the settings<br/>and upgrades if due"]
    I["EP_Reboot_Option:<br/>Reboot, No Reboot or Reboot Prompts"]
    J["EP_Autofix_ fields updated<br/>Ticket on failure, if turned on"]

    A --> B --> C
    C -- No --> G
    C -- Yes --> D
    D -- Yes --> G
    D -- No --> E
    E -- Yes --> H
    E -- No --> F
    F -- No --> G
    F -- Yes --> H
    H --> I --> J --> C

    classDef start  fill:#16a34a,stroke:#0f7a37,color:#ffffff,stroke-width:2px;
    classDef action fill:#0d9488,stroke:#075e55,color:#ffffff,stroke-width:2px;
    classDef check  fill:#6b7280,stroke:#3f4654,color:#ffffff,stroke-width:2px;

    class A,G start;
    class B,H,I,J action;
    class C,D,E,F check;
```

## Settings

### How Settings Are Applied

EP_Enable_Upgrades and EP_Reboot_Option each have a company, a site and an endpoint field. The most specific field that holds a value wins: endpoint, then site, then company. A blank field passes the decision to the next level.

| Company | Site | Endpoint | Result for the endpoint |
|---|---|---|---|
| `25H2 and 26H2` | blank | blank | `25H2 and 26H2` |
| `25H2 and 26H2` | `Disable` | blank | `Disable` |
| `Disable` | blank | `25H2 Only` | `25H2 Only` |
| `Disable` | `26H2 Only with Tickets` | `Disable` | `Disable` |

### Upgrade Options

| EP_Enable_Upgrades | 24H2 to 25H2 | 25H2 to 26H2 | Failure ticket |
|---|---|---|---|
| `Disable` | No | No | No |
| `25H2 Only` | Yes | No | No |
| `25H2 Only with Tickets` | Yes | No | Yes |
| `26H2 Only` | No | Yes | No |
| `26H2 Only with Tickets` | No | Yes | Yes |
| `25H2 and 26H2` | Yes | Yes, 3 days after the 25H2 install at the earliest | No |
| `25H2 and 26H2 with Tickets` | Yes | Yes, 3 days after the 25H2 install at the earliest | Yes |

### Restart Options

| EP_Reboot_Option | After the install |
|---|---|
| `Reboot` | The endpoint restarts `RebootDelaySeconds` later, 120 seconds by default. This is the default. |
| `No Reboot` | The endpoint keeps running. The upgrade completes at its next restart. |
| `Reboot Prompts` | The endpoint keeps running, and [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) is set to `Enable`, so the Reboot Prompts solution asks the user to restart. |

### Task Parameters

Set these as the default values of both upgrade tasks. They apply to every endpoint the monitors upgrade.

| Parameter | Default | Purpose |
|---|---|---|
| `InstallationWindow` | `2100-0500` | Hours in which the monitors' runs can upgrade an endpoint, `HHmm-HHmm` in its local time. |
| `RebootDelaySeconds` | `120` | Seconds between the install and the restart, from 60 to 86400. Keep it at 120 or more. |
| `IgnoreSafeguardHold` | `False` | Installs even when Microsoft has placed a safeguard hold on the endpoint. Keep it off by default. |
| `ManualRun` | `False` | Upgrades straight away, without the enablement and installation window checks. Only turn it on when running a task by hand. |

## Prerequisites

- The [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution, scheduled on both Windows 10 and Windows 11 endpoints.
- The [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution, if you plan to use `Reboot Prompts`.
- Windows 11 24H2 endpoints with the August 29, 2025 update (KB5064081) or later, and Windows 11 25H2 endpoints with the September 2026 update (KB5124010) or later.
- Internet access from the endpoints to Microsoft's download servers and to the ProVal content repository.

## Associated Content

### Custom Fields: Settings

| Name | Level | Type | Purpose |
|---|---|---|---|
| [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) | Company | Dropdown | Which upgrades run, and whether a failure creates a ticket. Defaults to `Disable`. |
| [EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2) | Site | Dropdown | Overrides EP_Enable_Upgrades for a site. |
| [EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb) | Endpoint | Dropdown | Overrides the site and company settings for an endpoint. |
| [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) | Company | Dropdown | What happens after the install: `Reboot`, `No Reboot` or `Reboot Prompts`. Defaults to `Reboot`. |
| [EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8) | Site | Dropdown | Overrides EP_Reboot_Option for a site. |
| [EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09) | Endpoint | Dropdown | Overrides the site and company settings for an endpoint. |

### Custom Fields: Status

The upgrade tasks write these fields each time they run the upgrade.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b) | Endpoint | Text Box | Time of the last upgrade run. |
| [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) | Endpoint | Text Box | Result of the last upgrade run: `Success`, `Reboot Pending` or `Failed`. |
| [EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411) | Endpoint | Text Box | Windows 11 version at the last upgrade run. |

### Group

| Name | Type | Purpose |
|---|---|---|
| [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) | Dynamic | Windows 11 workstations where EP_Enable_Upgrades turns on an upgrade at any level. |

### Tasks

| Name | Purpose |
|---|---|
| [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) | Upgrades Windows 11 24H2 endpoints to 25H2. Run by the 25H2 monitor, or by hand with `ManualRun`. |
| [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) | Upgrades Windows 11 25H2 endpoints to 26H2. Run by the 26H2 monitor, or by hand with `ManualRun`. |

### Monitors

| Name | Type | Purpose |
|---|---|---|
| [Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e) | Complex | Checks compatible 24H2 endpoints every hour and runs the 25H2 task when the upgrade is due. No tickets. |
| [Windows 11 Enablement Package - 26H2 Upgrade](/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff) | Complex | Checks compatible 25H2 endpoints every hour and runs the 26H2 task when the upgrade is due. No tickets. |
| [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) | Complex | Creates a ticket when the last upgrade failed and the setting ends in `with Tickets`. Closes it when a later run succeeds. |

### View

| Name | Type | Purpose |
|---|---|---|
| [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) | Devices (Preview) View | Shows each Windows 11 endpoint with its compatibility and its last upgrade result. |

### Tasks (Older Devices and Troubleshooting)

These tasks aren't run by the monitors. Run them by hand when needed.

| Name | Purpose |
|---|---|
| [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) | Upgrades Windows 10 and older Windows 11 endpoints to Windows 11 24H2 after prompting the user. Once on 24H2, the endpoints join this solution. |
| [Install Windows 11 Feature Update [Troubleshooting, Reboot]](/docs/b397d199-6675-451a-b2fc-eba5fd57031a) | Installs the latest Windows 11 feature update with Microsoft's Update Assistant, for endpoints that keep failing the other upgrade paths. Can restart the endpoint several times. |

### Scripts

| Name | Purpose |
|---|---|
| [Update-Windows11To25H2](/docs/aa9612e1-f474-47b8-b71f-7d0e803beb36) | Installs the 25H2 enablement package. Downloaded and run by the 25H2 task. |
| [Update-Windows11To26H2](/docs/37299bd4-991c-4c27-a8bf-96a86d348896) | Installs the 26H2 enablement package. Downloaded and run by the 26H2 task. |
| [Invoke-Windows11InstallerWithPrompt](/docs/b2f20f90-99f9-4bb1-ac7a-a3939f73ccec) | Upgrades older endpoints to 24H2 with prompts. Downloaded and run by the Windows 11 Installer With Prompt task. |

## Implementation

Follow these steps in order. Steps 1 to 7 are done once per CW RMM environment.

### Step 1: Set Up Windows 11 Compatibility Validation

Implement the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution, and schedule its task on both the Windows 10 and the Windows 11 machines groups. The monitors of this solution only upgrade endpoints it marks as compatible.

### Step 2: Set Up Reboot Prompts

Implement the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution. This step is required if you plan to use `Reboot Prompts`, and optional otherwise.

### Step 3: Install the Custom Fields

Install the nine custom fields from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

- [Custom Field: EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4)
- [Custom Field: EP_Enable_Upgrades_Site](/docs/2c611046-ab7d-4f84-a4c7-bd30cb2155d2)
- [Custom Field: EP_Enable_Upgrades_Endpoint](/docs/98f1406e-f661-4a36-9a11-8f23115638eb)
- [Custom Field: EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed)
- [Custom Field: EP_Reboot_Option_Site](/docs/3865bbbc-9623-4489-999e-14415a966ec8)
- [Custom Field: EP_Reboot_Option_Endpoint](/docs/9181ae3e-32ba-4847-982c-a7b1d3a6da09)
- [Custom Field: EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b)
- [Custom Field: EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a)
- [Custom Field: EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411)

### Step 4: Create the Group

- [Group: Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3)

### Step 5: Create the Tasks

Create both tasks by following their documents. Set the same default values for `InstallationWindow`, `RebootDelaySeconds` and `IgnoreSafeguardHold` on both, and keep `ManualRun` off. The tasks aren't scheduled. The monitors run them.

- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)

### Step 6: Create the Monitors

Create the three complex monitors against the group. Select the matching task in **Add Automation** of the two upgrade monitors.

- [Monitor: Windows 11 Enablement Package - 25H2 Upgrade](/docs/1a93b139-2fd2-4a26-bebf-8ade5b9f921e)
- [Monitor: Windows 11 Enablement Package - 26H2 Upgrade](/docs/7d2e5a6c-ea40-439a-879b-6996b538dcff)
- [Monitor: Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd)

### Step 7: Create the View

This step is optional. Views are personal, so each technician who wants it creates their own.

- [View: Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f)

### Step 8: Turn On the Upgrades

Both upgrades start turned off, so no endpoint is upgraded until you turn one on.

- To upgrade a company, set [EP_Enable_Upgrades](/docs/eeb6e0f7-401b-47a7-9dc9-e4b3fb6c5ff4) on the company, for example to `25H2 and 26H2 with Tickets`.
- To keep a site or an endpoint out, set its site or endpoint field to `Disable`.
- To pilot on a few endpoints first, leave the company at `Disable` and set EP_Enable_Upgrades_Endpoint on the pilot endpoints.
- Set [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) where the default `Reboot` doesn't suit.

You'll know it worked when the view shows a run time and a result for the first endpoints after their installation window. To check one endpoint straight away, run its upgrade task by hand with every parameter at its default value. Its script log shows the settings it read and whether it upgraded the endpoint or skipped it.

### Step 9: Upgrade Older Endpoints

Run the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task on Windows 10 endpoints, and on Windows 11 endpoints older than 24H2, that are marked compatible. Once they run 24H2, the monitors of this solution take them on to 25H2 and 26H2.

### Step 10: Remove the Deprecated Content

Once this solution is running, remove the content listed in [Deprecated Content](#deprecated-content) from your environment.

## Deprecated Content

The following content from the previous solutions is replaced by this solution and should no longer be used. Remove it from your environment once this solution is fully deployed.

The [Install Windows 11 Feature Update [Troubleshooting, Reboot]](/docs/b397d199-6675-451a-b2fc-eba5fd57031a) task, formerly `Install Windows 11 Feature Update [Beta, Reboot]`, is not deprecated. It stays as the troubleshooting option of this solution.

### [Feature Update Install](/docs/0123f6a0-1512-4c19-a7c0-9cca0404bf5b)

| Type | Name | Replaced By |
| ---- | ---- | ----------- |
| Solution | [Feature Update Install](/docs/0123f6a0-1512-4c19-a7c0-9cca0404bf5b) | [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution |
| Custom Field | [Feature Update Install Failure](/docs/1c9abaeb-17f0-4a3b-86ee-953b5b713dc3) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed). The failure reason goes in the ticket from the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor. |
| Custom Field | [Feature Update Reboot Pending](/docs/45e14854-ba83-4737-8264-b5cd809fca56) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Reboot Pending) |
| Custom Field | [WinFeatUpgradeAttempts](/docs/58b312bd-f26c-4b05-ab92-c184520d05de) | None. The upgrade monitors retry a failed upgrade every 7 days. |
| Device Group | [Feature Pack Update Automation](/docs/b9c9e1fe-57af-4816-befb-f2701ba009ba) | [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group. For Windows 10: the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task. |
| Device Group | [Feature Pack Update - Updated Computers](/docs/72490aca-9d0d-47b9-88a9-437279e21d7a) | None. The tasks overwrite the `EP_Autofix_` fields on every run, so nothing needs cleaning up. |
| Device Group | [Windows Feature Pack Update: Reboot Pending](/docs/72a7b834-70a2-4b4f-becb-bb77fa83a28d) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Reboot Pending), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view |
| Device Group | [Windows Feature Pack Update Failure: Volume Health Error](/docs/891dd514-bfc7-4dba-b09c-7597145bb3e2) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view, and the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |
| Device Group | [Windows Feature Pack Update Failure: Low Drive Space Error](/docs/f7cf60a6-9107-4188-9993-41ed9ed243d1) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view, and the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |
| Device Group | [Windows Feature Pack Update Failure: Health Check Error](/docs/1b9f901e-ea4e-4ed0-9b62-01d667196d48) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view, and the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |
| Device Group | [Windows Feature Pack Update Failure: Compatibility Check Error](/docs/2eff2df6-a435-433a-8664-79cdda6fdedc) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view, and the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |
| Device Group | [Windows Feature Pack Update Failure: Installation Failure/Error](/docs/998b5859-608f-4c0c-abd2-75356b272102) | [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) (Failed), shown in the [Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f) view, and the [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |
| Device Group | [Windows 10 - Build Out of Date/Build Up to Date](/docs/1b2c0555-1eea-4816-bbfc-bca1e29c9d5c) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task, for upgrading Windows 10 machines to Windows 11 |
| Task | [Feature Update Install With Tracking](/docs/5244ac77-6926-4902-a183-b4b2aac18e2b) | [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) and [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) |
| Task | [Windows Feature Update Attempt Tracking (Subscript)](/docs/fa4da03b-8c90-4acc-a080-42af8f471a1c) | None. The upgrade monitors retry a failed upgrade every 7 days. |
| Task | [Feature Update Install (Reboot Pending Machines Validation)](/docs/0c60dc74-ce8f-4332-b19c-d956287d66a7) | [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) set to Reboot Prompts, with the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution |
| Task | [Feature Update Install with Tracking (Reset Custom Fields)](/docs/40144621-2d0b-4294-b5cb-cec356cf9d74) | None. The tasks overwrite the `EP_Autofix_` fields on every run. |
| Monitor | [Feature Update Install Reboot Pending](/docs/94a786f8-dfa2-416c-aa3b-e57acbba1cb2) | [EP_Reboot_Option](/docs/bb03ef03-bcac-4220-85d6-8a8c0133f2ed) set to Reboot Prompts, with the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution |
| Monitor | [Feature Update Install Failure](/docs/67eaa7f5-bf6c-4680-982b-8b64fc27a76f) | [Windows 11 Enablement Package - Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor |

### [Windows 10 to 11 Upgrade](/docs/ff998a72-b705-497c-a96b-15116f62b2a8)

The Windows 11 Compatibility Validation task, the Windows 11 Compatible and Windows 11 Incompatibility Base custom fields, and the Windows 10, Windows 11, Windows 11 Compatible and Windows 11 Incompatible machines groups are part of the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution. Keep them.

| Type | Name | Replaced By |
| ---- | ---- | ----------- |
| Solution | [Windows 10 to 11 Upgrade](/docs/ff998a72-b705-497c-a96b-15116f62b2a8) | [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution |
| Custom Field | [Enable Windows 11 Installation](/docs/2567ed9c-49da-40f2-b566-9d6e8d2f87b8) (Company) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task, run on the endpoints to upgrade |
| Custom Field | [Exclude Windows 11 Installation](/docs/bb84e821-38c5-4b39-ad4c-894eef47bf79) (Site) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task, run on the endpoints to upgrade |
| Custom Field | [Exclude Windows 11 Installation](/docs/c3f83443-09cb-43ef-9c21-501d7f13314e) (Endpoint) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task, run on the endpoints to upgrade |
| Device Group | [Upgrade Enabled Windows 11 Compatible Machines](/docs/9c422249-e949-4bcd-83ea-2c91b8365a96) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task |
| OS Patching Desktop Policy | [Install Windows 11](/docs/4664a942-cb4f-425a-ae16-4615d2b14cae) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task |
| Policy Group | [Install Windows 11](/docs/9d9148ad-26f7-45c6-ab6a-37e85dc259e8) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task |
| Task | [Windows 11 Installer (Beta)](/docs/96cec9d2-d276-47a5-a1c5-d79d561c192a) | [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task |

## FAQ

### Q: How do I upgrade one endpoint straight away?

> Run [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) or [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) on it with `ManualRun` turned on. The enablement setting and the installation window are skipped, but EP_Reboot_Option still decides the restart. The run is recorded, so the monitors leave the endpoint alone until it restarts, or for 7 days after a failure.

### Q: I turned the upgrades on, but nothing happened. Why?

> The monitors use the settings the task saved on the endpoint, which they refresh every 24 hours. A change can take up to a day, plus the wait for the installation window. To apply it straight away, run the upgrade task on the endpoint with every parameter at its default value. It reads the settings, saves them, and upgrades the endpoint if it's inside the installation window.

### Q: Why wasn't an endpoint upgraded?

> Check these points in order:
>
> 1. The endpoint runs Windows 11 24H2 or 25H2, and not an LTSC edition. Older endpoints need the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task first.
> 2. [Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf) is `Yes`. `NA` means the compatibility task hasn't run on it yet.
> 3. The endpoint is in the [Windows 11 Enablement Package Upgrade](/docs/b5383c2a-5e35-4394-b2bf-cdc264712eb3) group, and the most specific EP_Enable_Upgrades field allows its next upgrade. A 24H2 endpoint needs a value with `25H2`.
> 4. The endpoint was online inside the installation window, in its own local time.
> 5. The last run was more than 7 days ago, and no restart is pending. Check [EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b) and [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a).
> 6. For 26H2, the 25H2 upgrade was installed more than 3 days ago.
> 7. The monitor's output on the endpoint says which of these applies.

### Q: Which time zone does the installation window use?

> The local time of each endpoint. A window of `2100-0500` means 9:00 PM to 5:00 AM wherever the endpoint is.

### Q: How do I change the installation window?

> Change the default value of `InstallationWindow` on both upgrade tasks. The monitors use the default values, so the new window applies to every endpoint after its next settings refresh, at the latest 24 hours later. The window can't differ per company, because CW RMM monitors can't pass custom field values to the task.

### Q: What happens when an upgrade fails?

> [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) shows `Failed`, and the task's script log shows the reason. When the setting ends in `with Tickets`, the [Upgrade Failure](/docs/3cbb067a-f63b-46b6-ba4a-6a4eec3b32cd) monitor creates a ticket with the reason. The monitor tries the endpoint again 7 days after the failed run, and the ticket closes once a run succeeds.

### Q: Why does EP_Autofix_Result still show Reboot Pending after the endpoint restarted?

> The field only changes when a task runs the upgrade again. Check the endpoint's operating system to confirm the new version. The view's Operating System column shows it.

### Q: Will the endpoint restart during the day?

> With `Reboot`, the restart follows the install, so it happens inside the installation window, unless the task is run by hand. With `No Reboot` or `Reboot Prompts`, the task doesn't restart the endpoint, but Windows Update, patch policies or users can, and any restart completes the upgrade.

### Q: How do reboot prompts work with this solution?

> Set EP_Reboot_Option to `Reboot Prompts`. After the install, the task sets [OP_Enable_Reboot_Prompts](/docs/6bd5c64a-50da-4679-9ab1-dd1b5382fed8) to `Enable`, and the [Reboot Prompts](/docs/134a5ffb-0162-459f-b261-a1f0824e0863) solution asks the user to restart until the endpoint restarts. The field is only set once per install, so a finished prompt cycle doesn't start again.

### Q: What is a safeguard hold, and should I ignore it?

> A safeguard hold is Microsoft blocking an update on devices with a known problem, such as an incompatible driver. The failure message includes the safeguard ID. Test an affected endpoint, then run the task on it by hand with `ManualRun` and `IgnoreSafeguardHold`. Don't turn on `IgnoreSafeguardHold` by default, because the monitors would then ignore holds on every endpoint.

### Q: Can a 24H2 endpoint go straight to 26H2?

> No. It moves to 25H2 first, then to 26H2 at least 3 days after the 25H2 install. Use `25H2 and 26H2` to let it do both.

### Q: Does this solution upgrade Windows 10?

> No. Run the [Windows 11 Installer With Prompt](/docs/81d84d04-7fe5-40b1-92d6-2ae994a15af4) task on compatible Windows 10 endpoints. It upgrades them to Windows 11 24H2, and this solution takes them on from there.

### Q: When should I use the troubleshooting task?

> Use [Install Windows 11 Feature Update [Troubleshooting, Reboot]](/docs/b397d199-6675-451a-b2fc-eba5fd57031a) when an endpoint keeps failing the enablement package and installer paths. It installs the latest feature update with Microsoft's Update Assistant and can restart the endpoint several times, so run it after business hours.

## Changelog

### 2026-12-07

- Initial version of the document
