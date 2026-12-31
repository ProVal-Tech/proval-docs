---
id: 'e7f0cd1d-36e8-4109-8d76-f3248150a0b7'
slug: /e7f0cd1d-36e8-4109-8d76-f3248150a0b7
title: 'Install BlackPoint SnapAgent'
title_meta: 'Install BlackPoint SnapAgent'
keywords: ['blackpoint', 'snapagent', 'install', 'deployment', 'agent']
description: 'Installs the BlackPoint SnapAgent on Windows devices using the BlackPoint Customer ID and Authentication Token from site or component variables.'
tags: ['installation', 'application', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-31
---

## Overview

Installs the BlackPoint SnapAgent on Windows devices and registers it to the client's BlackPoint account. The component downloads the [Install-BlackPointAgent](/docs/0cf14533-c145-4a77-8ea7-8c70476768a9) script, checks its hash and code signature, and runs it with the Customer ID and Authentication Token.

Run it once per device. The component does not check whether the agent is already installed, so the installer runs again each time the component runs.

## Dependencies

- [Install-BlackPointAgent](/docs/0cf14533-c145-4a77-8ea7-8c70476768a9)
- Windows PowerShell 5.1.
- The BlackPoint Customer ID and Authentication Token of the client.
- Internet access to:
  - `contentrepo.net`, on every run.
  - `agent-sega-production-snap.bpcyber.net`, for the BlackPoint installer.
  - The PowerShell Gallery, to install the Strapper module when it is missing.

## Implementation

1. Download the component [Install BlackPoint SnapAgent](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-blackpoint-snapagent.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/e7f0cd1d-36e8-4109-8d76-f3248150a0b7/image1.webp)
5. Set the component timeout to at least 10 minutes. Verifying the installation can take more than 5 minutes.
6. Create the [Site Variables](#site-variables) for the primary site first, then for each remaining client site as required.
7. Open the imported component. Under `Variables` > `Global & Site`, select `BPCustomerID` and `BPAuthenticationToken` from the primary site, then save the component. You only need to select them once: Datto RMM matches the variables by name, and each device receives the values from its own site. If they aren't selected, the component may not receive the values, even when the variables are set on the site.

:::important  
For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).
:::

## Site Variables

- Go to `Site` > `All Sites` > `Select the site` > `Settings` > `Variables` > `Add Variable`
- Create the below Site Variables on every client site, using the same names on each site
- Select both variables in the component, as described in step 7 of [Implementation](#implementation)

| Name | Example | Description |
| ---- | ------- | ----------- |
| BPCustomerID | `00000000-0000-0000-0000-000000000000` | The BlackPoint Customer ID of the client. The agent registers to this account. |
| BPAuthenticationToken | `abc.xyz` | The BlackPoint Authentication Token. It authorizes the installer download and the agent registration. |

## Component Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| CustomerID | String | *(Empty)* | BlackPoint Customer ID to use for this run. Leave blank to use the `BPCustomerID` site variable. |
| AuthenticationToken | String | *(Empty)* | BlackPoint Authentication Token to use for this run. Leave blank to use the `BPAuthenticationToken` site variable. |

Both values are required. Each one can come from either its component variable or its site variable. When both are set, the component variable is used.

## Sample Run

![Image 4](../../../static/img/docs/e7f0cd1d-36e8-4109-8d76-f3248150a0b7/sample-run.webp)

## Examples

### Scenario 1: Standard Deployment

Run with both component variables left blank on a site that has the `BPCustomerID` and `BPAuthenticationToken` site variables.

Expected output:

- The SnapAgent is installed and registered to the account in the site variables.
- The last line of the log in StdOut contains `Success:`.

### Scenario 2: Values Entered at Run Time

Run with `CustomerID` and `AuthenticationToken` filled in.

Expected output:

- The SnapAgent is installed and registered to the account entered for this run. The site variables are ignored.
- The last line of the log in StdOut contains `Success:`.

### Scenario 3: Missing Customer ID or Authentication Token

Run with a value missing from both the component variable and the site variable. This can also happen when the site variable is set on the site but not selected in the component under `Variables` > `Global & Site`.

Expected output:

- Nothing is installed, and the job is marked as failed.
- StdErr shows `Missing Customer ID. Customer ID is required to proceed for installation.` or `Missing Authentication Token. Authentication Token is required to proceed for installation.`

## Output

- StdOut
  - Shows the log of the latest run.
- StdErr
  - If the installation fails, the job is marked as failed and StdErr shows the reason.
- Script logs on the device:
  - `C:\ProgramData\_Automation\Script\Install-BlackpointAgent\Install-BlackpointAgent-log.txt`
  - `C:\ProgramData\_Automation\Script\Install-BlackpointAgent\Install-BlackpointAgent-error.txt` (created only when an error occurs)

## Attachments

- [Install BlackPoint SnapAgent](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/install-blackpoint-snapagent.cpt)

## Changelog

### 2026-12-31

- Added the steps to create the site variables on the primary site first and select them in the component

### 2026-12-22

- Initial version of the document
