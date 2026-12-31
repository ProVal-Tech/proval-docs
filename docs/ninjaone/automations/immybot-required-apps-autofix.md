---
id: '07979387-82dc-48b9-8967-0ee115d57012'
slug: /07979387-82dc-48b9-8967-0ee115d57012
title: 'ImmyBot Required Apps - Autofix'
title_meta: 'ImmyBot Required Apps - Autofix'
keywords: ['immybot', 'required-apps', 'autofix', 'remediation', 'software-deployment', 'immybot-api', 'uninstall-deployment']
description: 'Installs the required apps missing on a Windows device by running their ImmyBot deployments through the ImmyBot API, checks that they are installed and records the outcome.'
tags: ['windows', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-30
---

## Overview

This automation installs the missing apps for the [ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4) solution. The [ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4) and [ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93) compound conditions run it when [ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842) has written missing apps to [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3). It signs in to the ImmyBot API with the credentials in the four ImmyBot credential fields and finds the device among the ImmyBot computers. Then, for each missing app, it:

1. Looks up the ImmyBot software or task named in the rule in the ImmyBot library, and checks that it has a deployment that installs it and can apply to the device: one that targets the device, its tenant, a parent tenant or every tenant.
2. Starts an ImmyBot session that runs only that item on the device, with the install deployment that applies to it, and waits up to 30 minutes for the result.
3. Checks that the app is installed, or that its Windows service exists when the rule ends with `=> Svc`.
4. Records `Success` or `Failed` with the time in [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b).

:::note  
The compound conditions run this automation, so you don't need to run it yourself. It takes no script variables. Apps install one after another, reboots are suppressed, and full ImmyBot maintenance never runs. The activity output gives the reason for every failure.  
:::

## Requirements

- Windows 10, Windows 11, or Windows Server 2012 R2 or later
- Run As: `System`
- PowerShell 5.1
- The ImmyBot agent on the device
- HTTPS access to `login.microsoftonline.com` and to the ImmyBot instance
- A Microsoft Entra ID app registration added to ImmyBot as an admin user, with its credentials in [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d), [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a), [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) and [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)

## Sample Run

![Image1](../../../static/img/docs/07979387-82dc-48b9-8967-0ee115d57012/image1.webp)

## Scenarios

- **App installed:** ImmyBot reports success, and the device has a program matching the app name, or a service matching the service name. The app is recorded as `Success`.
- **No applicable deployment:** ImmyBot has no software or task with that name and a deployment, its deployments only target other tenants or devices, or the session ends without running it. The app is recorded as `Failed` with the reason `No applicable deployment`.
- **No install deployment:** the only deployments that apply to the device uninstall or ignore the app, only update it, or exclude the device, or one of these wins over the install deployment. Nothing runs, and the app is recorded as `Failed` with the reason `No install deployment`. The activity output names the deployment.
- **ImmyBot picks another deployment:** only ImmyBot knows whether a deployment that targets a tag, filter script, group or person applies. If it runs one that doesn't install the app, the app is recorded as `Failed` with the same reason.
- **Install failed in ImmyBot:** ImmyBot reports that the item failed. The app is recorded as `Failed`, and the activity output shows ImmyBot's reason.
- **Installed but not found:** ImmyBot reports success, but no installed program or service matches the name in the rule. The app is recorded as `Failed`, and the activity output asks you to check that name.
- **Device not in ImmyBot:** no ImmyBot computer has the device's name or serial number, or several do. Every missing app is recorded as `Failed`.
- **Another ImmyBot session running:** the automation waits for it to finish, then starts its own.
- **Apps sharing an ImmyBot name:** the item runs once, and each app is checked on its own.
- **Session longer than 30 minutes:** the app is recorded as `Failed` with a timeout. If ImmyBot still installs it, the next detection marks it `Resolved`.

## Custom Fields

| Custom Field | Scope | Type | Description |
| ------------ | ----- | ---- | ----------- |
| [cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d) | System | Secure | Read at runtime for the Entra ID tenant. |
| [cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a) | System | Secure | Read at runtime for the app registration. |
| [cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07) | System | Secure | Read at runtime for the app registration. |
| [cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20) | System | Secure | Read at runtime for the ImmyBot instance. |
| [cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3) | Device | Multi-line | Read for the apps to install. |
| [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) | Device | Multi-line | Updated with the outcome of each app. |

:::note  
Every field needs its **Automation** permission set to **Read Only** or **Read/Write**, and [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b) needs **Read/Write**.  
:::

## Dependencies

* [Custom Field: cPVAL ImmyBot Azure Domain](/docs/1f6fbefd-eefb-4ae9-8113-0cb1a2d55c9d)
* [Custom Field: cPVAL ImmyBot Client ID](/docs/6d6e9a7e-a0b2-4193-a82d-ba1d05233c7a)
* [Custom Field: cPVAL ImmyBot Client Secret](/docs/0725caf9-f327-41a0-82cd-8f0eca37fe07)
* [Custom Field: cPVAL ImmyBot Instance](/docs/05c3e728-fb98-42ad-882f-b760ac555e20)
* [Custom Field: cPVAL ImmyBot Missing Apps](/docs/f8aef85d-ddc9-43a0-9c76-44b32b46caa3)
* [Custom Field: cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
* [Automation: ImmyBot Required Apps - Detection](/docs/efccbfc0-b870-4323-883a-a85894590842)
* [Compound Condition: ImmyBot Required Apps - Autofix [Windows Servers]](/docs/a96cb819-c09a-4bad-8fc6-a00ce58af6a4)
* [Compound Condition: ImmyBot Required Apps - Autofix [Windows Workstations]](/docs/1066f20b-b049-4bc9-9e07-f4eedad08c93)
* [Solution: ImmyBot Required Apps - NinjaOne](/docs/415d205d-a94d-466d-b6f5-9465329aa9a4)

## Automation Setup/Import

[Automation Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/scripts/immybot-required-apps-autofix.ps1)

## Output

- Activity Details
- Custom Field: [cPVAL ImmyBot Remediation Result](/docs/7182229d-abb6-4e49-9d5b-6ba5e8c2ad6b)
- One ImmyBot maintenance session for each missing app

## Changelog

### 2026-12-30

- Limited installs to deployments that install the app. Otherwise, the app is recorded as `Failed` with the reason `No install deployment`.
- Added a check of the Windows service after the install, for rules that end with `=> Svc`.
- When several ImmyBot items share a name, the first one with an install deployment is now used.
- Fixed deployments not being found in some ImmyBot instances, which recorded apps as `Failed` with the reason `No applicable deployment`.

### 2026-12-01

- Initial version of the document
