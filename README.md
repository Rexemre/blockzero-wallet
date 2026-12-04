# Block Zero Wallet — crypto wallet for Windows, Linux and macOS with built-in CPU mining

[![Latest release](https://img.shields.io/github/v/release/Rexemre/blockzero-core?include_prereleases&label=wallet)](https://github.com/Rexemre/blockzero-core/releases/latest)
[![Discord](https://img.shields.io/badge/chat-Discord-5865F2)](https://discord.gg/FbJzrwAU2W)

Quick reference for the **Block Zero (BLOZ)** desktop wallet: hold BLOZ at a `bz1…` address, send and receive, and **mine BLOZ with your CPU** from the *Mining* tab. The wallet is the full Bitcoin Core based node with a Qt interface, so you verify the chain yourself.

The code lives in [blockzero-core](https://github.com/Rexemre/blockzero-core); this repo holds the short user guide.

## Quick start

1. **Download** the [latest release](https://github.com/Rexemre/blockzero-core/releases/latest) and install it.
2. **Mine:** open the **Mining** tab (Alt+5) and press **Start mining**. Payouts arrive in this same wallet.

| OS | What to download |
|----|------------------|
| Windows | `blockzero-windows-x64-setup.exe` (one-click installer; the `.zip` also works, extract it first) |
| Linux | `.AppImage` (x64 or arm64) or `.tar.gz` |
| macOS (Apple Silicon) | `macos-arm64.tar.gz`, or `curl -fsSL https://raw.githubusercontent.com/Rexemre/blockzero-ops/main/scripts/mainnet/install-macos.sh \| bash` |

Full walkthrough: **[How to use the wallet](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-use-wallet.md)**. Prefer a pool miner or solo mining? See [How to mine BLOZ](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-mine.md).

## Essentials

| Topic | Tip |
|-------|-----|
| Get an address | **Receive** tab → copy `bz1q…` |
| Prune or full node | Prune suits most users and saves disk space |
| Backup | **File → Backup Wallet**, and **Settings → Encrypt Wallet**. Never share your keys or seed. |
| Smallest unit | **rex** (1 BLOZ = 100,000,000 rex) |
| Updates | **Help → Check for updates** |
| Convert to wBLOZ (BSC) | [bridge.bloz.org](https://bridge.bloz.org) |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| macOS "damaged" | [FAQ](https://github.com/Rexemre/blockzero-docs/blob/main/faq.md#macos-block-zero-is-damaged-and-cant-be-opened) |
| Windows DLL error | Extract the zip first, or use the installer |
| Prune / txindex error | Remove `txindex` from `bitcoin.conf` (newer builds fix it automatically) |
| 0 peers | Add `addnode=217.160.46.61:8210` to `bitcoin.conf` |

More: [troubleshooting](https://github.com/Rexemre/blockzero-docs/blob/main/how-to-use-wallet.md#9-troubleshooting).

## Links

| | |
|---|---|
| Website | https://bloz.org |
| Pool | https://pool.bloz.org |
| Explorer | https://explorer.bloz.org |
| Bridge | https://bridge.bloz.org |
| All docs | [blockzero-docs](https://github.com/Rexemre/blockzero-docs) |
| Chat | [Discord](https://discord.gg/FbJzrwAU2W) · [Telegram](https://t.me/+OQfWSKdVG8k3ZWRk) |

*Not financial advice. Keep your own backups.*
