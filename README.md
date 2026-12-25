# Polymarket ETH 5m Quant Bot — Official Windows x64 Binary Releases

Official precompiled Windows 64-bit standalone releases and SHA-256 verified online self-upgrade channel for **Polymarket ETH 5m Quant Bot**.

> **Note**: Core quantitative strategy and execution engine source code are proprietary and closed-source. This repository hosts checksummed binary releases and `latest.json` update metadata only.

## Latest Release: `v2.6.0`

- **First-Time Installer (Recommended)**: [`pm-eth5m-bot-setup-v2.6.0.exe`](https://github.com/iomg9527-lgtm/pm-eth5m-releases/raw/refs/tags/v2.6.0/pm-eth5m-bot-setup-v2.6.0.exe)
- **Portable ZIP Bundle**: [`pm-eth5m-bot-v2.6.0-windows-x64-portable.zip`](https://github.com/iomg9527-lgtm/pm-eth5m-releases/raw/refs/tags/v2.6.0/pm-eth5m-bot-v2.6.0-windows-x64-portable.zip)
- **Standalone Executable**: [`pm-eth5m-bot.exe`](https://github.com/iomg9527-lgtm/pm-eth5m-releases/raw/refs/tags/v2.6.0/pm-eth5m-bot.exe)
- **Checksums**: [`SHA256SUMS.txt`](https://github.com/iomg9527-lgtm/pm-eth5m-releases/raw/refs/tags/v2.6.0/SHA256SUMS.txt)

## Active In-App Online Self-Upgrade (`v2.6.0+`)

Once `v2.6.0+` is installed, you never need to download `Setup.exe` again:
1. Inside the terminal console, press **`[U]`** (or wait for the `[↑vX.Y.Z 按U]` badge in the top bar) and press **`Enter`**.
2. Or from PowerShell / Windows Terminal:
   ```powershell
   pm-eth5m-bot upgrade --check
   pm-eth5m-bot upgrade
   ```
Your dedicated wallet (`%APPDATA%\PmEth5mBot\.env.wallet`), settings (`config.env`), and SQLite trade ledger (`pm_eth5m_ledger.db`) are 100% preserved across upgrades, and old `.exe.old` backups are automatically swept on next launch.