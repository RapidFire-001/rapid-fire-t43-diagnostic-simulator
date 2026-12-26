# Rapid Fire T43 Diagnostic Simulator

**Version 1.0.0 update** — Hybrid / Cross-OS now lets you search all 25 T43 reference profiles. Auto remains the default. The redesigned eight-page owner guide covers profile selection, pressure commands and replay.

[Download the Windows installer](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator/releases/download/v1.0.0/Rapid-Fire-T43-Diagnostic-Simulator-1.0.0-x64.msi) · [Portable ZIP](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator/releases/download/v1.0.0/Rapid-Fire-T43-Diagnostic-Simulator-1.0.0-portable-x64.zip) · [Owner guide](Owner-Guide.pdf) · [File checksums](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator/releases/download/v1.0.0/SHA256SUMS.txt)

[Application licence](LICENSE.txt) · Free for **personal, private, non-commercial use only**. Business use requires separate written permission from Rapid Fire. Third-party licences and your rights in your own files remain unchanged.

Both the installer and the portable ZIP include LICENSE.txt in the application folder.

**Checksum note:** The Windows 1.0.0 downloads were refreshed after the tag was created. Use the SHA-256 manifest attached to the release, not the checksum file in the original tagged source snapshot. If the downloaded file does not match the release-attached manifest, stop and leave it blocked.

> **Microsoft Edge download notice**  
> Version 1.0.0 is unsigned. Edge or Windows SmartScreen may flag a new download because it has little download history. A reputation warning alone does not mean a virus was detected. Microsoft Defender found no threats when the release downloads and extracted app were scanned before publication. No scan can guarantee safety.  
>  
> Download only from [this project's releases](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator/releases), compare the SHA-256 checksum and scan the file locally. If your security software reports malware or the checksum differs, stop and leave the file blocked. [Report the filename, version and exact alert](https://github.com/RapidFire-001/rapid-fire-t43-diagnostic-simulator/issues) without personal information. [Microsoft explains SmartScreen reputation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

![Rapid Fire T43 dashboard displaying a simulated drive](dashboard.png)

## Get started

Get the Windows x64 installer or the portable ZIP from **Releases**. The installer adds the app and the owner guide to your Start menu. Leave **Create a desktop shortcut** ticked to add a desktop icon, or clear it for Start menu only. For the portable edition, extract the complete folder before opening the application. The release is unsigned.

Select **Example** to play the built-in simulated drive without an adapter. Choose **Shift quality**, open **Marks** and jump to the marker at 6.4 seconds to see the gear, ratio and torque at that point. Open **Help** for the [illustrated owner guide](Owner-Guide.pdf).

## Connect to a T43

While parked, connect a powered **OBDX Pro GT** over USB, Bluetooth Classic or Wi-Fi. Close any other application using the adapter. Choose **Check GT** on a direct connection, then **Connect**. An optional x64 OBDX Pro J2534 driver route is also available.

The app selects from 25 T43 software profiles. A controller must return a recognised ID to start recording. Available channels vary by software. A pressure command represents a target, and unavailable readings are left blank.

## Choose a reference profile

With the vehicle parked, choose **Hybrid / Cross-OS** under **Diagnostic profile**. **Read OS** checks the controller ID without starting a recording. Select a **Reference OS** only if you know which layout to use. The app keeps both IDs in new manual logs and shows them in replay. Expand **channels with data** to see which readings were available. A response count alone cannot establish compatibility.

The reference changes which channels the app requests for this session. Fifteen profiles include **Line pressure target** and ten leave it out. All profiles share the same selector and gear decoding. If you are unsure, stay on **Auto**. A recognised controller ID is required for both modes.

[View the searchable profile panel](profiles.png) · [Read the profile instructions on page 3](Owner-Guide.pdf#page=3)

## Read the selector

Compare **Selector** with the vehicle display while parked. A TCM gear code of 1 can appear in Park or Neutral. The source line shows which readings agree. **CAN estimate only** means the primary broadcast was stable while both diagnostic values were absent. Conflicting, changing or unrecognised signals show **Unknown**. Some manual ranges may appear as Drive. J2534 uses diagnostic replies only. Always use the vehicle display to confirm the range.

Earlier logs, the built-in example and the offline simulator show **Not recorded** for selector position. Use the updated dashboard to reopen new CSVs. The speed slider changes playback only.

If the selector reading is missing or unexpected, compare it with the vehicle display while parked. Check the source line and **Gaps**. If the discrepancy persists, end the session and contact support. Keep your log private.

## Review a drive

- **Transmission** shows gear, vehicle and shaft speeds, converter slip and fluid temperature.
- **Solenoids** displays six pressure commands together. Use **S0 line PCS command** to review changes in the line solenoid command. The separate line-pressure target is an estimate with provisional scaling. Neither reading measures actual hydraulic pressure.
- **Shift quality** aligns gear, ratio, torque, pedal position, line pressure target and shift time.

Recording starts automatically. **Mark** saves a moment in the drive. **End live session** closes the log and releases the adapter. Choose **Drives folder** to locate the CSV or **Open drive** to replay it. Set up before driving and review the data while parked.

![Shift quality replay at a saved marker](replay.png)

## Offline simulator

For a fresh offline simulation, choose **Simulated car** and select your own complete 2 MiB T43 image for the OS shown in the file picker. Firmware is not included. Live logging and the built-in example do not require a firmware file.

## Using the app alongside TunerPro

Save a baseline drive before making a change. End the live session before using a separate flashing tool. Once that tool releases the adapter, start a second drive and compare the same shift under similar conditions. This application only reads diagnostic data. It does not write calibrations, flash controllers, clear codes or operate solenoids.

## Windows requirements

Use 64-bit Windows 10 or 11 with [Microsoft .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) or later and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). [View the connection window](connect.png). The optional J2534 connection uses the x64 driver from [OBDX Pro Manager](https://obdxpro.com/downloads/).

## Updating an existing installation

Already on 1.0.0? Close the app and run the updated MSI under the same Windows account, or extract the new portable ZIP into a fresh folder. The version stays at 1.0.0. Choose **Hybrid / Cross-OS** and look for **Read OS** to identify this build. Your saved drives are separate from the application folder.

## Copyright and support

Select **Copyright & support** in the connection window or the copyright line at the bottom of the dashboard to view the [in-app panel](copyright.png). The panel includes the version, contact details and a shortcut to the owner guide.

For help, email [Rapid Fire Software Support](mailto:support@rapidfiresoftware.net) with the connection type and any error message. Please omit personal information.

Copyright © 2026 Rapid Fire. All rights reserved. Third-party names belong to their respective owners. Third-party software retains its own licences, supplied in the Licenses folder.
