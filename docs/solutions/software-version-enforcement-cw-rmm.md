---
id: '0f63cc23-eb68-4f78-8152-edd7ef2c2ec7'
slug: /0f63cc23-eb68-4f78-8152-edd7ef2c2ec7
title: 'Software Version Enforcement'
title_meta: 'Software Version Enforcement'
keywords: ['software', 'winget', 'update', 'install', 'latest-version', 'minimum-version', 'script-monitor', 'autofix', 'custom-fields']
description: 'Keeps any list of Windows applications at their latest version, or at a minimum version, with winget. One monitor and one task serve every application listed in company, site and endpoint custom fields, and endpoints that are already up to date are left alone.'
tags: ['software', 'update', 'installation', 'windows', 'automation']
draft: false
unlisted: false
last_update:
  date: 2026-12-15
---

## Purpose

Keeps the Windows applications a partner chooses at their latest version, and installs them where they are missing. The applications are listed by their winget package ID in custom fields at the company, site and endpoint level, so one monitor and one task serve any number of applications. There is no monitor, task or custom field per application.

Every hour, the [Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92) monitor checks the endpoints in the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group. When an application needs an update or an install, it runs the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task. Endpoints where every listed application is current are left alone. The optional [Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e) monitor creates a ticket when a run fails.

**Platform:** `ConnectWise RMM`

### Key Capabilities

- **Any Application in winget** – List applications by their winget package ID. Adding an application is one entry in a custom field, not a new monitor or task.
- **Latest or Minimum Version** – Keep an application at the latest version, or only act when it is below a minimum version.
- **Install Where Missing** – Prefix an entry with `+` to install the application on endpoints that don't have it.
- **Settings at Every Level** – Set the list for a company, then add to it, change it or remove entries per site and per endpoint.
- **No Action on Current Endpoints** – The monitor only runs the task when an application is behind, missing, or was rolled back to an older version. It never reinstalls a current application.
- **Approved Hours Only** – Updates and installs start only inside the installation window, in the local time of each endpoint. The default is any time.
- **Retries Without Noise** – A failed application, or one that needs a restart to finish, is tried again after `RetryHours`, 24 hours by default.
- **Failure Tickets** – The optional failure monitor creates a ticket with the reason when a run fails, and closes it once a later run doesn't fail.

### Important Caveats & Behavior

- **Settings Reach the Monitor Within 24 Hours** – CW RMM monitor scripts can't read custom fields or task parameters. The task saves the list and its results on each endpoint, and the monitor runs the task to read them again when they are more than 24 hours old. A change to a list, or a new release of an application, can take up to a day to reach an endpoint.
- **One Daily Run on Every Endpoint** – Because of the daily settings read, the task runs on every endpoint of the group once a day, even when everything is current. That run checks each application with winget, finds nothing to do, and changes nothing.
- **winget Source Only** – Applications must be in the winget community repository (`winget` source). Microsoft Store (`msstore`) packages and applications that aren't in winget can't be managed by this solution.
- **Machine-Wide Installs Only** – The task runs as SYSTEM. Applications installed per user, for example in a user's AppData folder, are neither seen nor updated.
- **winget Must Run for SYSTEM** – The endpoints need winget 1.6 or later from App Installer. Endpoints without it report `Failed`. winget is often missing on Windows Server, so the group leaves servers out.
- **A Minimum Version Stops Updates Above It** – `Publisher.App=1.2.3` only acts when the installed version is below 1.2.3. At or above it, the application is left alone. Leave the version off to keep an application at the latest version.
- **Running Applications** – An update can close an application, or fail with `The application is running`. Use `InstallationWindow` to keep updates out of working hours, and let `RetryHours` handle the rest.
- **The Installation Window Is a Task Parameter** – `InstallationWindow` and `RetryHours` are task parameters. The monitor runs the task with their default values, so the default values apply to every endpoint.
- **Keep ManualRun Off by Default** – A default of on would make every monitor run ignore the installation window and the retry wait.
- **300 Characters per Field** – A Text Box custom field holds 300 characters. Put extra applications in the site field when a company list is full.
- **Avoid Overlap With Other winget Solutions** – Don't run [Winget Upgrade All](/docs/f4ce0265-0066-42ca-a1d5-c8897cb393f4) or [Scheduled Task Winget Update All (Create)](/docs/a898b5ac-23d0-4e0d-89e5-79bca2277a6e) on the same endpoints. They update every application, including ones that a minimum version holds back.

## How It Works

1. A company, site or endpoint has applications in SVE_Software_List, and its Windows workstations join the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group.
2. Every hour, the monitor reads the list and results that the task saved on the endpoint, and the versions in the Uninstall registry keys. It doesn't run winget.
3. The monitor runs the task when the saved settings are more than 24 hours old, or when an application is behind or missing, its retry time has passed, and the local time is inside the installation window.
4. The task merges the company, site and endpoint lists and saves them on the endpoint. It checks each application with `winget list`.
5. Inside the installation window, the task runs `winget upgrade` for applications that are behind, and `winget install --scope machine` for missing `+` applications. Outside the window, it only records what is due, and the monitor runs it again when the window opens.
6. The task saves the result of every application on the endpoint for the monitor, and writes SVE_Last_Run, SVE_Last_Result and SVE_Last_Details.
7. When a run fails, the failure monitor creates a ticket. It closes once a later run doesn't fail.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "curve": "basis", "rankSpacing": 50, "nodeSpacing": 40}}}%%
flowchart TD

    A(["SVE_Software_List names the applications"])
    B["Windows workstation joins the group"]
    C{"Hourly monitor check<br/>Task run in progress?"}
    D{"Settings older<br/>than 24 hours?"}
    E{"An application is behind or missing,<br/>and its retry time has passed?"}
    F{"Inside the<br/>installation window?"}
    G(["Healthy<br/>Nothing to do"])
    H["Task checks each application with winget<br/>and updates or installs what is due"]
    I["Results saved on the endpoint<br/>SVE_Last_ fields written"]
    J["Ticket on failure<br/>(optional failure monitor)"]

    A --> B --> C
    C -- Yes --> G
    C -- No --> D
    D -- Yes --> H
    D -- No --> E
    E -- No --> G
    E -- Yes --> F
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

### List Syntax

Separate the entries with semicolons, commas or spaces. Use winget package IDs. To find one, run `winget search <name>` on any PC, or `winget list` on an endpoint that already has the application.

| Entry | What happens |
|---|---|
| `Publisher.App` | Keeps the application at the latest version where it is installed. Endpoints without it are left alone. |
| `+Publisher.App` | Same, and also installs the application machine-wide where it is missing. |
| `Publisher.App=1.2.3` | Minimum version. Updates the application to the latest version only where it is below 1.2.3. Works with `+` too. Never downgrades. |
| `-Publisher.App` | In the site or endpoint field: removes an entry inherited from a higher level. |
| `-*` | In the site or endpoint field: removes every inherited entry. Entries after it in the same field still apply. |

Entries that don't follow the syntax, such as a name that isn't a winget ID, are skipped. They appear in the task's script log and under `Ignored entries` in SVE_Last_Details. The lists must not contain an apostrophe.

### How Settings Are Applied

The task reads the company list first, then the site list, then the endpoint list. A later entry for the same ID replaces the earlier one.

| Company | Site | Endpoint | Applications on the endpoint |
|---|---|---|---|
| `+Google.Chrome; 7zip.7zip` | blank | blank | Chrome installed and kept current. 7-Zip kept current where installed. |
| `+Google.Chrome; 7zip.7zip` | `-7zip.7zip; +Mozilla.Firefox` | blank | Chrome and Firefox installed and kept current. 7-Zip not managed. |
| `+Google.Chrome; 7zip.7zip` | blank | `-*; +Zoom.Zoom` | Zoom only. |
| `+Google.Chrome; 7zip.7zip` | `Zoom.Zoom=6.5` | `-Google.Chrome` | 7-Zip kept current where installed. Zoom updated where it is below 6.5. Chrome not managed. |

### Task Parameters

Set these as the default values of the task. They apply to every endpoint the monitor checks.

| Parameter | Default | Purpose |
|---|---|---|
| `InstallationWindow` | `0000-0000` | Hours in which updates and installs can start, `HHmm-HHmm` in the local time of the endpoint. The same start and end time allow any time of day. |
| `RetryHours` | `24` | Hours before a failed application, or one waiting for a restart, is tried again, from 1 to 720. |
| `ManualRun` | `False` | Skips the installation window and the retry wait. Only turn it on when running the task by hand. |

## Prerequisites

- Windows 10 or 11 workstations with App Installer (winget) 1.6 or later.
- Windows PowerShell 5.1.
- Internet access from the endpoints to the winget source and to the download sites of the listed applications.

## Associated Content

### Custom Fields: Settings

| Name | Level | Type | Purpose |
|---|---|---|---|
| [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d) | Company | Text Box | The applications to manage on the endpoints of the company. |
| [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) | Site | Text Box | Adds to, changes or removes entries of the company list for a site. |
| [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a) | Endpoint | Text Box | Adds to, changes or removes entries of the company and site lists for an endpoint. |

### Custom Fields: Status

The task writes these fields after every completed run.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097) | Endpoint | Text Box | Local time of the last run. |
| [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) | Endpoint | Text Box | Result of the last run: `Success`, `Waiting`, `Restart Pending` or `Failed`. |
| [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9) | Endpoint | Text Box | What the last run did, per application. |

### Group

| Name | Type | Purpose |
|---|---|---|
| [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) | Dynamic | Windows workstations with an application list at any level. |

### Task

| Name | Purpose |
|---|---|
| [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) | Checks every listed application with winget, and updates or installs the ones that are due. Run by the monitor, or by hand. |

### Monitors

| Name | Type | Purpose |
|---|---|---|
| [Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92) | Script | Checks the group every hour and runs the task when an application is due or the settings need reading again. No tickets. |
| [Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e) | Script | Optional. Creates a ticket when the last run failed, and closes it once a later run doesn't fail. |

## Implementation

Follow these steps in order. Steps 1 to 4 are done once per CW RMM environment.

### Step 1: Install the Custom Fields

Install the six custom fields from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

- [Custom Field: SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d)
- [Custom Field: SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69)
- [Custom Field: SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a)
- [Custom Field: SVE_Last_Run](/docs/ad1fa082-a18e-4451-8948-5ae3cddc1097)
- [Custom Field: SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411)
- [Custom Field: SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9)

### Step 2: Create the Group

- [Group: Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea)

### Step 3: Create the Task

Create the task by following its document. Set the default values of `InstallationWindow` and `RetryHours` for the partner, and keep `ManualRun` off. The task isn't scheduled. The monitor runs it.

- [Task: Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619)

### Step 4: Create the Monitors

Create the monitor against the group, and select the task in its **Add Automation** setting. Create the failure monitor if the partner wants tickets.

- [Monitor: Software Version Enforcement](/docs/7211d247-e982-4589-b5ee-2dd25a92dc92)
- [Monitor: Software Version Enforcement - Failure](/docs/7c47cc74-fd29-4b9e-9905-bdd4e225099e)

### Step 5: List the Applications

No application is managed until a list is filled in.

- To manage applications for a company, set [SVE_Software_List](/docs/53ced266-5f55-441f-91d7-7110e46b919d) on the company, for example to `+Google.Chrome; 7zip.7zip; Notepad++.Notepad++`.
- To change the list for a site or an endpoint, use [SVE_Software_List_Site](/docs/ac62adbf-07aa-4bfe-8e37-647d489abe69) or [SVE_Software_List_Endpoint](/docs/c466e476-292e-4b5a-8483-717e34614e5a). Use `-*` to keep a site or an endpoint out.
- To pilot on a few endpoints first, leave the company field blank and fill in SVE_Software_List_Endpoint on the pilot endpoints.

You'll know it worked when SVE_Last_Run and SVE_Last_Result are filled in on the first endpoints. To check one endpoint straight away, run the task on it with every parameter at its default value. Its script log shows the lists it read, and the result for each application.

## FAQ

### Q: Why is there one monitor for every application, and not one per application?

> CW RMM monitor scripts can't read custom fields or task parameters, and a monitor runs its task with the default parameter values, so a monitor can't be told which application to check. The task reads the lists instead and saves them on the endpoint, and the monitor reads what the task saved. One list, one task and one monitor cover every application.

### Q: How do I find the winget ID of an application?

> Run `winget search <name>` on any PC. The ID is the second column, for example `Google.Chrome`. On an endpoint that already has the application, `winget list` shows the ID it matched.

### Q: How do I update one endpoint straight away?

> Run the [Software Version Enforcement [Winget]](/docs/51ce4c52-633c-41c4-b69c-7f100d47e619) task on it with `ManualRun` turned on. It ignores the installation window and the retry wait. Without `ManualRun`, it reads the lists and only updates inside the installation window.

### Q: I changed a list, but nothing happened. Why?

> The monitor uses the list the task saved on the endpoint, which it refreshes every 24 hours. To apply a change straight away, run the task on the endpoint with every parameter at its default value.

### Q: Why wasn't an application installed or updated?

> Check these points in order:
>
> 1. The entry is a winget ID and appears in the script log. Entries under `Ignored entries` in [SVE_Last_Details](/docs/1bc83f57-245c-4dbc-bf3e-f9b895f2d7b9) are not winget IDs.
> 2. The entry starts with `+` if the application is missing from the endpoint.
> 3. The entry has no minimum version, or the installed version is below it.
> 4. The endpoint is in the [Software Version Enforcement](/docs/667cf179-676e-4008-835c-0aaa8db865ea) group, and a site or endpoint field doesn't remove the entry.
> 5. The endpoint was online inside the installation window, in its own local time.
> 6. The application didn't fail in the last `RetryHours`. Check [SVE_Last_Result](/docs/30e21411-6c67-4cb9-be52-59d946fc3411) and SVE_Last_Details.
> 7. The monitor's output on the endpoint says which of these applies.

### Q: What does `Restart Pending` mean?

> winget finished, but the endpoint still reports the old version. The update usually completes when the application or the endpoint restarts. The monitor tries again after `RetryHours` if the version hasn't changed by then.

### Q: Can I keep an application at an exact version?

> No. A version in the list is a minimum: the task only acts when the installed version is below it, and then installs the latest version. It never downgrades. To stop updates, remove the entry for the site or the endpoint.

### Q: Does the task update applications that aren't listed?

> No. It only checks and changes the applications in the merged list.

## Changelog

### 2026-12-15

- Initial version of the document
