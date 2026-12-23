# E Printer (StoreAgent) – Windows Releases

Public download page for **E Printer**, the Windows store agent that captures product and price updates from a store's POS system and syncs them to AirBS ERP / ESL.

This repository contains **only release builds** (no source code).

## Download

Get the latest version from the [Releases page](https://github.com/kathitgandhi/e-printer-releases/releases/latest), or use the direct links for v1.1.0:

| Build | File | When to use |
|---|---|---|
| Portable (recommended for testing) | [StoreAgent-Windows-Portable-v1.1.0.zip](https://github.com/kathitgandhi/e-printer-releases/releases/download/v1.1.0/StoreAgent-Windows-Portable-v1.1.0.zip) | No installation needed. Self-contained, no .NET 8 install required. Unzip and run `ui\StoreAgent.Configuration.UI.exe`. |
| Installer | [StoreAgentSetup-v1.1.0.msi](https://github.com/kathitgandhi/e-printer-releases/releases/download/v1.1.0/StoreAgentSetup-v1.1.0.msi) | Full install with Windows Service and Start Menu shortcut. |

Windows 10 / 11 (x64).

## Quick setup

1. Open the E Printer setup app (`StoreAgent.Configuration.UI.exe`).
2. **Add Store** – enter the store details.
3. Click **Scan for POS Sources** – E Printer looks for POS apps/APIs (for example Air Max POS), installed Windows printers, network printers, local/LAN databases and export folders.
4. Click **Enable** on the source you want to use (or configure Network printer, Watch folder, POS Database or POS API manually).
5. Click **Test & Save**.
6. Check the **Status** tab – captured products appear as **Capturing** and then **Synced**.

## No GitHub sign-in required

Downloads from this repository are public and do not require a GitHub account.
