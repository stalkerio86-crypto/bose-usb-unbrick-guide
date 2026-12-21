# Bose Sport Earbuds (0x402D / revel) & Blocked Bose Devices — USB Force-Reflash Unbrick Guide

> **⚠️ IMPORTANT — READ FIRST:**
> **For Bose Sport Earbuds / QuietComfort Earbuds: do this ONLY AFTER replacing the batteries (both earbuds Varta CP1254 AND the charging case battery)!**
> Flashing with dead or degraded batteries will fail or can permanently brick the device mid-transfer.

## Guides (6 Languages)
1. 🇰🇿 [Қазақша (Kazakh)](01_GUIDE_KZ.md)
2. 🇷🇺 [Русский (Russian)](02_GUIDE_RU.md)
3. 🇬🇧 [English](03_GUIDE_EN.md)
4. 🇧🇷 [Português (Portuguese)](04_GUIDE_PT.md)
5. 🇪🇸 [Español (Spanish)](05_GUIDE_ES.md)
6. 🇨🇳 [中文 (Chinese)](06_GUIDE_ZH.md)

## Verified Manifests for Globally USB-Blocked Bose Models (`USE_CLOUD="4"` → `USE_CLOUD="0"`)

All `LENGTH` and `CRC32` values below were verified directly against the official signed binaries hosted on `downloads.bose.com`. Both **`revel` (Sport Earbuds)** and **`lando` (QuietComfort Earbuds)** had stale `LENGTH`/`CRC` values in Bose's own China XML manifest, which caused download verification errors until corrected.

| USB PID | Codename | Product | Firmware Version | Verified `LENGTH` | Verified `CRC32` | Manifest |
|---|---|---|---|---|---|---|
| `0x402D` | `revel` | Bose Sport Earbuds (`Earbuds 500`) | `2.0.7-fb87694` | `6144812` | `0x3A15D305` | [revel_index_force_208.xml](revel_index_force_208.xml) |
| `0x402F` | `lando` | Bose QuietComfort Earbuds | `2.0.7-fb87694` | `6534306` | `0x2D839DDC` | [lando_index_fixed.xml](lando_index_fixed.xml) |
| `0x4024` | `goodyear` | Bose NC 700 Headphones | `1.8.2-e0f7590` | `6025710` | `0x9F46BEC5` | [goodyear_index_fixed.xml](goodyear_index_fixed.xml) |
| `0x4039` | `duran` | Bose QuietComfort 45 | `2.0.4-32e4b0e` | `6018444` | `0xFCC05C1B` | [duran_index_fixed.xml](duran_index_fixed.xml) |
| `0x4060` | `olivia` | Bose Frames Tenor/Soprano | `2.0.5-7b57a8d` | `5071348` | `0xCA78CADE` | [olivia_index_fixed.xml](olivia_index_fixed.xml) |
| `0x4061` | `vedder` | Bose Frames Tenor/Soprano | `2.0.5-7b57a8d` | `5328420` | `0xFF2C1354` | [vedder_index_fixed.xml](vedder_index_fixed.xml) |

* Global device table backup: [lookup.xml](lookup.xml)
* Reddit discussion & proof photos: https://www.reddit.com/r/bose/comments/1yqha1d/guide_solved_how_i_fixed_bose_sport_earbuds/

> **Tip for force-reflashing the same version:** Bump `REVISION` by +0.0.1 (e.g., `2.0.7-fb87694` → `2.0.8-fb87694`) while keeping `FILENAME`, `LENGTH`, and `CRC` pointing to the official signed binary. At the very end of the ~30–35 min flash, `BoseUpdater` will show `Update failed` (`Expecting version to be 2.0.8, read 2.0.7`) — that is expected and means DFU + reboot succeeded!

## Disclaimer
No proprietary Bose firmware binaries (`.bin`) or installers (`.exe`) are hosted here. All manifests point directly to Bose's official CDN (`downloads.bose.com`). Use at your own risk.
