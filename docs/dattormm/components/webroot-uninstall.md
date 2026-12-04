---
id: '016684eb-2299-4a9b-8821-70a98cc9cb87'
slug: /016684eb-2299-4a9b-8821-70a98cc9cb87
title: 'Webroot Uninstall'
title_meta: 'Webroot Uninstall'
keywords: ['webroot', 'uninstall', 'endpoint']
description: 'This script uninstall Webroot Secure Anywhere from Windows machines.'
tags: ['security', 'software', 'uninstallation', 'windows']
draft: False
unlisted: false
last_update:
  date: 2026-12-04
---

## Overview
This script uninstalls Webroot Secure Anywhere from Windows machines.

## Implementation  

1. Download the component [Webroot Uninstall](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/webroot-uninstall.cpt) from the attachments.

2. After downloading the attached file, click on the `Import` button

3. Select the component just downloaded and add it to the Datto RMM interface.  
![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  


## Sample Run

To execute the `component` over a specific machine, follow these steps:  

1. Select the machine you want to run the `component` on from the Datto RMM.  

2. Click on the `Quick Job` button.  
![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template2.webp)  

3. Search the component `Webroot Uninstall` and click on `Select`
 ![Image 3](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template3.webp)

4. Click `Run` to initiate the component
    ![Image 1](../../../static/img/docs/016684eb-2299-4a9b-8821-70a98cc9cb87/image1.webp)  


## Output
- stdOut  
- stdError  

## Attachments
[Webroot Uninstall](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/webroot-uninstall.cpt)

## Changelog  

### 2026-12-04  

- Signed the component 

### 2025-12-01

- Initial version of the document
