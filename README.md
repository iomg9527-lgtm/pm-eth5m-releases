# Raven Analytics | Polymarket | ETH/USD | 5Min — Official Windows x64 Releases

Official precompiled Windows 64-bit standalone releases and SHA-256 verified online self-upgrade channel for **Raven Analytics | Polymarket | ETH/USD | 5Min**.

> **Note**: Core quantitative strategy and execution engine source code are proprietary and closed-source. This repository hosts checksummed binary releases and `latest.json` update metadata only.

## Latest Release: `Ver.2.9.1` (`v2.9.1`)

- **High-Speed Direct Installer (Recommended — Asia/Tokyo Origin)**: [`pm-eth5m-bot-setup-v2.9.1.exe`](https://polymarket.ravenanaly.net/download)
- **GitHub Mirror Installer**: [`pm-eth5m-bot-setup-v2.9.1.exe`](https://github.com/iomg9527-lgtm/pm-eth5m-releases/raw/refs/tags/v2.9.1/pm-eth5m-bot-setup-v2.9.1.exe)
- **Portable ZIP Bundle**: [`pm-eth5m-bot-v2.9.1-windows-x64-portable.zip`](https://polymarket.ravenanaly.net/updates/pm-eth5m-bot-v2.9.1-windows-x64-portable.zip)
- **Standalone Executable**: [`pm-eth5m-bot.exe`](https://polymarket.ravenanaly.net/updates/pm-eth5m-bot.exe)
- **Checksums**: [`SHA256SUMS.txt`](https://polymarket.ravenanaly.net/updates/SHA256SUMS.txt)

## Active In-App Online Self-Upgrade (`v2.6.0+`)

Once installed, you never need to download `Setup.exe` again:
1. Inside the desktop client, click the top-left version badge (**`Ver.X.Y.Z · ↑ 发现新版`**) to hot-upgrade in 1~3 seconds via the Tokyo high-speed primary node (with automatic GitHub Releases failover).
2. Or from PowerShell / Windows Terminal:
   ```powershell
   pm-eth5m-bot upgrade --check
   pm-eth5m-bot upgrade
   ```
Your dedicated wallet (`%APPDATA%\PmEth5mBot\.env.wallet`), settings (`config.env`), and SQLite trade ledger (`pm_eth5m_ledger.db`) are 100% preserved across upgrades, and old `.exe.old` backups are automatically swept on next launch.