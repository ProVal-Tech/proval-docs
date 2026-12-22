---
id: 'c2975ff8-5569-488f-b737-398e3156a182'
slug: /c2975ff8-5569-488f-b737-398e3156a182
title: 'Script Creation Guide'
title_meta: 'Script Creation Guide'
keywords: ['script', 'immybot', 'import-script']
description: 'The document provides step-by-step instructions for creating an ImmyBot script based on a ProVal document.'
tags: ['deployment']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

The document provides step-by-step instructions for creating an ImmyBot script based on a ProVal document.

## Process

### Step 1

Sign in to your ImmyBot portal.

### Step 2

Go to `Library` and select `Script Editor`.

![Image1](../../static/img/docs/c2975ff8-5569-488f-b737-398e3156a182/image1.webp)

### Step 3

Click the `New` button to begin creating a script.

![Image2](../../static/img/docs/c2975ff8-5569-488f-b737-398e3156a182/image2.webp)

### Step 4

Open the provided document URL for the script in a new browser tab.  
For example, see the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script.

### Step 5

Scroll down to the `Script Creation` section at the bottom of the document, and click the `Script Configuration` link. It opens the script file in [ProVal's ImmyBot GitHub repository](https://github.com/ProVal-Tech/immybot).

### Step 6

Return to the ImmyBot tab and configure the script:

- Enter the script name, as the title of the document.
- Set the values listed in the `Script Settings` section of the document, such as the execution context, the language and the timeout.
- Copy the content of the script file from GitHub into the script editor.
- Below is an example from the [Repair Ninja Agent](/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92) script.

![Image3](../../static/img/docs/c2975ff8-5569-488f-b737-398e3156a182/image3.webp)

### Step 7

Click `Save`. After the script is saved, ImmyBot shows its ID in the address bar. Note the ID: an automation that starts the script through the ImmyBot API, such as [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f), needs it.

![Image1](../../static/img/docs/4c41ad32-8657-4e83-bf6e-e9e5072f4a92/image1.webp)

## Changelog

### 2026-12-21

- Initial version of the document
