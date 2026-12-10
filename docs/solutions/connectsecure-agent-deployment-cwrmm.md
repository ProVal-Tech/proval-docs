---
id: '8feca3a0-463c-431c-84b2-f0517f48e7b1'
slug: /8feca3a0-463c-431c-84b2-f0517f48e7b1
title: 'ConnectSecure Agent Deployment'
title_meta: 'ConnectSecure Agent Deployment'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'agent']
description: 'Automates the deployment of the ConnectSecure v4 Vulnerability Scan Agent on Windows and macOS endpoints through the ConnectWise RMM platform.'
tags: ['vulnerability', 'security', 'deployment', 'windows', 'macos']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Purpose

The ConnectSecure Agent Deployment solution automates the deployment of the ConnectSecure v4 Vulnerability Scan Agent (formerly the CyberCNS agent) through the ConnectWise RMM platform. It identifies Windows and macOS machines that are opted in for ConnectSecure deployment but do not have the ConnectSecure agent installed, and deploys the agent to them automatically using the ConnectSecure credentials stored in company-level custom fields.

The solution uses centralized configuration through ConnectWise RMM custom fields to control which Windows endpoints receive the agent (workstations, servers, or both), whether macOS endpoints receive it, to supply the ConnectSecure Company ID, Tenant ID, and User Secret, and to exclude individual sites or endpoints from deployment.

### How It Works

1. **Authentication values**: The ConnectSecure Company ID, Tenant ID, and User Secret are stored in three company-level custom fields. The values come from the ConnectSecure portal and are used to register each agent to the correct ConnectSecure company.
2. **Windows targeting**: The [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) drop-down sets which Windows endpoints of the company are eligible: `Windows Workstations and Servers`, `Windows Workstations`, or `Windows Servers`. `Disabled` turns Windows deployment off for the company.
3. **macOS targeting**: The [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) flag makes the company's macOS endpoints eligible. It works independently of the Windows drop-down.
4. **Exclusions**: The [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7) and [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365) flags remove a whole site or a single endpoint from deployment, on Windows and macOS, without changing the company settings.
5. **Dynamic targeting**: The [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) dynamic group contains only the endpoints that are opted in, are not excluded, and do not have the ConnectSecure agent installed. Endpoints leave the group automatically once the agent is detected.
6. **Automated deployment**: The [Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc) task is scheduled once per day against the dynamic group. It downloads the latest ConnectSecure installer for the endpoint's operating system, installs the agent silently with the stored credentials, verifies the installation, and fails the task with the reason if any step does not succeed.

### Key Capabilities

1. **Automated ConnectSecure Agent Deployment**  
   Deploys the ConnectSecure agent to Windows and macOS endpoints where deployment is enabled and the agent is not detected.

2. **Workstation, Server, and macOS Targeting**  
   Deploys to Windows workstations, Windows servers, or both, and to macOS endpoints, per company.

3. **Centralized Configuration**  
   Uses ConnectWise RMM custom fields to manage the ConnectSecure Company ID, Tenant ID, User Secret, and deployment options per company.

4. **Site and Endpoint-Level Exclusions**  
   Excludes specific sites or individual endpoints from deployment without changing the company-level configuration.

5. **Latest Installer on Every Run**  
   Downloads the current ConnectSecure installer from ConnectSecure during execution, so no installer file or URL needs to be maintained.

6. **Installation Validation**  
   Confirms that the agent is installed after deployment: the `CyberCnsAgent` service on Windows, and the `/opt/CyberCNSAgent/agent_id.txt` registration file on macOS.

7. **Clear Failure Reporting**  
   Every failure is written with the prefix `An error occurred: `, and the task is marked as failed with the reason shown in its output.

### Important Caveats & Behavior

1. **Windows and macOS Are Enabled Separately**

   [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) controls Windows endpoints only, and [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) controls macOS endpoints only. A company can have macOS deployment enabled while Windows deployment is `Disabled`, and the other way round.

2. **Exclusions Apply to Automatic Deployment Only**

   The exclusion flags are evaluated by the dynamic group. A manual run of the task against an excluded site or endpoint will still install the agent.

3. **No Secure Custom Field Type**

   ConnectWise RMM does not offer an encrypted or secure custom field type, so [cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862) is a Text Box field. Its value is visible to any user whose application role can view custom field values. Limit the `Custom Fields Values > View` permission accordingly.

4. **Configuration Updates**

   Changes to the credential fields are used the next time the task runs. Agents that are already installed are not re-registered, unless the task is run manually with the `Force` parameter enabled.

5. **Installation Permissions**

   The task runs as `System`. Administrative rights are required to install the agent.

6. **Network Access**

   Endpoints need outbound access to the ConnectSecure download and portal endpoints listed in ConnectSecure's Agent Dependency documentation. Without it, the agent may install but cannot check in.

## Associated Content

### Custom Fields

| Name | Level | Type | Purpose |
| ---- | ----- | ---- | ------- |
| [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) | Company | Dropdown | Selects the Windows endpoints of the company that receive the ConnectSecure agent automatically: `Windows Workstations and Servers`, `Windows Workstations`, `Windows Servers`, or `Disabled`. |
| [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) | Company | Flag | Allows the ConnectSecure deployment on the company's macOS endpoints as well. |
| [cPVAL_ConnectSecure_CompanyID](/docs/10e6eda8-2f54-4827-a045-b33b8b90772d) | Company | Text Box | Stores the ConnectSecure Company ID that identifies the company in the ConnectSecure portal. |
| [cPVAL_ConnectSecure_TenantID](/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed) | Company | Text Box | Stores the top-level ConnectSecure Tenant ID. |
| [cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862) | Company | Text Box | Stores the ConnectSecure User Secret used to authenticate the agent registration. |
| [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7) | Site | Flag | Excludes all endpoints of the site from automatic ConnectSecure agent deployment. |
| [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365) | Endpoint | Flag | Excludes the endpoint from automatic ConnectSecure agent deployment. |

### Group

| Name | Purpose |
| ---- | ------- |
| [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) | Dynamic group of Windows and macOS endpoints that are opted in for ConnectSecure deployment, are not excluded at the site or endpoint level, and do not have the ConnectSecure agent installed. |

### Task

| Name | Purpose |
| ---- | ------- |
| [Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc) | Downloads the latest ConnectSecure installer, installs the ConnectSecure Vulnerability Scan Agent silently on Windows and macOS with the company's Company ID, Tenant ID, and User Secret, and verifies the installation. |

## Implementation

### Step 1: Create the Custom Fields

Create all the custom fields listed below in ConnectWise RMM. They are required for the solution to work.

- [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d)
- [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a)
- [cPVAL_ConnectSecure_CompanyID](/docs/10e6eda8-2f54-4827-a045-b33b8b90772d)
- [cPVAL_ConnectSecure_TenantID](/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed)
- [cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862)
- [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7)
- [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365)

### Step 2: Create the Group

Create the dynamic group that targets the eligible Windows and macOS endpoints.

- [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd)

### Step 3: Create the Task

Create the task that installs the agent on the targeted endpoints.

- [Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc)

### Step 4: Schedule the Task

Schedule the [Task: Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc) to run once per day against the [Group: ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd), as described in the [Schedule Task](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc) section of the task's document.

### Step 5: Populate the Authentication Fields

For each company where ConnectSecure should be deployed, enter the following values on the company:

- [cPVAL_ConnectSecure_CompanyID](/docs/10e6eda8-2f54-4827-a045-b33b8b90772d): the ConnectSecure Company ID
- [cPVAL_ConnectSecure_TenantID](/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed): the ConnectSecure Tenant ID
- [cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862): the ConnectSecure User Secret

To find the values, sign in to the ConnectSecure portal, switch to the company (the installer options are not shown at the Global level), and open `Overview` ➞ `Agents` ➞ `Download Agent`. The install command shown for the agent contains all three values:

| Install command switch | Custom Field |
| ---------------------- | ------------ |
| `-c` | cPVAL_ConnectSecure_CompanyID |
| `-e` | cPVAL_ConnectSecure_TenantID |
| `-j` | cPVAL_ConnectSecure_UserSecret |

> For instructions on locating these values in the ConnectSecure portal, refer to the [ConnectSecure installation guide](https://cybercns.atlassian.net/wiki/spaces/CVB/pages/2103410891/How+To+Install+ConnectSecure+Agent#Instructions).

### Step 6: Enable Deployment

Set [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) on the company for Windows endpoints:

| Value | Effect |
| ----- | ------ |
| `Windows Workstations and Servers` | Deploys to all Windows endpoints of the company. |
| `Windows Workstations` | Deploys to Windows workstations of the company only. |
| `Windows Servers` | Deploys to Windows servers of the company only. |
| `Disabled` | No Windows endpoint of the company is targeted. This is the default. |

Set [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) to `Yes` on the company to deploy to its macOS endpoints as well. The default is `No`.

### Step 7: Configure Exclusions (Optional)

- To exclude a whole site, set [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7) to `Yes` on the site.
- To exclude a single endpoint, set [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365) to `Yes` on the endpoint.

Once the fields are set, eligible endpoints join the [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) group and receive the agent at the next scheduled run of the task.

## FAQ

### Q: How does the ConnectSecure Agent Deployment solution work?

> The [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) group collects the endpoints that are opted in, are not excluded, and do not have the ConnectSecure agent installed. The [Deploy ConnectSecure Agent](/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc) task runs daily against the group, installs the agent with the company's ConnectSecure credentials, and verifies the installation. Endpoints leave the group once the agent is detected.

### Q: Which endpoints are targeted?

> An endpoint is targeted when its site and the endpoint itself are not excluded, the ConnectSecure agent is not detected, and:
>
> - for a Windows workstation, the company's [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) value is `Windows Workstations and Servers` or `Windows Workstations`;
> - for a Windows server, the value is `Windows Workstations and Servers` or `Windows Servers`;
> - for a macOS endpoint, the company has [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) set to `Yes`.

### Q: How do I deploy the agent only to macOS endpoints?

> Leave [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) set to `Disabled` and set [cPVAL_ConnectSecure_Deploy_Mac](/docs/23cc7dc9-453b-45f4-acca-3e8c9cbe7c2a) to `Yes` on the company.

### Q: How do I check whether an endpoint is pending deployment?

> Open `ENDPOINTS` ➞ `Groups` ➞ [ConnectSecure Agent Deployment [Windows, MAC]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd). Every endpoint listed there is waiting for the agent. If an endpoint you expect is missing, check the company's deployment settings, both exclusion flags, and whether the ConnectSecure agent is already detected on the endpoint.

### Q: How do I exclude a site from deployment?

> Set [cPVAL_ConnectSecure_Exclude_Site](/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7) to `Yes` on the site. All endpoints of the site leave the group.

### Q: How do I exclude a single endpoint?

> Set [cPVAL_ConnectSecure_Exclude_Comp](/docs/8977074d-aa7b-4498-9a23-350023b74365) to `Yes` on the endpoint.

### Q: Will the task reinstall the agent on endpoints that already have it?

> No. The task skips the installation when the agent is already present: the `CyberCnsAgent` service on Windows, or `/opt/CyberCNSAgent/agent_id.txt` on macOS. To reinstall or re-register an agent, run the task manually with the `Force` parameter enabled.

### Q: How soon after enabling deployment does an endpoint get the agent?

> Dynamic groups update in near real time, so the endpoint joins the group shortly after the fields are set. The agent is installed at the next daily run of the task. Endpoints that are offline at that time run the task at their next check-in.

### Q: What happens if a credential field is empty or wrong?

> If any of the three credential fields is empty, the task fails before downloading anything and its output names every custom field that needs a value. Wrong values let the installer run, but the agent cannot register with ConnectSecure, and the task fails when the verification times out. Correct the values on the company and the next run uses them.

### Q: I changed the credentials. Are existing agents updated?

> No. New values are used on future installations only. To re-register an existing agent with new values, run the task manually with the `Force` parameter enabled.

### Q: Where are the ConnectSecure agent logs?

> On Windows, the agent installs to `C:\Program Files (x86)\CyberCNSAgent` and logs to `C:\Program Files (x86)\CyberCNSAgent\logs\cybercns.log`. On macOS, the agent installs to `/opt/CyberCNSAgent` and logs to `/opt/CyberCNSAgent/logs`.

### Q: The task succeeded but the endpoint is not in the ConnectSecure portal. Why?

> The agent is installed but cannot reach ConnectSecure, or it registered to a different company. Check outbound access to the hosts in ConnectSecure's Agent Dependency documentation, and confirm the Company ID on the company matches the company in the portal.

### Q: Can different companies use different ConnectSecure tenants or options?

> Yes. All configuration fields are company-level, so each company carries its own credentials and deployment options.

## Changelog

### 2026-12-04

- Initial version of the document