---
id: 'fa312249-8427-4a7c-bd38-c41e89a55421'
slug: /fa312249-8427-4a7c-bd38-c41e89a55421
title: 'Get - ESULicenseActivationDetection'
title_meta: 'Get - ESULicenseActivationDetection'
keywords: ['esu', 'extended-security-updates', 'windows-10', '22h2', 'license', 'activation', 'udf']
description: 'Detects whether a Windows 10 22H2 device has an active Extended Security Updates (ESU) license and saves the status to a Datto RMM user-defined field (UDF).'
tags: ['windows', 'update']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

Detects whether a Windows 10 22H2 device has an active Extended Security Updates (ESU) license and saves the status to a Datto RMM user-defined field (UDF). It reports status only and does not install or activate an ESU license.

Run it as a scheduled job, for example once a week, to keep the UDF current. On devices that are not running Windows 10 22H2, it skips the license check and saves `Not Windows 10 22H2` to the UDF.

## Dependencies

- An unused UDF to store the status, renamed to `ESU Status` in `Global Settings`. The component overwrites any existing value in that UDF. This document uses UDF 10.
- The component must run as LocalSystem so that it can write to the Datto RMM agent registry key.

## Implementation

1. Download the component [Get - ESULicenseActivationDetection](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/get-esu-license-activation-detection.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/Import.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/add-to-group.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/sample-run.webp)

## Examples

### Scenario 1: Standard Run

Run with user parameter `udfNumber = 10`.

![Scenario 1](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/scenario-1.webp)

### Scenario 2: Different UDF

Run with user parameter `udfNumber = 25`.

![Scenario 2](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/scenario-2.webp)


### Scenario 3: `udfNumber` Left Blank or Invalid

Run with `udfNumber` left blank, or set to anything other than a number from 1 to 300.

![Scenario 3](../../../static/img/docs/fa312249-8427-4a7c-bd38-c41e89a55421/scenario-3.webp)



## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `udfNumber` | `String` | | Required. Number of the UDF that stores the ESU status, from 1 to 300. Enter the number only, for example `10`. If blank or invalid, no UDF is updated and the job fails. |

## Output

- Activity Log

- UDF: one of the following values

  | Value | Meaning |
  | ----- | ------- |
  | `ESU Activated` | At least one ESU license (Year 1, 2 or 3) is active. |
  | `ESU Not Activated` | The device runs Windows 10 22H2, but no active ESU license was found. |
  | `Not Windows 10 22H2` | The device runs a different Windows version, such as Windows 11. |
  | `PowerShell Failure` | The operating system or license query failed. The job fails, and the Activity Log shows the error. |

- Script logs on the device: none. This component does not create log files.

`Note` The UDF does not show which ESU year is licensed, but the Activity Log does, for example `ESU Activated (Year 1)`. Year 1 coverage ended in October 2026, so a device showing only `Year 1` is no longer covered.

## Attachments

- [Get - ESULicenseActivationDetection](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/get-esu-license-activation-detection.cpt)

## Changelog

### 2026-12-30

- Initial version of the document