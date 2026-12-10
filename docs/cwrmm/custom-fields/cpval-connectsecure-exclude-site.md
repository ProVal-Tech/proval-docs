---
id: 'd3011b27-4a78-4aab-a4ff-e1b7d66baca7'
slug: /d3011b27-4a78-4aab-a4ff-e1b7d66baca7
title: 'cPVAL_ConnectSecure_Exclude_Site'
title_meta: 'cPVAL_ConnectSecure_Exclude_Site'
keywords: ['cybercns', 'connectsecure', 'vulnerability', 'deployment', 'custom-fields']
description: 'Flag this to exclude all endpoints of the site from automatic ConnectSecure agent deployment.'
tags: ['vulnerability', 'security', 'deployment', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-04
---

## Summary

Flag this to exclude all endpoints of the site from automatic ConnectSecure agent deployment.

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
| ---- | ----------- | ----- | ---- | --------- | ------------- | -------- |
| cPVAL_ConnectSecure_Exclude_Site | Flag this to exclude all endpoints of the site from automatic ConnectSecure agent deployment. | Site | Flag | Flag this to exclude all endpoints of the site from automatic ConnectSecure agent deployment. | `False` | `Yes` |

Keep the default value at `False`. The [ConnectSecure Agent Deployment [Windows]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd) group includes only machines whose site has this field set to `False`, and leaves out every endpoint of a site where it is set to `True`.

## Dependencies

- [Group: ConnectSecure Agent Deployment [Windows]](/docs/dde68db3-66d9-4e58-99e9-39903ac5c0bd)
- [Solution: ConnectSecure Agent Deployment](/docs/8feca3a0-463c-431c-84b2-f0517f48e7b1)

## Completed Custom Field

![Image](../../../static/img/docs/d3011b27-4a78-4aab-a4ff-e1b7d66baca7/image.webp)

## Changelog

### 2026-12-04

- Initial version of the document
