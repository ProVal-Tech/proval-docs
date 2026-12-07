---
id: '8083c8aa-8b82-460f-8d8b-3f17e8c9190f'
slug: /8083c8aa-8b82-460f-8d8b-3f17e8c9190f
title: 'Windows 11 Enablement Package Upgrade'
title_meta: 'Windows 11 Enablement Package Upgrade'
keywords: ['enablement-package', 'windows-11', '25h2', '26h2', 'upgrade', 'view', 'devices', 'page-view']
description: 'Devices page view of the Windows 11 Enablement Package Upgrade solution. Shows each Windows 11 device with its compatibility and the time, result and source version of its last enablement package upgrade.'
tags: ['upgrade', 'windows', 'audit']
draft: false
unlisted: false
last_update:
  date: 2026-12-07
---

## Summary

This page view shows how the [Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681) solution is progressing across your Windows 11 devices. Each row shows the device's operating system and version, whether the [Windows 11 Compatibility Validation](/docs/c79a87be-f5ed-44f8-ac22-2a4bb37d3ef2) solution marks it as compatible, and the time, result and source version of its last enablement package upgrade. Sort or filter on `EP_Autofix_Result` to find the devices with a failed upgrade or a pending restart.

The `EP_Autofix_` columns are written by the [Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45) and [Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13) tasks when they run the upgrade. They stay empty on devices the solution hasn't upgraded yet.

> **Note:** Create the view once and share it with **Everyone**, so every technician can select it under **Shared Views** without creating their own.

## Details

| Field Name | Description |
| --- | --- |
| Name | The name of the device. |
| Friendly Name | The friendly name of the device. |
| Company Name | The company or client associated with the device. |
| Site Name | The site to which the device is assigned. |
| Operating System | The operating system installed on the device. |
| OS Version | The version of the operating system installed on the device. |
| Windows 11 Compatible | Whether the device meets the Windows 11 requirements: Yes, No, or NA when it hasn't been checked. The upgrade monitors only act on devices set to Yes. |
| EP_Autofix_RunTime | Time of the last enablement package upgrade run, in the device's local time (yyyy-MM-dd HH:mm:ss). |
| EP_Autofix_Result | Result of the last upgrade run: Success, Reboot Pending or Failed. |
| EP_Autofix_SourceVersion | Windows 11 version of the device at the last upgrade run, such as 24H2 or 25H2. |

## Dependencies

- [Custom Field: EP_Autofix_RunTime](/docs/89850b54-5623-40b5-9980-ee58775cf81b)
- [Custom Field: EP_Autofix_Result](/docs/975f31e2-be47-4ccf-be35-1f5654b2798a)
- [Custom Field: EP_Autofix_SourceVersion](/docs/9055dd53-4560-4eab-b601-1f587352e411)
- [Custom Field: Windows 11 Compatible](/docs/99719e54-ce8f-4b76-93f4-cc832a3b88cf)
- [Task: Update Windows 11 24H2 To 25H2 [Enablement Package]](/docs/9fcea9b8-4086-4b99-9457-568b08323c45)
- [Task: Update Windows 11 25H2 To 26H2 [Enablement Package]](/docs/be53db5e-342f-4522-ba6b-00ab96cc2f13)
- [Solution: Windows 11 Enablement Package Upgrade](/docs/9f4e5abb-f533-456c-944f-0af960278681)

## View Setup Path

- **View Path:** `ENDPOINTS` ➞ `Devices`
- **Action:** Open the view list next to the search bar (it shows `System Default` until another view is selected), then click `Create new view`.

![Image1](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image1.webp)

## View Creation

### Name and Description

- **Page View Name:** `Windows 11 Enablement Package Upgrade`
- **Make default:** `Unchecked`
- **Description:** `Windows 11 compatibility and the last enablement package upgrade of each Windows 11 device.`

### Settings

| Setting | Value |
| ------- | ----- |
| Row Density | `Compact` |
| Items Per Page | `50 items per page` |
| Sorting Default: Column | `Name` |
| Sorting Default: Sort Order | `Ascending` |
| Auto Refresh: Refresh Rate | `Not Set` |

![Image2](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image2.webp)

### Columns

The view starts with the default columns selected. Clear every selected column that isn't in the list below, then search for and select the remaining ones. Drag the selected columns into this order:

1. Name
2. Friendly Name
3. Company Name
4. Site Name
5. Device Type
6. Operating System
7. OS Version
8. Last User
9. Last Restart
10. Windows 11 Compatible
11. EP_Autofix_RunTime
12. EP_Autofix_Result
13. EP_Autofix_SourceVersion

![Image3](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image3.webp)

### Conditions

Click `Add filter` and add the following condition:

| Columns | Operator | Value |
| ------- | -------- | ----- |
| Operating System | contains | `Windows 11` |

![Image4](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image4.webp)

### Shared With

- **Shared with:** `Everyone`

![Image5](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image5.webp)

Click `Save View` to save the view.

## Completed Screenshot

![Image6](../../../static/img/docs/8083c8aa-8b82-460f-8d8b-3f17e8c9190f/image6.webp)

## Changelog

### 2026-12-07

- Initial version of the document
