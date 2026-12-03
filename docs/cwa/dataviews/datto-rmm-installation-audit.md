---
id: '04e6acf1-f8fe-4103-befb-dc1a8ae36145'
slug: /04e6acf1-f8fe-4103-befb-dc1a8ae36145
title: 'Datto RMM Installation Audit [Script]'
title_meta: 'Datto RMM Installation Audit [Script]'
keywords: ['datto-rmm', 'datto', 'agent', 'aem-agent', 'centrastage', 'installation', 'audit', 'dataview', 'edf', 'deployment']
description: 'Displays the result of the last Install Datto RMM Agent [Windows, Mac] script run on each computer, from the computer-level Datto RMM Agent - Install Status EDF, and the computers that already had the Datto RMM agent before the script ran.'
tags: ['datto', 'audit', 'deployment', 'installation']
draft: false
unlisted: false
last_update:
  date: 2026-12-03
---

## Summary

Displays the Datto RMM agent installation state of each computer. A computer is shown when either of these is true:

- **The script has run on it.** The [Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16) script stores the result in the computer-level `Datto RMM Agent - Install Status` EDF as status and date separated by ` -- `, for example `Installed -- 2026-12-03 05:49`. The dataview splits the value into the status and date columns.
- **The agent was already installed before the script ran.** Computers whose software inventory lists `Datto RMM` or `AEM Agent`, or whose service inventory lists `CagService`, are shown with the status `Already Present - Script Not Ran` and the date `1900-01-01 00:00`. The [ProVal Production - Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de) internal monitor never detects these computers, so the script never runs on them.

When a computer has both, the result of the script is shown.

Filter the `Datto RMM Install Status` column on `Failed` or `Not Configured` to find the computers that need attention. Use the script log of the computer for the reason.

## Dependencies

- [Script: Install Datto RMM Agent [Windows, Mac]](/docs/a0b92c01-176c-462b-95ac-0b4200cc1a16)
- [Internal Monitor: ProVal Production - Install Datto RMM Agent [Windows, Mac]](/docs/b810e730-fa76-4648-a8ac-e101d1d340de)
- [Solution: Deploy Datto RMM Agent (ConnectWise Automate)](/docs/fdfd5b69-12ca-4cdf-ae68-f423257bbcc4)

## Columns

| Column | Explanation |
| ------ | ----------- |
| Client Name | The name of the client for this computer. |
| Location Name | The name of the location for this computer. |
| Computer Name | The name of the computer. |
| Operating System | The operating system of the computer. |
| LastContact | The last time the agent checked in. |
| Datto RMM Install Status | 'Installed', 'Already Installed', 'Failed', or 'Not Configured' from the last script run. 'Already Present - Script Not Ran' when the agent is in the inventory and the script has never run on the computer. |
| Datto RMM Install Date | The date and time of the last script run. '1900-01-01 00:00' when the script has never run on the computer. 'Not Detected' when the stored value has no date. |

## Changelog

### 2026-12-03

- Initial version of the document