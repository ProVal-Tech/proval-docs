---
id: 'b6ff5c8c-2dcd-44f8-a719-f5f50400e508'
slug: /b6ff5c8c-2dcd-44f8-a719-f5f50400e508
title: 'SentinelOne Deployment [MAC]'
title_meta: 'SentinelOne Deployment [MAC]'
keywords: ['sentinelone', 'datto', 'macos', 'mac', 'deployment', 'agent', 'install', 'security', 'site-token']
description: 'Installs the SentinelOne agent on macOS devices through Datto RMM when it is not already installed.'
tags: []
draft: true
unlisted: false
last_update:
  date: 2026-12-25
---

## Overview

This component installs the SentinelOne agent on macOS devices. It downloads the installer package, installs it silently with the site token you provide, and then checks that the agent is present.

Run it once on each Mac that needs SentinelOne. It is safe to run again: if the agent is already installed, the component makes no changes and reports success.

## Dependencies

- The SentinelOne site token for the customer, copied from the SentinelOne console.
- Internet access from the device to `https://cwa.connectwise.com`, where the installer is hosted.
- Approval of the macOS permissions that SentinelOne needs, such as its system extension and Full Disk Access. These are usually approved through an MDM. The component does not set them.

## Implementation

1. Download the component [SentinelOne Deployment [MAC]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/sentinelOne-deployment-macos.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/b6ff5c8c-2dcd-44f8-a719-f5f50400e508/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

`Important` Run a separate job for each customer. Every device in a job uses the same site token, so a job that covers several customers would register all of their devices to one SentinelOne site.

## Sample Run

![Image 4](../../../static/img/docs/b6ff5c8c-2dcd-44f8-a719-f5f50400e508/sample-run.webp)

## Examples

### Scenario 1: Standard Deployment

Run with user parameter `SentinelOneKey` set to the customer's SentinelOne site token.

Expected output:

- The agent installs silently. macOS may still ask for SentinelOne's permissions if they were not approved beforehand.
- The component reports `SUCCESS - SentinelOne agent installed.`

### Scenario 2: Agent Already Installed

Run on a Mac that already has the SentinelOne agent.

Expected output:

- Nothing is downloaded or installed on the device.
- The component reports `SUCCESS - SentinelOne agent already installed.`

### Scenario 3: `SentinelOneKey` Left Blank

Run with `SentinelOneKey` blank on a Mac that does not have the agent.

Expected output:

- Nothing is downloaded or installed, and the job is marked as failed.
- The component reports `SentinelOne key is missing. Set the component variable 'SentinelOneKey'.`

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `SentinelOneKey` | `String` | Blank | Required. The SentinelOne site token that decides which SentinelOne site the device registers to. If it is blank, the component fails on any device that does not already have the agent. The token is always shown as `********` in the job output. |

## Output

- Activity Log  

- Script log on the device:
  - `/var/log/s1_deploy.log`

## Attachments

- [SentinelOne Deployment [MAC]](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/sentinelOne-deployment-macos.cpt)

## Changelog

### 2026-12-25

- Initial version of the document