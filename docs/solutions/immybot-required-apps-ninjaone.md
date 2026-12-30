---
id: '415d205d-a94d-466d-b6f5-9465329aa9a4'
slug: /415d205d-a94d-466d-b6f5-9465329aa9a4
title: 'ImmyBot Required Apps - NinjaOne'
title_meta: 'ImmyBot Required Apps - NinjaOne'
keywords: ['immybot', 'required-apps', 'software-deployment', 'autofix', 'remediation', 'security-tools', 'ninjaone', 'ticket', 'windows-service']
description: 'Checks Windows devices for the apps they must have, has ImmyBot install any that are missing with the deployment that applies to the device, and opens a ConnectWise Manage ticket when an install fails.'
tags: ['solution', 'windows', 'ticketing', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Purpose

ImmyBot Required Apps keeps the apps your Windows devices must have, such as security agents, installed. NinjaOne keeps watch, and ImmyBot installs anything that's missing. You list the required apps in custom fields at the system, organization, location or device level. Every hour, a compound condition checks each Windows device against that list. When an app is missing, it runs [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) on the device, which asks ImmyBot to install the app with the ImmyBot deployment that applies to the device, waits for the result and checks that the app is installed. When an install fails, an optional compound condition opens a ConnectWise Manage ticket.

ImmyBot doesn't need scheduled maintenance for this. It runs only the missing item, when NinjaOne asks for it, and still uses the license keys, site tokens and other settings of the deployment.

**Platform:** `NinjaOne`

### Key Capabilities

- **Rules at every level** – Set the required apps once at the system level, then add, remove or replace them for a client, a location or a single device.
- **Flexible app matching** – Each app is a regular expression matched against the names of the installed programs, so one rule covers every version and edition.
- **Service checks** – An app that Programs and Features doesn't list, such as ThreatLocker, can be checked by its Windows service instead.
- **ImmyBot deployments** – A missing app is installed with the ImmyBot deployment that applies to the device, whether it deploys a software or a task, with all its settings.
- **Workstations, servers or both** – Each rule applies to workstations, servers or all Windows devices.
- **Verified installs** – After ImmyBot finishes, the device checks that the app is installed before it records a success.
- **Tickets with detail** – An optional ConnectWise Manage ticket lists each app that failed, when it failed and when it's retried. The ticket closes on its own once the app is installed.
- **Retry wait** – A failed app waits 24 hours before it's tried again, so a broken install doesn't start a new ImmyBot session every hour.

### Important Caveats & Behavior

- **ImmyBot credentials reach every device** – The autofix reads the ImmyBot API credentials from secure custom fields while it runs on a device. They're never written to disk or to the output, but a compromised device could capture them during a run. Use an app registration dedicated to this solution, so you can rotate or revoke its secret on its own, and rotate the secret regularly.
- **ImmyBot API rate limit** – The ImmyBot API allows 120 requests per minute for the whole instance, shared with every other integration that uses it. Each autofix makes a few requests when it starts and about one a minute while ImmyBot works, so roughly 100 devices installing at once reach the limit. Throttled requests are retried, and a device that still fails waits 24 hours. Add a new app for one organization first rather than at the system level.
- **An install deployment is required** – Having the software or task in the ImmyBot Library isn't enough. An app is only installed through a deployment under **Deployments** in ImmyBot that installs it and applies to the device, by tenant, tag, filter or the computer itself. Without a deployment for the device, the app is recorded as failed with the reason `No applicable deployment`. When the deployment that wins for the device uninstalls or ignores the app, the reason is `No install deployment`.
- **One app at a time** – The apps missing on a device install one after another, and the autofix waits up to 30 minutes for each.
- **No restarts** – Reboots are suppressed. An app that needs a restart finishes setting up at the device's next restart.
- **Machine-wide installs only** – An app installed for a single user isn't detected.
- **A stopped service counts as installed** – A service rule only checks that the Windows service exists, not that it's running.
- **The device must be in ImmyBot** – A device without the ImmyBot agent can't be found in ImmyBot, so its missing apps are recorded as failed.
- **Windows only** – ImmyBot manages Windows devices only. Macs and Linux devices aren't checked.

## How It Works

1. **Rules:** a technician lists the required apps in [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887), and changes them where needed in [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21), [cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d) and [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a).
2. **Check:** every hour, the Autofix compound conditions run [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) on devices that have at least one rule. It combines the levels, keeps the rules for the device type, compares them with the installed programs and Windows services, and writes the missing apps to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3).
3. **Install:** when an app is missing, the compound condition runs [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012). It finds the device in ImmyBot, runs the software or task of each missing app with the install deployment that applies to the device, waits for ImmyBot to finish, checks that the app is installed, and records the outcome in [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b).
4. **Ticket (optional):** every hour, the Install Failure compound conditions run the detection script on devices whose last outcome is `Failed`. They open a ConnectWise Manage ticket with the [ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e) template, listing each failed app. The ticket closes once the app is installed.

```mermaid
flowchart LR
    A[Required Apps fields<br/>System, Organization,<br/>Location, Device] --> B[Detection<br/>every hour]
    B -->|missing apps| C[cPVAL ImmyBot Missing Apps]
    C --> D[Autofix]
    D -->|run deployment| E[ImmyBot]
    E -->|result| D
    D --> F[cPVAL ImmyBot Remediation Result]
    F -->|failed install| G[Install Failure<br/>compound condition]
    G --> H[ConnectWise Manage ticket]
```

## Rules

Each of the four Required Apps custom fields holds one rule per line:

```text
App or service name (regex) => ImmyBot software or task name => Wks/Svr/Win
```

| Column | What to Enter |
| ------ | ------------- |
| App or service name | A regular expression matched, without regard to case, against the names of the installed programs as Programs and Features shows them. Escape special characters, for example `Notepad\+\+`. In a [service rule](#service-rules), it's matched against the service names instead. |
| ImmyBot software or task name | The name of the software or task as ImmyBot shows it, entered as plain text without backslashes. It needs an install deployment in ImmyBot, as described in [Step 4](#step-4-check-the-immybot-deployments). When several items share the name, the first one with an install deployment is used, in this order: local software, global software, local task, global task. |
| Wks/Svr/Win | `Wks` for workstations, `Svr` for servers including domain controllers, `Win` for both. It can be left out in [device rules](#device-rules) only. |
| Svc (optional) | Add `=> Svc` to check a Windows service instead of an installed program. |

The characters `=>` separate the columns, so they can't be used inside a column. Blank lines are ignored.

### Service Rules

Some apps, such as ThreatLocker, aren't listed in Programs and Features. End their rule with `=> Svc` to check for a Windows service instead:

```text
ThreatLockerService => ThreatLocker => Win => Svc
```

- Enter the **Service name** that the service's properties show in **Services**, not its display name.
- The rule only has to match part of the service name. Use `^` and `$` to match the whole name, for example `^ThreatLockerService$`.
- Escape a `$` that's part of the name, for example `MSSQL\$PROD`.
- The app counts as installed when the service exists, whether it's running or stopped.

### Device Rules

[cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) belongs to one device, so its rules can leave out `Wks/Svr/Win`. All of these are valid there, but not at the other levels:

```text
Mozilla Firefox => Firefox
Mozilla Firefox => Firefox => Remove
ThreatLockerService => ThreatLocker => Svc
```

An operating system that's given still applies. A `Svr` rule is ignored on a workstation, and the detection output shows a warning.

### Levels

The levels are combined from the top down: System, then Organization, then Location, then Device.

- A field whose first line is `override` discards the rules of every level above it.
- Otherwise, each line adds a rule, or removes the rule with the same app or service name when it ends with `=> Remove`. `=> Add` is the default and can be left off.
- A rule with the same app or service name as a rule from a level above replaces that rule.

### Example

| Level | Rules |
| ----- | ----- |
| System | `^Atakama => Atakama => Wks`<br/>`Adobe Acrobat => Adobe Acrobat => Win`<br/>`Notepad\+\+ => Notepad++ => Wks`<br/>`ThreatLockerService => ThreatLocker => Win => Svc` |
| Organization | `Mozilla Firefox => Firefox => Svr => Add`<br/>`Notepad\+\+ => Notepad++ => Wks => Remove` |
| Location | `override`<br/>`^HeidiSQL => HeidiSQL => Wks` |
| Device, a workstation at that location | `^HeidiSQL => HeidiSQL => Remove`<br/>`ThreatLockerService => ThreatLocker => Svc` |

With these rules:

- The workstations of that organization require Atakama, Adobe Acrobat and ThreatLocker.
- The servers of that organization require Adobe Acrobat, Firefox and ThreatLocker.
- The workstations at that location require only HeidiSQL, and its servers require nothing.
- The device requires only ThreatLocker, which is checked by its Windows service.

## Prerequisites

- An ImmyBot instance, with the ImmyBot agent installed on the devices to check.
- An ImmyBot deployment that installs each required app, under **Deployments**, targeting the devices that need it by tenant, tag, filter or computer. A software or task that's only in the ImmyBot Library isn't enough.
- A Microsoft Entra ID app registration added to ImmyBot as an admin user, created in [Step 1](#step-1-create-the-immybot-api-app-registration).
- HTTPS access from the devices to `login.microsoftonline.com` and to your ImmyBot instance.
- ConnectWise Manage connected to NinjaOne, for tickets only.

## Associated Content

### Custom Fields: Rules

Each is set at its own level only, on the **ImmyBot Required Apps** tab of that level.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887) | System | Multi-line | The required apps for every Windows device. |
| [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21) | Organization | Multi-line | Changes to the system rules for one client. |
| [cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d) | Location | Multi-line | Changes to the rules above for one location. |
| [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) | Device | Multi-line | Changes to the rules above for one device. |

### Custom Fields: Status

Written by the solution on each checked device. They appear on the device's **ImmyBot Required Apps** tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) | Device | Multi-line | The missing apps the autofix installs next. |
| [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) | Device | Multi-line | The outcome of the last install of each app. Read by the Install Failure compound conditions. |

### Custom Fields: ImmyBot API Credentials

Set at the system level, on the system's **ImmyBot Required Apps** tab.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | System | Secure | Entra ID domain or tenant ID of the app registration. |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | System | Secure | Application (client) ID of the app registration. |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | System | Secure | Client secret value of the app registration. |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | System | Secure | ImmyBot instance subdomain, the part before `.immy.bot`. |

### Custom Field Tabs

The ten custom fields appear on these tabs, in this order.

#### System Tab

![System Tab](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image1.webp)

#### Organization Tab

![Organization Tab](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image2.webp)

#### Location Tab

![Location Tab](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image3.webp)

#### Device Tab

![Device Tab](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image4.webp)

### Automations

| Name | Purpose |
|---|---|
| [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) | Detection script of the compound conditions. Lists the missing apps for the autofix, or reports the failed installs for a ticket. |
| [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) | Installs the missing apps through ImmyBot and records the outcome. Run by the Autofix compound conditions. |

### Monitors

| Name | Type | Purpose |
|---|---|---|
| [ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4) | Compound Condition | Runs the autofix on servers with a missing app. Checks every hour. |
| [ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93) | Compound Condition | Runs the autofix on workstations with a missing app. Checks every hour. |
| [ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951) | Compound Condition | Opens a ticket for servers where an install failed. Checks every hour. Optional. |
| [ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765) | Compound Condition | Opens a ticket for workstations where an install failed. Checks every hour. Optional. |

### Ticket Template

| Name | Purpose |
|---|---|
| [ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e) | Sets how the ConnectWise Manage ticket for a failed install is created and closed. Optional. |

## Implementation

### Step 1: Create the ImmyBot API app registration

[ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) signs in to the ImmyBot API with a Microsoft Entra ID app registration that ImmyBot knows as an admin user. Create one for this solution in the Entra ID tenant that holds your ImmyBot instance. You need an account that can create app registrations in that tenant and an ImmyBot admin account.

#### Register the application

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/), open **App registrations** and click **New registration**.
2. Name it, for example `ImmyBot Required Apps`, keep every other setting at its default, and click **Register**.
3. On the overview page, copy the **Application (client) ID** and the **Directory (tenant) ID**.

![App registration overview](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image5.webp)

#### Create a client secret

1. In the app registration, open **Certificates & secrets** and click **New client secret**.
2. Enter a description, choose when it expires, and click **Add**.
3. Copy the secret's **Value**, not its **Secret ID**. Entra ID shows the value only once.

![Client secret](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image6.webp)

:::note
The secret stops working when it expires. Before then, create a new secret and update [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07). Set a reminder for the expiry date.
:::

#### Copy the enterprise application object ID

1. On the overview page of the app registration, click the **Managed application in local directory** link. You can also find the application under **Enterprise applications**.
2. Copy the **Object ID** of the enterprise application.

![Enterprise application](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image7.webp)

:::note
ImmyBot needs the Object ID of the enterprise application. The Object ID shown on the app registration page and the Application (client) ID don't work.
:::

#### Add the application to ImmyBot as an admin user

1. In ImmyBot, go to **Show More** > **People** and click **New**.
2. Paste the enterprise application's Object ID into the **AD External ID** field, which newer versions of ImmyBot label **Azure Object ID**. Fill in the rest of the form, for example with the name `ImmyBot Required Apps`, and save the person.
3. Create a user from this person and grant it admin privileges.

![ImmyBot person](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image8.webp)

![ImmyBot admin user](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image9.webp)

### Step 2: Create the custom fields

This solution uses **10 custom fields**. You can create them in either of two ways.

#### Option A: Import Them From the ProVal NinjaRMM Field Sync Portal

The [NinjaRMM Field Sync](https://ninjafields.provaltech.com/) portal creates every field in the target instance for you, with the correct type, level, permissions, API access and custom tab already set. It's faster than creating 10 fields by hand and avoids the most common setup mistakes.

1. Sign in to the [NinjaRMM Field Sync](https://ninjafields.provaltech.com/) portal.
2. Set the **Source Instance** to `ProVal Dev`.
3. Open **Filters** and set the **Custom Tab** filter to `ImmyBot Required Apps`.
4. Confirm the field count reads **10 fields**. If it doesn't, check the tab filter.
5. Set the **Target Instance** to the partner instance you're implementing in.
6. Select all 10 fields and click **Deploy Selected**.

![NinjaRMM Field Sync](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image10.webp)

:::note
**Check the result before moving on.** Confirm that all 10 fields are present and that each tab matches its reference screenshot:

- [System Tab](#system-tab)
- [Organization Tab](#organization-tab)
- [Location Tab](#location-tab)
- [Device Tab](#device-tab)

Each field exists at one level only. A field created at the wrong level, or with inheritance to other levels, can't be read the way the solution expects.
:::

#### Option B: Create the Fields Manually

If you'd rather create the fields by hand, or the portal is unavailable, create each one as described in its document, at its level only and with the **Automation**, **API** and **Technician** permissions shown in its configuration. Add the fields to the **ImmyBot Required Apps** tab of the system, organizations, locations and the Windows Device role, as listed in each document.

- [Custom Field: cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887)
- [Custom Field: cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21)
- [Custom Field: cPVAL ImmyBot Required Apps Location](/docs/1cce13d9-6bdb-4877-b88d-91d8f8179f4d)
- [Custom Field: cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a)
- [Custom Field: cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3)
- [Custom Field: cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
- [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
- [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
- [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
- [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)

### Step 3: Fill the ImmyBot credential fields

Set the four credential fields at the system level with the values from Step 1.

| Custom Field | Value |
| ------------ | ----- |
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | Your Entra ID domain, for example `contoso.com`, or the **Directory (tenant) ID** |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | The **Application (client) ID** |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | The client secret **Value** |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | The part of your ImmyBot address before `.immy.bot`, for example `contoso` for `https://contoso.immy.bot` |

### Step 4: Check the ImmyBot deployments

For each app you'll require, open **Deployments** in ImmyBot and make sure a deployment that installs its software or task targets the devices that need it, by tenant, tag, filter or computer. A software or task that's only in the ImmyBot **Library** isn't installed, and the app is recorded as failed with the reason `No applicable deployment`.

Also check for deployments that uninstall or ignore the app. A computer or person deployment wins over a single-tenant deployment, which wins over a cross-tenant deployment. When the winning deployment doesn't install the app, the app is recorded as failed with the reason `No install deployment`. To install it on that device anyway, add an install deployment for the computer.

Every install uses the settings of that deployment, such as license keys and site tokens. Note the exact name ImmyBot shows for each software or task, because the rules use it.

### Step 5: Create the automations

Add both automations to the NinjaOne automation library with **Run as** set to `System`. Keep them under their exact names, because the compound conditions run them by name.

- [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
- [Automation: ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012)

:::note
If you set up this solution before 2026-12-30, update both automations before you add a service rule or a device rule without an operating system. The earlier versions don't accept them.
:::

### Step 6: Create the ticket template (optional)

If you want a ticket when an install fails, create the ticket template. Set the board, ticket type and other ticket settings to match your ConnectWise Manage setup.

- [Ticket Template: ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e)

### Step 7: Create the compound conditions

Add the Autofix compound conditions to the agent policies your Windows servers and workstations use, such as **Windows Server Policy** and **Windows Workstation Policy**. Add the Install Failure compound conditions to the same policies if you created the ticket template. In each compound condition, the **Check** script variable of [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) is `Autofix` for the Autofix conditions and `Ticket` for the Install Failure conditions.

- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
- [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Servers]](/docs/92075cc4-d2c4-4d04-bef0-3c5fc959e951) (optional)
- [Compound Condition: ImmyBot Required Apps - Install Failure [Windows Workstations]](/docs/5d907931-3dad-4918-8af5-48437539e765) (optional)

:::note
The autofix waits for ImmyBot, up to 30 minutes for each missing app, so a run on a device with several missing apps can take well over an hour.
:::

### Step 8: Add the required apps

Add the rules to [cPVAL ImmyBot Required Apps System](/docs/783d695e-453a-4b67-a163-e4698c72f887) to cover every client, or to [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21) for the clients that need them, then add any location or device changes. For example, to require Atakama on every workstation of one client:

| Custom Field | Value |
| ------------ | ----- |
| [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21) | `^Atakama => Atakama => Wks` |

To try it first, add the rule to [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) on a single test device that doesn't have the app.

You'll know it worked when, within about an hour, [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) lists the app, the device's activities show [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) running, and [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) then shows `Outcome => Success` with a `Success` line for the app.

## FAQ

### Q: What does this solution do?

> It checks every hour that each Windows device has the apps listed in the Required Apps custom fields. When one is missing, it asks ImmyBot to install it with the ImmyBot deployment that applies to the device, checks that the app is installed and records the outcome. An optional ConnectWise Manage ticket follows when an install fails.

### Q: Which devices does it support?

> Windows workstations and Windows servers with the NinjaOne agent and the ImmyBot agent. Macs and Linux devices are never checked, because ImmyBot manages Windows only.

### Q: Does ImmyBot need scheduled maintenance?

> No. NinjaOne starts an ImmyBot session for the missing app only, when the app is missing. Other deployments and full maintenance never run.

### Q: How do I write the app name?

> Use the name of the program as Programs and Features shows it. The app name is a regular expression that only has to match part of the name, without regard to case, so `Adobe Acrobat` also matches `Adobe Acrobat (64-bit)`. Start it with `^` to match the beginning of the name, and escape special characters with a backslash, for example `Notepad\+\+` for Notepad++.

### Q: How do I require an app that Programs and Features doesn't list?

> Check its Windows service instead. Open the service in **Services**, copy its **Service name**, not its display name, and end the rule with `=> Svc`, for example `ThreatLockerService => ThreatLocker => Win => Svc`. The app counts as installed when the service exists, whether it's running or stopped.

### Q: Can I leave out Wks, Svr or Win?

> Only in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a), because its rules belong to one device. For example, `Mozilla Firefox => Firefox => Remove` is valid there. At the other levels, every rule needs one of them.

### Q: What should the ImmyBot name be?

> The name of the software or task exactly as ImmyBot shows it, as plain text without backslashes, for example `Adobe Acrobat/Reader`. Only the app or service name is a regular expression. When several items share the name, the first one with an install deployment is used, in this order: local software, global software, local task, global task.

### Q: Is the software or task in the ImmyBot Library enough?

> No. It also needs a deployment under **Deployments** in ImmyBot that installs it and applies to the device, by tenant, tag, filter or the computer itself. The install uses that deployment's settings, so an app is never installed without the license keys or parameters it needs.

### Q: How do I remove a system rule for one client?

> Add the rule to [cPVAL ImmyBot Required Apps Organization](/docs/30fa7fa7-ace5-46be-9fb1-a18c8615cf21) with `=> Remove` at the end, for example `^Atakama => Atakama => Wks => Remove`. Only the app or service name has to match the system rule.

### Q: How do I replace all the rules for one client, location or device?

> Make `override` the first line of the field at that level, followed by the rules it needs. The rules of the levels above are then ignored there.

### Q: How do I exclude a single device?

> Put `override` alone in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a). The device then has no required apps.

### Q: Which ImmyBot deployment is used?

> The deployment that ImmyBot picks for the device, the same one it would apply during maintenance, as long as it installs the app. Its settings, such as license keys and site tokens, are used for the install.

### Q: What if an app has several deployments, for example a cross-tenant, a single-tenant and a computer deployment?

> The app is installed once, with the deployment that wins for the device in ImmyBot. A computer or person deployment wins over a single-tenant deployment, which wins over a cross-tenant deployment, so here the computer deployment's version, parameters and license are used. Deployments that target other tenants or other computers are ignored.
>
> The ImmyBot session of the install shows which deployment was used.

### Q: What if ImmyBot has both an install and an uninstall deployment for an app?

> The one that wins for the device decides:
>
> | Deployments That Apply | Result |
> | ---------------------- | ------ |
> | Only an uninstall | `Failed`, and nothing runs. |
> | Install for the computer, uninstall for its tenant | The app is installed. |
> | Install for the tenant, uninstall cross-tenant | The app is installed. |
> | Uninstall for the tenant, install cross-tenant | `Failed`, and nothing runs. |
> | Both at the same level | ImmyBot decides. When the uninstall wins, the app is recorded as `Failed`. |
>
> ImmyBot also decides when a deployment targets a tag, filter script, group or person, because only ImmyBot knows whether it applies to the device. Deployments that ignore the app, only update or audit it, or exclude the device count as an uninstall here.
>
> The reason for these failures is `No install deployment`. To install the app, add an install deployment for the computer, or change the deployment that wins.

### Q: What happens when no deployment applies to the device?

> The app is recorded as `Failed` with the reason `No applicable deployment`, and nothing is installed without the deployment's settings. Add a deployment that targets the device, and the next try installs the app.

### Q: Will the device restart?

> No. Reboots are suppressed. An app that needs a restart finishes setting up at the device's next restart.

### Q: How is the device found in ImmyBot?

> By its computer name, either the short name or the full host name. When the name matches several ImmyBot computers, the serial number picks the right one, and when it matches none, the serial number is searched instead. A device that matches no computer, or more than one, is recorded as failed.

### Q: What happens when an install fails?

> The app is recorded as `Failed` with the time in [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b), and it's tried again 24 hours later. With the Install Failure compound conditions in place, a ticket is created.

### Q: What do the statuses in the result field mean?

> | Status | Meaning |
> | ------ | ------- |
> | `Success` | ImmyBot installed the app and the device found it. |
> | `Failed` | The app wasn't installed, or the device didn't find it afterwards. It's tried again 24 hours later. |
> | `Resolved` | The app failed earlier and is installed now, for example by a later try or by hand. |

### Q: Where do I see why an install failed?

> In the activity output of [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) on the device. It shows the reason for each app, such as `No applicable deployment` or `No install deployment`, the result ImmyBot reported or a sign-in problem, and the ImmyBot session ID.

### Q: What's in the ticket?

> The device name, each app whose install failed, its ImmyBot software or task, when it failed and when it's tried again. The reason is in the autofix activity output on the device.

### Q: How is a ticket closed?

> When the failed apps are installed, by a later try or by hand, [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) changes to `Outcome => Success`. The compound condition then resets and the [ImmyBot Install Failure](/docs/b1175c05-ef30-4f1c-b286-4a844b20b30e) template closes the ticket.

### Q: ImmyBot reported success, but the result says Failed. Why?

> The device checked for the app after ImmyBot finished and found no installed program matching the app name, or no service matching the service name. Compare the name in the rule with the one Programs and Features shows, or with the **Service name** in **Services**, and correct the rule.

### Q: How are the ImmyBot credentials protected?

> They're stored in NinjaOne secure custom fields, which only automations can read. The autofix reads them while it runs and never writes them to disk or to its output. Because every device that runs the autofix receives them for the length of the run, use an app registration dedicated to this solution and rotate its secret regularly.

### Q: How do I rotate the client secret?

> Create a new client secret in the app registration, update [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07), then delete the old secret.

### Q: What does the ImmyBot API rate limit mean for us?

> The ImmyBot API allows 120 requests per minute for the whole instance. Each autofix uses about one request a minute while ImmyBot works, so a wave of a hundred or more devices installing at once, for example after a new app is added at the system level, is throttled. Throttled requests are retried, and devices that still fail are tried again after 24 hours. Adding a new app one organization at a time avoids the wave.

### Q: The detection fails with a line that is not a valid rule. What should I check?

> The output names the custom field and the line. Each rule needs an app or service name, an ImmyBot name and `Wks`, `Svr` or `Win`, separated by `=>`, optionally followed by `=> Svc`, `=> Add` or `=> Remove`. Only [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a) can leave out `Wks`, `Svr` or `Win`. The app or service name must also be a valid regular expression. The ImmyBot name is always needed, so `Firefox => Remove` isn't a valid rule.

### Q: The autofix fails at authentication. What should I check?

> Check that all four credential fields are filled, that the client secret hasn't expired, and that the ImmyBot person uses the Object ID of the enterprise application and has an admin user. If the secret was replaced, update [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07).

### Q: Nothing happens on a device with a missing app. What should I check?

> Check these:
>
> 1. One of the four Required Apps fields that apply to the device holds a rule for its type, `Wks` or `Svr`, or `Win`. For a service rule, check that `Svr` wasn't typed instead of `Svc`.
> 2. The device's agent policy includes the Autofix compound condition for its type.
> 3. [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) and [ImmyBot Required Apps - Autofix](/docs/07979387-82dc-48b9-8967-0ee115d57012) exist under those exact names and run as `System`.
> 4. The **Check** script variable is `Autofix` in the Autofix compound conditions and `Ticket` in the Install Failure compound conditions.
> 5. The app didn't fail in the last 24 hours. [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) shows the time of the last try.
> 6. The device's activity log shows the result of [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842), which says why nothing needed to run.

## Changelog

### 2026-12-30

- Added service rules, which check a Windows service instead of an installed program, for apps such as ThreatLocker that Programs and Features doesn't list.
- Made the operating system optional in [cPVAL ImmyBot Required Apps Device](/docs/945a4b34-c808-4387-b024-0b3a752df91a).
- Limited installs to ImmyBot deployments that install the app. Otherwise, the app is recorded as failed with the reason `No install deployment`.
- When several ImmyBot items share a name, the first one with an install deployment is now used.
- Fixed deployments not being found in some ImmyBot instances, which recorded apps as failed with the reason `No applicable deployment`.
- Added FAQs on service rules, rules without an operating system, and install and uninstall deployments for the same app.

### 2026-12-01

- Initial version of the document
