---
id: '89850b54-5623-40b5-9980-ee58775cf81b'
slug: /89850b54-5623-40b5-9980-ee58775cf81b
title: 'EP_Autofix_RunTime'
title_meta: 'EP_Autofix_RunTime'
keywords: ['enablement-package', 'windows-11', 'upgrade', 'run-time', 'status', 'endpoint']
description: 'Endpoint-level time of the last run of the Windows 11 enablement package upgrade tasks, in yyyy-MM-dd HH:mm:ss local time. Written by the tasks.'
tags: ['upgrade', 'windows', 'custom-fields']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

Holds the local time of the endpoint when an upgrade task last ran the upgrade, for example `2026-12-04 21:05:12`. Written by the [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) and [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) tasks, together with [EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a) and [EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411).

The field changes only when a task runs the upgrade, manual runs included. Skipped runs leave it as it is. The monitors don't start another run on the endpoint until 7 days after this time, unless a restart is still pending.

## Dependencies

- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Custom Field: EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a)
- [Custom Field: EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411)
- [View: Windows 11 Enablement Package Upgrade](/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f)

## Custom Field Setup Location

**Custom Fields Path:** SETTINGS ➞ Custom Fields

## Details

| Name | Description | Level | Type | Help Text | Default Value | Editable |
|---|---|---|---|---|---|---|
| EP_Autofix_RunTime | Endpoint-level time of the last run of the Windows 11 enablement package upgrade tasks, in yyyy-MM-dd HH:mm:ss local time. Written by the tasks. | `Endpoint` | `Text Box` | Filled in by the Update Windows 11 [Enablement Package] tasks. Do not edit. |  | `Yes` |

## Implementation

Install the custom field from the `ProVal - Content` Community, selecting the **Custom Fields** repository.

![Image1](../../../static/img/docs/89850b54-5623-40b5-9980-ee58775cf81b/image1.webp)

## Changelog

### 2026-12-07

- Initial version of the document
