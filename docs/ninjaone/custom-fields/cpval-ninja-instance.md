---
id: '8b466ae0-a5bf-4722-a543-89faf2a339c7'
slug: /8b466ae0-a5bf-4722-a543-89faf2a339c7
title: 'cPVAL Ninja Instance'
title_meta: 'cPVAL Ninja Instance'
keywords: ['ninjaone', 'ninja-api', 'instance', 'subdomain', 'client-credentials']
description: 'Stores the NinjaOne instance that Set NinjaOne Installer and Repair Offline NinjaOne Agents via ImmyBot send their NinjaOne API requests to.'
tags: ['custom-fields', 'api']
draft: false
unlisted: false
last_update:
  date: 2026-12-21
---

## Summary

Stores your NinjaOne instance: the part of its address before `.rmmservices.net`, for example `contoso` for `https://contoso.rmmservices.net`. A full address such as `contoso.rmmservices.net` or `https://contoso.rmmservices.net` works too. The `https://` prefix and a trailing slash are removed, and a name without a dot gets `.rmmservices.net` added. A value that contains a dot is used as it is, so an instance on another host can be entered by its full host name.

[Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e) and [Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f) read it at runtime and send their NinjaOne API requests, the sign-in included, to that instance. It is used together with [cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88) and [cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e). When it is empty or not a valid instance name or address, both automations stop before they change anything.

:::note  

- Set it at the system level. Every device that runs the automations uses it.
- Automations read it, so its **Automation** permission must be **Read Only**. It is not used through the API.

:::

## Details

| Label | Field Name | Example | Definition Scope | Type | Required | Default Value | Dropdown Options | Editable | Custom Field Tab |
| ----- | ---------- | ------- | ---------------- | ---- | -------- | ------------- | ---------------- | -------- | ---------------- |
| `cPVAL Ninja Instance` | `cpvalNinjaInstance` | `contoso` | `System` | `Text` | `No` | | | `Yes` | `Client_Credentials_API` |

## Dependencies

- [Custom Field: cPVAL Ninja API Client ID](/docs/32142af2-d352-4d0d-9ec3-9dae0a5fef88)
- [Custom Field: cPVAL Ninja API Client Secret](/docs/58b01634-4e1a-4793-aafd-18526ea8c80e)
- [Automation: Set NinjaOne Installer](/docs/c232c944-a67e-487e-8fc4-d988650e531e)
- [Automation: Repair Offline NinjaOne Agents via ImmyBot](/docs/a54762e0-a61c-4f8f-8558-3783cafed26f)
- [Solution: Repair Offline NinjaOne Agents via ImmyBot - NinjaOne](/docs/1e562ace-329b-4360-9e9b-cd09ebf07aa8)

## Custom Field Creation

- [Custom Field Configuration](https://github.com/ProVal-Tech/ninjarmm/blob/main/custom-fields/cpval-ninja-instance.toml)

## Sample Screenshot

![Image1](../../../static/img/docs/8b466ae0-a5bf-4722-a543-89faf2a339c7/image1.webp)

## Changelog

### 2026-12-21

- Initial version of the document
