---
id: '79b3e8ec-c325-4e12-b748-c47cef104fcc'
slug: /79b3e8ec-c325-4e12-b748-c47cef104fcc
title: 'Deploy ConnectSecure Agent [Windows, Mac]'
title_meta: 'Deploy ConnectSecure Agent [Windows, Mac]'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'installer', 'agent']
description: 'Downloads and installs the ConnectSecure v4 Vulnerability Scan Agent on Windows and macOS machines through ConnectWise RMM, using the ConnectSecure Company ID, Tenant ID, and User Secret stored in company-level custom fields.'
tags: ['vulnerability', 'security', 'installation', 'windows', 'macos']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Installs the ConnectSecure v4 Vulnerability Scan Agent (formerly the CyberCNS agent) on Windows and macOS machines.

The task reads the ConnectSecure Company ID, Tenant ID, and User Secret from the company-level custom fields [cPVAL_ConnectSecure_CompanyID](/docs/10e6eda8-2f54-4827-a045-b33b8b90772d), [cPVAL_ConnectSecure_TenantID](/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed), and [cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862). All three values are required on both platforms.

On Windows, the PowerShell script:

- Exits without making changes if the `CyberCNSAgent` service already exists, unless `Force` is set.
- Stops with an error if the Company ID, Tenant ID, or User Secret is empty.
- Gets the current Windows agent download link from the ConnectSecure configuration API and downloads `cybercnsagent.exe`.
- Runs the installer silently with the Company ID (`-c`), Tenant ID (`-e`), and User Secret (`-j`).
- Verifies the installation by confirming that the `CyberCNSAgent` service exists.

On macOS, the Bash script:

- Exits without making changes if the ConnectSecure agent is already installed in `/opt/CyberCNSAgent`, unless `Force` is set.
- Stops with an error if the Company ID, Tenant ID, or User Secret is empty.
- Gets the current macOS (`darwin`) agent download link from the ConnectSecure configuration API and downloads the installer package.
- Installs the package and runs the ConnectSecure install script with the Company ID, Tenant ID, and User Secret.
- Verifies the installation by confirming that the agent is present in `/opt/CyberCNSAgent`.

Every failure exits with a non-zero code and writes the reason to the Script Log.

## Sample Run

- Go to Action -> Run
  
  ![Sample Run](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image.webp)

- Click Next
  
  ![Sample Run](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-5.webp)

- Choose Target and Click Next
  
  ![Sample Run](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-2.webp)

- Set the parameter `Force`. Leave blank or set to `False` value act same. Setting it to `True`, it will skip the application installed check and forcefully to attempt to install it. Click Next
  
  ![Sample Run](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-3.webp)

- Schedule the task and Click Next
  
  ![Sample Run](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-4.webp)

## Dependencies

- [Custom Field: cPVAL_ConnectSecure_CompanyID](/docs/10e6eda8-2f54-4827-a045-b33b8b90772d)
- [Custom Field: cPVAL_ConnectSecure_TenantID](/docs/29c1bcd3-62ba-4e94-b05e-8baca58554ed)
- [Custom Field: cPVAL_ConnectSecure_UserSecret](/docs/a304515d-0f73-480b-ac0e-27385600a862)
- [Group: ConnectSecure Agent Deployment [Windows]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## User Parameters

| Name | Example | Accepted Values | Required | Default | Type | Description |
| ---- | ------- | --------------- | -------- | ------- | ---- | ----------- |
| Force | `True` | `True`, `False` | `No` | `False` | `Flag` | Downloads and reinstalls the agent even if the ConnectSecure agent is already detected on the endpoint. Use it to repair an agent or to re-register it with new credentials. |

## Custom Fields

| Name | Level | Type | Required | Description |
| ---- | ----- | ---- | -------- | ----------- |
| cPVAL_ConnectSecure_CompanyID | Company | Text Box | Yes | The ConnectSecure Company ID that identifies the company in the ConnectSecure portal. Passed to the installer as `-c`. |
| cPVAL_ConnectSecure_TenantID | Company | Text Box | Yes | The top-level ConnectSecure Tenant ID. Passed to the installer as `-e`. |
| cPVAL_ConnectSecure_UserSecret | Company | Text Box | Yes | The ConnectSecure User Secret that authenticates the agent registration. Passed to the installer as `-j`. |

> For instructions on locating these values in the ConnectSecure portal, refer to the [ConnectSecure installation guide](https://cybercns.atlassian.net/wiki/spaces/CVB/pages/2103410891/How+To+Install+ConnectSecure+Agent#Instructions).

## Task Setup Path

- **Tasks Path:** `AUTOMATION` ➞ `Tasks`  
- **Task Type:** `Script Editor`  

## Task Creation

### Description

- **Name:** `Deploy ConnectSecure Agent`  
- **Description:**

    ```
    Downloads and installs the ConnectSecure v4 Vulnerability Scan Agent on Windows and macOS machines, using the Company ID, Tenant ID, and User Secret stored in the cPVAL_ConnectSecure_CompanyID, cPVAL_ConnectSecure_TenantID, and cPVAL_ConnectSecure_UserSecret company custom fields.

    Requirements:
    - Administrator or SYSTEM rights to install software.
    - A valid ConnectSecure Company ID, Tenant ID, and User Secret on the company.
    - Outbound access to the ConnectSecure download and portal endpoints.
    ```

- **Category:** `Application`  
- **Script Isolation Mode:** `Inactive`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-6.webp)

### Parameters

| Parameter Name | Required Field | Parameter Type | Default Value |
| -------------- | -------------- | -------------- | ------------- |
| Force | Disabled | Flag | False |

**Force:**  
![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-7.webp)

### Script Editor

#### Row 1: Set Pre-defined Variable ( @CompanyID@ = cPVAL_ConnectSecure_CompanyID )

- **Variable Name:** `CompanyID`  
- **Type:** `Custom Field`  
- **Custom Field:** `cPVAL_ConnectSecure_CompanyID`  
- **Continue on Failure:** `False`  
- **Operating System:** `Windows`, `MacOS`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-10.webp)

#### Row 2: Set Pre-defined Variable ( @TenantID@ = cPVAL_ConnectSecure_TenantID )

- **Variable Name:** `TenantID`  
- **Type:** `Custom Field`  
- **Custom Field:** `cPVAL_ConnectSecure_TenantID`  
- **Continue on Failure:** `False`  
- **Operating System:** `Windows`, `MacOS`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-11.webp)

#### Row 3: Set Pre-defined Variable ( @UserSecret@ = cPVAL_ConnectSecure_UserSecret )

- **Variable Name:** `UserSecret`  
- **Type:** `Custom Field`  
- **Custom Field:** `cPVAL_ConnectSecure_UserSecret`  
- **Continue on Failure:** `False`  
- **Operating System:** `Windows`, `MacOS`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-12.webp)

#### Row 4: PowerShell script

- **Use Generative AI Assist for script creation:** `False`  
- **Expected time of script execution in seconds:** `1800`  
- **Continue on Failure:** `False`  
- **Run As:** `System`  
- **Operating System:** `Windows`  
- **PowerShell Script Editor:**

[PowerShell Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/deploy-connectsecure/script.ps1)

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-13.webp)

#### Row 5: Bash script

- **Use Generative AI Assist for script creation:** `False`  
- **Expected time of script execution in seconds:** `1800`  
- **Continue on Failure:** `False`  
- **Run As:** `System`  
- **Operating System:** `MacOS`  
- **Bash Script Editor:**

[Bash Script](https://github.com/ProVal-Tech/cw-rmm/blob/main/tasks/deploy-connectsecure/script.sh)

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-14.webp)

### Row 6: Logic: If/Else

- **Output Contains** `An error occurred`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-15.webp)

### Row 6.1: Script Exit

- **Script Exit:** `ConnectSecure installation failed. Refer to the logs: %output%`  
- **Continue on Failure:** `False`  
- **Operating System:** `Windows`, `MacOS`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-16.webp)

#### Row 7: Script Log

- **Script Log Message:** `ConnectSecure installation succeeded. Refer to the logs: %output%`  
- **Continue on Failure:** `False`  
- **Operating System:** `Windows`, `MacOS`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-17.webp)

## Completed Script

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-18.webp)
## Output

- Script Log

## Schedule Task

### Task Details

- **Name:** `Deploy ConnectSecure Agent [Windows, Mac]`  
- **Description:** `Installs the ConnectSecure v4 Vulnerability Scan Agent on Windows machines that are opted in for ConnectSecure deployment and do not have the agent installed.`  
- **Category:** `Application`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-21.webp)

### Schedule

- **Schedule Type:** `Schedule`  
- **Timezone:** `Local Machine Time`  
- **Start:** `<Current Date>`  
- **Trigger:** `Time` `At` `<Current Time>`  
- **Recurrence:** `Every 4 hours`  
- **Execute at next agent check-in:** `True`  
- **Stop After:** `15`  
- **Unit:** `Hour(s)`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-22.webp)

### Targeted Resource

**Device Group:** `ConnectSecure Deployment`

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-20.webp)

### Completed Scheduled Task

![Image](../../../static/img/docs/79b3e8ec-c325-4e12-b748-c47cef104fcc/image-19.webp)

## Run on macOS Endpoints

The scheduled task targets Windows endpoints only, because [cPVAL_ConnectSecure_Deployment](/docs/41217fff-ae20-40e1-8c35-f0dc86aa740d) has no macOS option. To install the agent on a macOS endpoint, run the task on demand:

1. Go to `ENDPOINTS` ➞ `Devices` and select the macOS endpoint.
2. Run the `Deploy ConnectSecure Agent` task against it.
3. Review the Script Log for the result.

The company of the endpoint must have the three credential fields populated. The exclusion flags are not evaluated on a manual run.

## Changelog

### 2026-12-04

- Initial version of the document