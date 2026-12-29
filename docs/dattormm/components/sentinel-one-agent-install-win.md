---
id: '650ffb25-05ea-4baa-ac48-1bd5924c355b'
slug: /650ffb25-05ea-4baa-ac48-1bd5924c355b
title: 'SentinelOne Agent Install [WIN]'
title_meta: 'SentinelOne Agent Install [WIN]'
keywords: ['sentinelone', 'datto', 'windows', 'deployment', 'agent', 'install', 'security', 'site-token']
description: 'Installs the SentinelOne agent on Windows devices through Datto RMM when it is not already installed.'
tags: ['antivirus', 'datto', 'deployment', 'installation', 'security', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-29
---

## Overview

This component installs the SentinelOne agent on Windows devices. It downloads the 32-bit or 64-bit installer to match the operating system, installs it silently with the customer's site token, and then checks that the agent is present.

Run it once on each device that needs SentinelOne. It is safe to run again: if the agent is already installed, the component makes no changes and reports success.

## Dependencies

- The SentinelOne site token for the customer, copied from the SentinelOne console and saved in the site variable `S1SiteKey` or entered in the component variable `S1SiteToken`.
- Internet access from the device to `https://cwa.connectwise.com`, where the installer is hosted.
- Support for TLS 1.2 or later on the device, which the installer download requires.

## Implementation

1. Download the component [SentinelOne Agent Install [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/sentinelone-agent-install-windows.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/650ffb25-05ea-4baa-ac48-1bd5924c355b/import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/650ffb25-05ea-4baa-ac48-1bd5924c355b/add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/650ffb25-05ea-4baa-ac48-1bd5924c355b/PVAL.webp)
5. Add the site variable `S1SiteKey` to each Datto RMM site under `Settings` > `Variables`, and enter that customer's SentinelOne site token. Save it as a masked variable.  
6. Open the imported component. Under `Variables` > `Global & Site`, select `S1SiteKey` from any one site that has it, then save the component. You only need to select it once: Datto RMM matches the variable by name, and each device receives the value from its own site. If it isn't selected, the component may not receive the site token, even when the variable is set on the site.

:::important   
For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).  
:::   

:::tip     
Leave `S1SiteToken` component variable blank when a job covers more than one customer. A token entered there is used for every device in the job, so all of them would register to one SentinelOne site.  
:::  

## Sample Run

Run the component without the component variable `S1SiteToken` to install the SentinelOne using the site variable `S1SiteKey`.  

![Image 4](../../../static/img/docs/650ffb25-05ea-4baa-ac48-1bd5924c355b/sample-run.webp)

## Datto Variables

### Component Variable

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `S1SiteToken` | `String` | Blank | The SentinelOne site token to use for this job. When it is filled in, it is used instead of the site variable. When it is blank, `S1SiteKey` is used. |

### Site Variable

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `S1SiteKey` | `String` (masked) | Blank | The customer's SentinelOne site token. Required on each site unless `S1SiteToken` is filled in. If both are blank, the component fails on any device that does not already have the agent. |

## Output

- Activity Log
- Installer log on the device:
  - `C:\ProgramData\_automation\script\SentinelOne\S1Install.log`

:::note   
The installer log can contain the site token in plain text. Remove the token before sharing the file.  
:::  

## Attachments

- [SentinelOne Agent Install [WIN]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/sentinelone-agent-install-windows.cpt)

## Changelog

### 2026-12-29

- Initial version of the document