---
id: '12946fed-d74f-4977-b59d-85d5c639b56b'
slug: /12946fed-d74f-4977-b59d-85d5c639b56b
title: 'Test-InternetSpeed'
title_meta: 'Test-InternetSpeed'
keywords: ['speedtest', 'internet', 'network', 'performance', 'ookla', 'bandwidth', 'download', 'upload', 'latency']
description: 'Runs one internet speed test with the Ookla Speedtest CLI and returns the download speed, upload speed, latency, jitter, packet loss, ISP and test server.'
tags: ['networking', 'performance', 'software']
draft: false
unlisted: false
last_update:
  date: 2026-12-16
---

## Overview

Test-InternetSpeed measures the internet connection of the machine it runs on, using the official Ookla Speedtest CLI. It returns the download speed, upload speed, latency, jitter, packet loss, ISP and the server that was used. The script only reads information. It doesn't change any settings on the machine.

**Key Features:**

- **One test per run:** The script runs a single speed test each time, so each run generates the network traffic of one test only.
- **No setup needed:** The script accepts the Ookla license and GDPR terms as part of the test itself, so it works on a new machine without a separate step.
- **Ready-to-use speeds:** The result includes `downloadMbps` and `uploadMbps`, already converted to megabits per second.
- **Full test details:** The full Ookla result is returned, including the ISP, external IP address, VPN status, test server and a link to the result on speedtest.net.

## Requirements

- PowerShell version 5.0 or later.
- 64-bit Windows.
- Administrative privileges (SYSTEM context).
- Network access to **ProVal's File Server** to download the module installer ([Install-PSGalleryModule.ps1](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)).
- Network access to `www.powershellgallery.com` (queried by `Install-PSGalleryModule` to download the Strapper module).
- Network access to `install.speedtest.net` to download the Ookla Speedtest CLI.
- Outbound access to Ookla's Speedtest servers. Web filters or firewalls that block speed test traffic will stop the test from running.

## Dependencies

- [Install-PSGalleryModule](/docs/858fa597-2e08-4da4-ad6d-27ca62858547)
- Ookla Speedtest CLI version 1.2.0, which the script downloads on each run

## Payload Usage

Below is a usage example:

### Example 1

Runs one speed test and saves the result to the variable `$results`.

```powershell
$results = .\Test-InternetSpeed.ps1
Write-Information "Download: $($results.downloadMbps) Mbps"
Write-Information "Upload: $($results.uploadMbps) Mbps"
```

## What Happens When You Run the Script

1. The script installs or updates the Strapper logging module.
2. It removes any copy of the Speedtest CLI left from an earlier run, then downloads the Speedtest CLI from `install.speedtest.net`. The log shows `Downloading SpeedTest.net CLI.`. If the download fails, the script stops.
3. It extracts the download. The log shows `Expanding archive.`. If the extraction fails, the script stops.
4. It runs one speed test against a nearby Ookla server and accepts the Ookla license and GDPR terms as part of that run. The log shows `Initiating speed test.`.
5. It checks that the test returned a result with a download speed. The log shows `Speed test completed. Validating results.`. If there's no usable result, the script logs `Failed to gather speed test data.`.
6. It adds the download and upload speeds in Mbps to the result and returns it.

You'll know it worked when the log shows `Speed test completed. Validating results.` without `Failed to gather speed test data.`, and the returned result has values for `downloadMbps` and `uploadMbps`.

## Parameters

This script has no parameters.

## Good to Know

- **Each run uses real bandwidth.** The test downloads and uploads for a set amount of time, so the amount of data grows with the connection speed. In the sample output below, one test transferred about 995 MB down and 897 MB up on a connection of about 925 Mbps.
- **Running the script accepts Ookla's terms.** The script accepts the Ookla End User License Agreement, Terms of Use and Privacy Policy on your behalf each time it runs.
- **Machines that share a connection share the test.** When several machines behind the same internet connection run the script at the same time, they compete for the line. Each one reports a lower speed, and the total traffic multiplies. Run the script on one machine per location, or spread the runs out.
- **Results show the line at the time of the test.** Other traffic on the network during the test, such as backups or updates, lowers the measured speed.

:::note

Versions of the script released before 2026-12-04 ran two speed tests on every run: one to accept the license terms and one to collect the result. The current version runs one test, which halves the traffic of each run.

:::

## Troubleshooting

| Problem | Cause | Solution |
| ------- | ----- | -------- |
| `Failed to download https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-win64.zip.` | The machine can't reach `install.speedtest.net`, or a proxy or firewall blocks the download. | Allow access to `install.speedtest.net` and run the script again. |
| `Failed to extract speedtest.zip.` | The download is incomplete, or security software removed or locked the file. | Check the security software's quarantine, then run the script again. |
| `Failed to gather speed test data.` | The speed test couldn't reach an Ookla server, or a web filter or firewall blocks speed test traffic. | Allow outbound access to Ookla's Speedtest servers, then run the script again. |

## Output

Returns an object that holds the speed test result, with `downloadMbps` and `uploadMbps` added. Returns nothing if the speed test fails to run.

```
type         : result
timestamp    : 2022-01-21T20:20:28Z
ping         : @{jitter=0.66600000000000004; latency=9.2989999999999995}
download     : @{bandwidth=115530744; bytes=994952419; elapsed=8710}
upload       : @{bandwidth=116982513; bytes=897208635; elapsed=7725}
packetLoss   : 0
isp          : Name of ISP
interface    : @{internalIp=192.168.1.100; name=; macAddr=00:00:00:00:00:00; isVpn=False; externalIp=000.000.000.000}
server       : @{id=16495; host=speedtest10g.bhm.slfiber.com; port=8080; name=Uniti Fiber; location=Birmingham, AL; country=United States; ip=170.249.165.226}
result       : @{id=00000000-0000-0000-0000-000000000000; url=https://www.speedtest.net/result/c/00000000-0000-0000-0000-000000000000; persisted=True}
downloadMbps : 924.245952
uploadMbps   : 935.860104
```

Log files (next to the script):

- `.\Test-InternetSpeed-log.txt`
- `.\Test-InternetSpeed-error.txt`

## Changelog

### 2026-12-16

- Updated Strapper module installation method

### 2026-12-04

- The script now runs one speed test per run. The license and GDPR terms are accepted in the same run as the test, which halves the network traffic of each run.
- Updated the document to the current template.

### 2025-04-10

- Initial version of the document