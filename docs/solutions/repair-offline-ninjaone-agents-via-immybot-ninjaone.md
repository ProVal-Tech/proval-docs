---
id: '1e562ace-329b-4360-9e9b-cd09ebf07aa8'
slug: /1e562ace-329b-4360-9e9b-cd09ebf07aa8
title: 'Repair Offline NinjaOne Agents via ImmyBot - NinjaOne'
title_meta: 'Repair Offline NinjaOne Agents via ImmyBot - NinjaOne'
keywords: ['ninjaone', 'ninja-agent', 'immybot', 'offline', 'repair', 'reinstall', 'immybot-api', 'ninja-api']
description: 'Finds the Windows machines that are offline in NinjaOne but online in ImmyBot, has ImmyBot repair or reinstall their NinjaOne agent with the installer of their location, and records the result on each machine.'
tags: ['solution', 'windows', 'recovery', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Purpose

A Windows machine whose NinjaOne agent has stopped shows as offline in NinjaOne, and NinjaOne can no longer run anything on it to fix the agent. ImmyBot often still reaches the same machine through its own agent. This solution uses that second path to bring the NinjaOne agent back.

Once a day, the [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task runs the [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) automation on one primary machine. It lists the offline Windows machines in NinjaOne, finds each one in ImmyBot by name and, when ImmyBot reports it online, starts the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script on it. The script restarts the NinjaOne agent service, and reinstalls the agent with the installer of the machine's location when the service doesn't stay running. Once a week, the [Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208) task refreshes that installer for every location. The result of each machine is saved in its custom fields, even while it's offline.

**Platform:** `NinjaOne`

### Key Capabilities

- **A second way in** – Reaches machines that NinjaOne can't, through the ImmyBot agent, so a stopped NinjaOne agent doesn't need a site visit or a remote session.
- **Repair before reinstall** – The agent service is restarted first. The agent is reinstalled only when the service doesn't stay running for 5 minutes, and installed when the service is missing.
- **The right installer** – Each machine is reinstalled with the NinjaOne agent MSI of its own location, so it comes back under the same organization and location. The installers are refreshed every week.
- **One run for every client** – The automation works through the NinjaOne and ImmyBot APIs, so one run on one machine covers every organization the NinjaOne API client can see.
- **Safe matching** – The script runs only when exactly one ImmyBot computer with the machine's name is online, so it never runs on the wrong computer.
- **Result on each machine** – The result and the time of the last check are written to custom fields of the offline machine through the NinjaOne API.
- **Verified script** – The ImmyBot script runs only the published, signed version of the ProVal repair script.

### Important Caveats & Behavior

- **Names must match** – A machine is found in ImmyBot by its name. The NinjaOne system name must be the same as the ImmyBot computer name, or the machine gets the result `Not in ImmyBot`.
- **Started, not confirmed** – The automation starts the ImmyBot script and doesn't wait for it. `Script started` means only that the script was started. Check the script's output in ImmyBot, and the machine in NinjaOne once its agent is back online.
- **One primary machine only** – Each run already covers every offline machine. Targeting more than one machine starts the ImmyBot script more than once on the same machines.
- **The installer URL is sensitive** – Anyone with the installer URL of a location can add a device to that location. The automations never write it to their output. Keep the **Technician** permission of [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) limited to those who need it.
- **Installers are replaced every week** – [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) creates a new installer for every location and replaces the value in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6), including a path entered by hand.
- **ImmyBot credentials are shared** – The four ImmyBot credential fields are the same system fields that [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) uses, so both solutions sign in with the same app registration. A new client secret applies to both.
- **ImmyBot API rate limit** – The ImmyBot API allows 120 requests per minute for the whole instance, shared with every other integration that uses it. The automation waits 0.55 seconds before each ImmyBot request, so a long list of offline machines takes several minutes.
- **Machines offline in both tools** – A machine that ImmyBot also reports offline gets the result `Offline in ImmyBot`, and it's checked again at the next daily run.
- **Windows only** – Only Windows workstations and servers are checked. Macs and Linux devices are left out.

## How It Works

1. **Installers:** every Monday, the [Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208) task runs [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) on the primary machine. It creates the NinjaOne agent MSI of every location through the NinjaOne API and saves its URL in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) of that location.
2. **Offline machines:** every day, the [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task runs [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) on the primary machine. It signs in to NinjaOne and ImmyBot, loads the ImmyBot script and lists every offline Windows machine in NinjaOne.
3. **Match:** for each offline machine, it looks for the ImmyBot computers with the same name and picks the one that ImmyBot reports online.
4. **Repair:** it starts the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) ImmyBot script on that computer, with the installer of the machine's location. On the machine, the script restarts the `NinjaRMMAgent` service, and reinstalls the agent from the installer when the service doesn't stay running.
5. **Result:** it saves the result in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and the time in [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) of the offline machine, through the NinjaOne API.

```mermaid
flowchart LR
    A[Set Ninja Installer<br/>weekly] --> B[cPVAL Ninja Installer<br/>each location]
    C[Repair Offline task<br/>daily] --> D[Repair Offline NinjaOne<br/>Agents via ImmyBot]
    B --> D
    D -->|offline Windows machines| E[NinjaOne API]
    D -->|same name, online| F[ImmyBot API]
    F --> G[Repair Ninja Agent<br/>ImmyBot script]
    G -->|restart or reinstall| H[NinjaOne agent<br/>back online]
    D --> I[cPVAL Ninja Agent<br/>Repair Status and Started]
```

## Prerequisites

- An ImmyBot instance, with the ImmyBot agent installed on the Windows machines to repair.
- The same name for each machine in both tools: the NinjaOne system name must equal the ImmyBot computer name.
- A NinjaOne API client app with the **Client credentials** grant type and the **Monitoring** and **Management** scopes, created in [Step 1](#step-1-create-the-ninjaone-api-client-app).
- A Microsoft Entra ID app registration added to ImmyBot as an admin user, created in [Step 2](#step-2-create-the-immybot-api-app-registration).
- One always-on Windows device to run the automations, such as a utility server: the primary machine. It needs HTTPS access to your NinjaOne instance, `login.microsoftonline.com` and your ImmyBot instance.
- On the machines to repair, HTTPS access to `contentrepo.net`, to the PowerShell Gallery on the first run, and to the NinjaOne installer URL when the agent is reinstalled.

## Associated Content

### ImmyBot Script

| Name | Purpose |
|---|---|
| [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) | Runs on the offline machine through ImmyBot. Restarts the NinjaOne agent service, and reinstalls the agent from the location's installer when the service doesn't stay running. |

### Custom Fields: NinjaOne API Credentials

Set at the system level, on the **Client_Credentials_API** tab. Other ProVal solutions use the client ID and secret too, so they may already exist.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | System | Secure | Client ID of the NinjaOne API client app. |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | System | Secure | Client secret of the NinjaOne API client app. |
| [cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7) | System | Text | The NinjaOne instance the API requests go to. |

### Custom Fields: ImmyBot API Credentials

Set at the system level, on the system's **ImmyBot Required Apps** tab. They're shared with [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4), so they may already exist.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | System | Secure | Entra ID domain or tenant ID of the app registration. |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | System | Secure | Application (client) ID of the app registration. |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | System | Secure | Client secret value of the app registration. |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | System | Secure | ImmyBot instance subdomain, the part before `.immy.bot`. |

### Custom Fields: Installer and Results

On the **Repair Ninja Agent** tab of locations and of the Windows Systems role.

| Name | Level | Type | Purpose |
|---|---|---|---|
| [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) | Location | Text | The NinjaOne agent MSI of the location. Written by [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) and passed to the ImmyBot script. |
| [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) | Device | Multi-line | The result of the last check of the offline machine. |
| [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) | Device | Text | When the offline machine was last checked, in UTC. |

### Automations

| Name | Purpose |
|---|---|
| [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) | Creates the NinjaOne agent MSI of every location and saves it in [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6). |
| [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) | Finds the offline Windows machines, starts the ImmyBot script on the ones that are online in ImmyBot and saves the result of each machine. |

### Tasks

| Name | Purpose |
|---|---|
| [Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208) | Runs [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) on the primary machine every Monday. |
| [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) | Runs [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) on the primary machine every day. |

## Implementation

### Step 1: Create the NinjaOne API client app

Both automations sign in to the NinjaOne API with a client credentials app. If [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) and [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) are already filled for another ProVal automation, reuse that app and check that it has the **Monitoring** and **Management** scopes. **Management** is needed to create the installers and to write the result fields.

Otherwise, in NinjaOne, go to **Administration** > **Apps** > **API** > **Client App IDs** and click **Add**.

| Setting | Value |
| ------- | ----- |
| Application platform | `API Services (machine-to-machine)` |
| Name | Any name, for example `Repair Offline NinjaOne Agents` |
| Redirect URIs | `http://localhost:8080/`. It isn't used, but the field needs a value. |
| Scopes | `Monitoring`, `Management`. Leave **Control** unchecked. |
| Allowed grant types | `Client credentials` only |

Click **Add**, then copy the **Client ID** and the **Client Secret**.

:::note
NinjaOne shows the client secret only once. If you close the dialog before copying it, generate a new one.
:::

### Step 2: Create the ImmyBot API app registration

[Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) signs in to the ImmyBot API with a Microsoft Entra ID app registration that ImmyBot knows as an admin user. Create one in the Entra ID tenant that holds your ImmyBot instance. You need an account that can create app registrations in that tenant and an ImmyBot admin account.

:::note
If [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) is already set up, its app registration and the four ImmyBot credential fields are already in place. Skip this step: both solutions use the same app registration.
:::

#### Register the application

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/), open **App registrations** and click **New registration**.
2. Name it, for example `NinjaOne ImmyBot API`, keep every other setting at its default, and click **Register**.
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
2. Paste the enterprise application's Object ID into the **AD External ID** field, which newer versions of ImmyBot label **Azure Object ID**. Fill in the rest of the form, for example with the name `NinjaOne ImmyBot API`, and save the person.
3. Create a user from this person and grant it admin privileges.

![ImmyBot person](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image8.webp)

![ImmyBot admin user](../../static/img/docs/415d205d-a94d-466d-b6f5-9465329aa9a4/image9.webp)

### Step 3: Create the custom fields

This solution uses **10 custom fields**. Some may already exist: the NinjaOne API client ID and secret from other ProVal solutions, and the four ImmyBot credential fields from [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4). Create only the missing ones, in either of two ways.

#### Option A: Import Them From the ProVal NinjaRMM Field Sync Portal

The [NinjaRMM Field Sync](https://ninjafields.provaltech.com/) portal creates the fields in the target instance for you, with the correct type, level, permissions, API access and custom tab already set.

1. Sign in to the [NinjaRMM Field Sync](https://ninjafields.provaltech.com/) portal.
2. Set the **Source Instance** to `ProVal Dev`.
3. Open **Filters** and set the **Custom Tab** filter to these three tabs:
    - `Repair Ninja Agent`
    - `Client_Credentials_API`
    - `ImmyBot Required Apps`
4. Set the **Target Instance** to the partner instance you're implementing in.
5. Select the 10 fields listed in [Option B](#option-b-create-the-fields-manually) that don't exist yet, and click **Deploy Selected**. The **ImmyBot Required Apps** tab also holds the rule and status fields of that solution: leave them unselected unless you use it.

:::note
**Check the result before moving on.** Confirm that all 10 fields are present, at their level only:

- The three NinjaOne API fields and the four ImmyBot fields at the system level.
- [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) at the location level, with its **API** permission set to **Read/Write**.
- [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e) at the device level, applying to Windows workstations and servers, with their **API** permission set to **Read/Write**. They're written while the machine is offline, so the API is the only way in.
:::

#### Option B: Create the Fields Manually

Create each field as described in its document, at its level only and with the **Automation**, **API** and **Technician** permissions shown there.

- [Custom Field: cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88)
- [Custom Field: cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e)
- [Custom Field: cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7)
- [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
- [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
- [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
- [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)
- [Custom Field: cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6)
- [Custom Field: cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f)
- [Custom Field: cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e)

### Step 4: Fill the credential fields

Set the seven credential fields at the system level with the values from Steps 1 and 2. All seven need a value, or the automations stop before they change anything. (Ask the partner to create the API credentials and fill in these custom fields.)

| Custom Field | Value |
| ------------ | ----- |
| [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) | The **Client ID** of the NinjaOne API client app |
| [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e) | The **Client Secret** of the NinjaOne API client app |
| [cPVAL Ninja Instance](/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7) | The part of your NinjaOne address before `.rmmservices.net`, for example `contoso` for `https://contoso.rmmservices.net`. For an instance on another host, enter its full host name. |
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | Your Entra ID domain, for example `contoso.com`, or the **Directory (tenant) ID** |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | The **Application (client) ID** |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | The client secret **Value** |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | The part of your ImmyBot address before `.immy.bot`, for example `contoso` for `https://contoso.immy.bot` |

### Step 5: Create the ImmyBot script

Add the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script to ImmyBot as described in the [Script Creation Guide](/docs/c2975ff8-5569-488f-b737-398e3156a182), with the settings listed in its document. Keep the `Installer` parameter in its `param()` block and save the script.

After saving, note the script ID that ImmyBot shows in the address bar. The automation needs it in [Step 8](#step-8-create-the-scheduled-tasks).

![Script ID](../../static/img/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92/image1.webp)

- [ImmyBot Script: Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92)

### Step 6: Create the automations

Add both automations to the NinjaOne automation library with **Run as** set to `System`.

- [Automation: Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)

### Step 7: Fill the installers

Choose the primary machine: one always-on Windows device, such as a utility server. Run [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) on it once by hand, so every location has an installer before the repair first runs. The weekly task only starts on the next Monday.

Check that the activity output shows a `[PASS]` line for each location, and that [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) holds a URL on a few locations.

### Step 8: Create the scheduled tasks

Create both tasks with the primary machine as their **only** target.

- [Task: Set Ninja Installer](/docs/ff131748-ab58-4843-ada5-dfb0b5b6f208)
- [Task: Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08)

In the [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task, set these automation parameters:

| Parameter | Value |
| --------- | ----- |
| Immy Script ID | The script ID from [Step 5](#step-5-create-the-immybot-script). The default, `947`, works only when the script has that ID. |
| Immy Script Parameter Name | `Installer`, unless the script takes the installer in another parameter |

To try it before the first scheduled run, run [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) by hand on the primary machine, with the same parameters, while a test machine is offline in NinjaOne but online in ImmyBot.

You'll know it worked when the activity output on the primary machine shows a line for each offline machine and a summary, each offline Windows machine shows a result in [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) and a time in [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e), ImmyBot shows a run of [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) on each machine with `Script started`, and those machines come back online in NinjaOne.

## FAQ

### Q: What does this solution do?

> Once a day, it finds the Windows machines that are offline in NinjaOne but online in ImmyBot, and has ImmyBot restart or reinstall their NinjaOne agent with the installer of their location. The result of each machine is saved in its custom fields.

### Q: Which machines does it cover?

> Every Windows workstation and server that NinjaOne reports offline and that the NinjaOne API client can see, across all organizations. Macs and Linux devices are left out. Only machines that have the ImmyBot agent and are online in ImmyBot can be repaired.

### Q: How is the machine found in ImmyBot?

> By its name. The NinjaOne system name must be the same as the ImmyBot computer name. Offline ImmyBot computers are included in the search, and the one that ImmyBot reports online is picked. When more than one computer with that name is online, nothing is run and the result is `Skipped`.

### Q: Does it reinstall the agent every time?

> No. The script restarts the `NinjaRMMAgent` service first and watches it for up to 5 minutes. The agent is reinstalled only when the service doesn't stay running, and installed when the service doesn't exist.

### Q: Which installer is used?

> The NinjaOne agent MSI of the machine's location, from [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6). [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) creates it for every location every Monday. The installer is downloaded only when the agent has to be installed or reinstalled.

### Q: Can I use my own MSI path for a location?

> The field also takes a local or UNC path that the machine can reach. When the script runs as System, a UNC path must be readable by the computer account. [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) replaces the value of every location at its next run, so a path entered by hand doesn't last past the next Monday.

### Q: What do the results mean?

> | Result | Meaning |
> | ------ | ------- |
> | `Script started` | The ImmyBot script was started on the machine. Check its output in ImmyBot. |
> | `Offline in ImmyBot` | ImmyBot also reports the machine offline, so nothing was run. It's checked again at the next run. |
> | `Not in ImmyBot` | No ImmyBot computer has the machine's name. |
> | `Skipped` | More than one ImmyBot computer with the machine's name is online, or ImmyBot didn't report whether one is online. |
> | `No installer` | [cPVAL Ninja Installer](/docs/a2b88e11-6dd9-4c3e-bb43-ab0262af56f6) is empty for the machine's location. |
> | `Error` | An API call failed. The reason is in the activity output of the automation. |

### Q: How do I know the repair worked?

> `Script started` only means the script was started. The script's output in ImmyBot shows what it did. On the machine, the log is in `C:\ProgramData\_Automation\Script\Repair-NinjaAgent\Repair-NinjaAgent-log.txt`, and `Repair-NinjaAgent-error.txt` in the same folder appears only when the repair failed. Once the agent is running, the machine comes back online in NinjaOne.

### Q: Why are the result fields still filled on a machine that's back online?

> They aren't cleared when the machine comes back online. Read them together with the machine's online status and the time in [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e).

### Q: A machine shows `Not in ImmyBot`. What should I check?

> Check that the machine has the ImmyBot agent, and that its name in ImmyBot is exactly its system name in NinjaOne. A machine renamed in one tool but not the other isn't matched.

### Q: Every machine shows `No installer`. What should I check?

> [Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) hasn't filled the locations yet. Run it once by hand on the primary machine, and check its activity output for `[FAIL]` lines. Its NinjaOne API client app needs the **Management** scope to create installers.

### Q: The status field shows `Checking`. What does it mean?

> At the start of each run, the automation writes `Checking` on the first offline machine to test that it can save results, then replaces it with the real result. If `Checking` stays, the test or the run failed. Check the activity output of the automation, and that the result fields apply to Windows machines with the **API** permission set to **Read/Write**.

### Q: Why should the tasks target only one machine?

> Each run already covers every organization and location through the APIs. More targets would create the installers several times, and start the ImmyBot script more than once on the same machines.

### Q: What happens if the primary machine is offline?

> The run doesn't happen. The next daily run covers the machines that are offline then. The locations keep the installers of the previous weekly run.

### Q: The automation fails at the ImmyBot sign-in. What should I check?

> Check that the four ImmyBot credential fields are filled, that the client secret hasn't expired, and that the ImmyBot person uses the Object ID of the enterprise application and has an admin user. The output names the field to check for common Entra ID errors, such as an Object ID used in place of the Application (client) ID or an expired secret.

### Q: The automation fails before checking any machine with a script error. What should I check?

> Check that **Immy Script ID** is the ID of [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) in your ImmyBot instance, and that the saved script has the parameter named in **Immy Script Parameter Name**. The automation reads the saved script, so save it in ImmyBot after any change.

### Q: How are the credentials protected?

> They're stored in NinjaOne secure custom fields, which only automations can read. They're read only on the primary machine, and client IDs, client secrets, the tenant and every GUID are replaced with `[hidden]` in error messages.

### Q: How do I rotate the ImmyBot client secret?

> Create a new client secret in the app registration, update [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07), then delete the old secret. [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) uses the same field, so it gets the new secret too.

### Q: A machine is online in ImmyBot but wasn't repaired. What should I check?

> Check these:
>
> 1. The machine is a Windows workstation or server and NinjaOne reports it offline.
> 2. [cPVAL Ninja Agent Repair Status](/docs/b7b6c2a7-06c5-499a-8d8e-19efb62c494f) on the machine, and the time in [cPVAL Ninja Agent Repair Started](/docs/8d9eb596-7a3d-4fde-a3d0-1b5f3edcbb8e). The result says why nothing was run.
> 3. The activity output of [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) on the primary machine, which has a line for each machine with its ImmyBot computer ID.
> 4. For `Script started`, the script's output in ImmyBot and the log file on the machine. The machine needs HTTPS access to `contentrepo.net`, and to the installer URL when the agent is reinstalled.
> 5. The [Repair Offline NinjaOne Agents via ImmyBot](/docs/b3dbb76b-b7e5-4e72-88e3-8d7388153e08) task targets the primary machine and the primary machine was online when the task was due.

## Changelog

### 2026-12-21

- Initial version of the document
