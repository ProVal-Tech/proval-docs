---
id: 'fd2c60c7-8733-406b-83a6-abe5c4fbe20d'
slug: /fd2c60c7-8733-406b-83a6-abe5c4fbe20d
title: 'Windows Certificates - Local Machine - Audit'
title_meta: 'Windows Certificates - Local Machine - Audit'
keywords: ['certificates', 'expiry', 'audit', 'local-machine', 'personal-store', 'udf', 'datto']
description: 'Lists the certificates in the Local Machine Personal store of a Windows device and writes a short expiry summary to a Datto RMM UDF.'
tags: ['auditing', 'certificates', 'windows']
draft: false
unlisted: false
last_update:
  date: 2026-12-22
---

## Overview

Lists the certificates in the Local Machine Personal store (`Cert:\LocalMachine\My`) of a Windows device and writes a short expiry summary to a Datto RMM user-defined field (UDF). The job output shows the full details of every certificate, soonest expiry first.

Schedule it to run regularly on the devices where you want to track certificates, such as application, IIS, and Exchange servers. The UDF shows the results of the last run only. On a device with no certificates in the store, the job succeeds and the UDF shows that none were found.

- The component does not add, change, or remove any certificate.
- Only the Local Machine Personal store is read. Other stores, such as Trusted Root Certification Authorities or a user's personal store, are not included.
- Expired certificates are listed like any other. The component does not flag them, and the job does not fail because of them.

## Dependencies

- Windows PowerShell 5.1.
- A free UDF in Datto RMM. The component overwrites any value already in the selected UDF.

## Implementation

1. Download the component [Windows Certificates - Local Machine - Audit](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/windows-certificates-local-machine-audit.cpt) from the attachments.  
2. After downloading the file, click on the `Import` button in the Datto RMM interface.  
3. Select the component just downloaded and add it to the Datto RMM interface.  
  ![Image 1](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/template1.webp)  
4. After Importing the component to the Datto RMM, make sure to add the component to the `PVAL` Group always.  
    - Steps to Add the component under `PVAL` Group.  
    i. Click on `Drop Down Icon`.  
    ii. Click on `Add to Group`.  
    ![Image 2](../../../static/img/docs/cad55427-9b06-47c0-b675-6b2fb974c1c4/Image1.webp)  
    iii. Select the group as `PVAL`  
    ![Image 3](../../../static/img/docs/fd2c60c7-8733-406b-83a6-abe5c4fbe20d/image1.webp)

`Important` For detailed instructions on importing a Datto component, see [Workflow for Implementing Engineers](https://github.com/ProVal-Tech/datto-rmm#-workflow-for-implementing-engineers).

## Sample Run

![Image 4](../../../static/img/docs/fd2c60c7-8733-406b-83a6-abe5c4fbe20d/sample-run.webp)

## Examples

### Scenario 1: Device With Certificates

Run with user parameter `usrUDF = 12`.

Expected output:

- UDF 12 shows the date of the run, the total number of certificates, and the name and expiry date of each one, for example:

  ```text
  [2026-12-22] Total:3 | RDP-HOST01:2026-11-02; web.contoso.com:2027-01-10; Intune MDM Device CA:2027-09-14
  ```

- StdOut shows a summary table followed by the full details of each certificate.
- StdOut ends with `Success: Wrote the expiry summary of 3 certificate(s) to UDF 12 (Custom12).`

### Scenario 2: Device With No Certificates

Run with user parameter `usrUDF = 12` on a device with an empty Local Machine Personal store.

Expected output:

- UDF 12 shows `[2026-12-22] No Cert Found in LocalMachine\My`, with the date of the run.
- StdOut ends with `Success: No certificate found in Cert:\LocalMachine\My on <computer name>. Wrote this to UDF 12 (Custom12).`

### Scenario 3: Missing or Invalid `usrUDF`

Run with `usrUDF` left blank, or set to anything other than a whole number from 1 to 100.

Expected output:

- The job fails and no UDF is written.
- StdErr shows an error that starts with `Failure: The Datto RMM component variable usrUDF is missing or invalid`.
- The certificate summary and details are still shown in StdOut.

## Datto Variables

| Variable Name | Type | Default | Description |
| ------------- | ---- | ------- | ----------- |
| `usrUDF` | `String` | Blank | Required. Enter the UDF number to store the expiry summary of the certificates in Cert:\LocalMachine\My (e.g. 12) The job fails if this is blank. |

## Output

- UDF  
  - Holds at most 255 characters. Certificates are listed as `Name:ExpiryDate`, soonest expiry first, with dates as `yyyy-MM-dd`.
  - The name is the common name (CN) of the certificate subject. If there is no CN, the friendly name is used, and then the first 8 characters of the thumbprint.
  - Names longer than 24 characters are cut and end with `~`.
  - `+N more` at the end means that N certificates did not fit. They are still listed in StdOut.

- StdOut  
  - Summary table with the expiry date, issued to, issued by, and private key status of each certificate.
  - Details of each certificate: name, expiry and start dates, friendly name, subject, issuer, thumbprint, serial number, private key, archived, and version.
  - The value written to the UDF.

- StdErr  
  - If the component fails, the job is marked as failed and StdErr shows an error that starts with `Failure:` and the reason.

## Attachments

- [Windows Certificates - Local Machine - Audit](https://github.com/ProVal-Tech/datto-rmm/blob/main/components/windows-certificates-local-machine-audit.cpt)

## Changelog

### 2026-12-22

- Initial version of the document
