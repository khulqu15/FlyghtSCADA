<p align="center"><img src="assets/logo.png" alt="Flyght" width="72"></p>
<h1 align="center">Flyght SCADA for Windows</h1>
<p align="center">SCADA, OEE and maintenance in one program, on your own network.<br>
<a href="https://flyghtstack.com/download"><b>Download</b></a> · <a href="https://flyghtstack.com/products/scada">SCADA</a> · <a href="https://flyghtstack.com/products/oee">OEE</a> · <a href="https://flyghtstack.com/products/cmms">CMMS</a> · <a href="README.id.md">Bahasa Indonesia</a></p>

![A production line in 3D with its values](assets/scada-line.webp)

This repository holds the **installers** of Flyght SCADA, one release for each version. It holds no source code.

> **The first test version is out: 0.1.0-alpha.1.** Get it from the [download page](https://flyghtstack.com/download) or under [Releases](../../releases). It is for testing only, and has not been tried with real controllers yet.

## What it does

| | |
|---|---|
| **SCADA** | Reads your controllers and shows every line on one screen, in 2D or 3D, with alarms and history |
| **OEE** | Availability, performance and quality for each shift, product and line, with the reasons for each stop |
| **CMMS** | Work orders, planned maintenance and spare parts |
| **IoT dashboard** | The devices of the plant in a window of its own |

It works without the internet. Interlocks and emergency stops stay in your PLC: Flyght is not a safety system.

## Which file

| File | For |
|---|---|
| `FlyghtSetup-<version>.exe` | One computer. Asks what the computer is for and installs only that |
| `flyght-desktop-<version>-win-x64.msi` | Many computers, installed by your IT without questions |
| `SHA256SUMS` | Checking that a file arrived whole |
| `SBOM.spdx.json` | Every library inside, with its version |

Needs 64-bit Windows 10 (1809) or later, and administrator rights to install.

## Alpha, beta and stable

| Channel | For |
|---|---|
| **Alpha** | Trying new things. Anything may change, and data may not carry over |
| **Beta** | Chosen plants, on a computer beside the production |
| **Stable** | Every plant |

**Do not run production on an alpha or a beta.** An installed program looks only at its own channel, and never goes to a less finished one by itself.

## Check the file

In PowerShell, in the folder of the download:

```powershell
(Get-FileHash .\FlyghtSetup-<version>.exe -Algorithm SHA256).Hash.ToLower()
Select-String FlyghtSetup .\SHA256SUMS
```

Both must show the same 64 characters. The program checks the signature of every update by itself before installing it.

Alpha versions are not signed for Windows yet, so Windows may say that the publisher is unknown. Take the files only from here or from flyghtstack.com, and check them as above.

## Help

Write to us with the [contact form](https://flyghtstack.com/contact). For a security hole, read [SECURITY.md](SECURITY.md).

© Flyght Teknologi Indonesia. All rights reserved, see [LICENSE](LICENSE.md).
