---
id: 'ada4b91a-2f1d-406b-b05d-178877c9b0a6'
slug: /ada4b91a-2f1d-406b-b05d-178877c9b0a6
title: 'Get-GroupMembers'
title_meta: 'Get-GroupMembers'
keywords: ['groups', 'members', 'local', 'ad', 'azuread']
description: 'Documentation for the Get-GroupMembers command to return all groups and their members for a local system, Active Directory, or Azure Active Directory.'
tags: ['active-directory', 'security']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Description
This script can return all groups and their members for a local system, Active Directory, or Azure Active Directory.

## Requirements
An Azure Active Directory connection requires an Azure Active Directory Access Token assigned in Microsoft Graph.

## Usage
1. If you are querying Azure Active Directory and do not provide an `AadAccessToken`, an error will be returned. Otherwise, install the AzureAD module and connect to Azure Active Directory.
2. Switch the query commands based on the `-Platform` provided to get the groups and their members added to the return object.
3. If querying Azure Active Directory, close the connection.
4. Return any found items.

```powershell
.\Get-GroupMembers.ps1
```
The same as `Get-GroupMembers.ps1 -Platform Local`. This returns a system object of all local computer groups and all members of those groups.

```powershell
.\Get-GroupMembers.ps1 -Platform AD
```
This returns a system object of all Active Directory groups and all members of those groups.

```powershell
.\Get-GroupMembers.ps1 -Platform AzureAD -AadAccessToken '78943hgjfdku89zbhjksuyfb897df9hjke#@$gdfjio'
```
This returns a system object of all Azure Active Directory groups and all members of those groups.

## Parameters
| Parameter         | Alias | Required | Default | Type   | Description                                                                                      |
| ----------------- | ----- | -------- | ------- | ------ | ------------------------------------------------------------------------------------------------ |
| `Platform`        |       | False    | Local   | String | Determines the target group type (local, AD, or AzureAD)                                       |
| `AadAccessToken`  |       | False    |         | String | The Azure Active Directory Access Token from Microsoft Graph, which is required if querying Azure AD |

## Output
[System.Object] formatted as:

```
Group     /      Members
```

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2025-04-10

- Initial version of the document
