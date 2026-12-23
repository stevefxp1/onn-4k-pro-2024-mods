# modules/ — firmware-matched Magisk zips (mirrored)

These are **mihir-io's released builds**, redistributed as-is and unmodified for convenience. **Prefer the upstream repos** for the latest versions and the authors' own checksums. See [../NOTICE.md](../NOTICE.md).

**Target device (hard requirement):** board `jarvis`, device `SNA`, Amlogic **S905X4**, platform `sc2`, Android 14, firmware **`16202347`** (`URO4.260304.092`). Every module **aborts by design** if these don't match — confirm with `getprop` first (see root [README](../README.md)).

| File | Component | Version | Magisk id | Upstream release |
|---|---|---|---|---|
| `onn-dvfel-jarvis-16202347-magisk.zip` | Dolby Vision Profile 7 FEL (kernel + module) | 2026.12.13.2 | `onn_dvfel_jarvis` | [Onn4KPro2024-DolbyVision-FEL `v2026.12.13.2-jarvis`](https://github.com/mihir-io/Onn4KPro2024-DolbyVision-FEL) |
| `onn-truehd-dtshd-v2.6.0.zip` | TrueHD + DTS-HD MA enabler (audio HAL patch) | v2.6.0 | `onn-truehd-sna` | [Onn4K-TrueHD-DTS-HD-MA-enabler v2.6.0](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler) |
| `onn-stock-passthrough-v1.0.6.zip` | Stock Passthrough Menu (Amlogic passthrough UI) | v1.0.6 | `onn-stock-passthrough` | [Onn4K-AudioBypass v1.0.6](https://github.com/mihir-io/Onn4K-AudioBypass) |

## Verify before flashing
```
sha256sum -c SHA256SUMS.txt
```
Expected:
```
8559957e9abac0e78bdd8f5b2d67e36bdc7a9b5aa7fab69c669df501e6be75dc  onn-dvfel-jarvis-16202347-magisk.zip
cf4be5d5b842a9efeb0fc489823960274c9a24812494abced6015459bedab9df  onn-truehd-dtshd-v2.6.0.zip
bfc4e16b41310b8512585982d55371143971362bbb44cf1c8316663830ada4a4  onn-stock-passthrough-v1.0.6.zip
```

## Install order
1. **FEL** module → reboot → confirm `/dev/dvfel` (needed for Dolby Vision P7 FEL).
2. **Audio** pair → *only if you have eARC + a lossless-decoding AVR/soundbar* (see root README, Part 3). Install the TrueHD/DTS-HD MA enabler, then the Stock Passthrough Menu (one-time ADB grant), reboot between.

Each module is removable from within Magisk (ships an `uninstall.sh`).
