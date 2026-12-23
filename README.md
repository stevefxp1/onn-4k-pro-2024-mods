# onn 4K Pro 2024 (gen-1): root + Dolby Vision P7 FEL + lossless audio — Arc does FEL natively, no Zygisk patch

*A consolidated, firmware-matched mod guide for the **2024 ("gen-1") onn 4K Pro** (board `jarvis`, Amlogic S905X4). Everything is credited to the original module authors, with official links + checksums. The one **new** thing here: **Nuvio Arc plays Dolby Vision Profile 7 FEL through its own native path — you can skip the kushmint Zygisk patch entirely.** Full proof logs: [`evidence/arc-native-fel-proof.md`](evidence/arc-native-fel-proof.md).*

---

### What's in this repo
- **[README.md](README.md)** — this guide (unlock/root, FEL, lossless audio)
- **[CREDITS.md](CREDITS.md)** — the authors and upstream repos (please thank them)
- **[NOTICE.md](NOTICE.md)** — mirroring / licensing / attribution note
- **[`modules/`](modules/)** — the firmware-matched Magisk zips, mirrored for convenience, with [`SHA256SUMS.txt`](modules/SHA256SUMS.txt) — **prefer the upstream repos** for the authoritative, updatable copies
- **[`evidence/`](evidence/arc-native-fel-proof.md)** — before/after logs proving Arc's native FEL path

> Found this via a short Reddit post? This repo is the full write-up. Open an issue for corrections.

---

## TL;DR

The **2024** onn 4K Pro (board **jarvis**, device **SNA**, Amlogic **S905X4**, Android 14, firmware **16202347**) can do all of this today, with firmware-matched Magisk modules:

- ✅ **Unlock + root** (Magisk)
- ✅ **Dolby Vision Profile 7 FEL** (Full Enhancement Layer — the real dual-layer thing, not MEL) on a Dolby-Vision display
- ✅ **Lossless audio** — TrueHD (incl. TrueHD Atmos), DTS-HD MA, DTS:X bitstream — **but only if your audio chain supports eARC + a lossless decoder** (see Part 3)

**Big one:** most guides pair FEL with kushmint's Nuvio/Stremio/Syncler **Zygisk patch** modules. I tested with **Nuvio Arc** and confirmed (logs in [`evidence/`](evidence/arc-native-fel-proof.md)) that **Arc reaches Profile 7 FEL through its own native path to `/dev/dvfel` — the Zygisk patch is not involved and can be removed entirely.** All you need for Arc is the **dvfel kernel module** + Arc with **Dolby Vision handling = Off (native)**.

Everything here is credited to the real authors (see **[CREDITS.md](CREDITS.md)**). Download the binaries from their official repos (links below); this repo just consolidates versions, checksums, gotchas, and the Arc finding for gen-1 owners.

---

## ⚠️ Read this first (risks & reality check)

- **This is for the 2024 jarvis/SNA box ONLY.** The newer "2nd-gen" box is **jarvis2 / S905X5(M)** and uses **different** modules — kushmint's main FEL/audio modules target jarvis2 and will **no-op or abort** on this 2024 box. Don't mix them up (details in "What does NOT work on gen-1").
- **The unlock/root path is experimental.** Bootloader unlock + root carries a real brick risk. If you have two boxes, **keep one stock as a fallback.** Have your recovery backups before you start.
- **These modules are firmware-gated.** They hard-check `jarvis/SNA` + build `16202347`. If your firmware differs, they'll abort by design — match the firmware or get the matching module version.
- **After rooting, block OTA updates** (below). A firmware OTA will change the build and break the firmware-gated modules.
- I'm just a user sharing what worked on my hardware. No warranties. You own the risk.

### Confirm you have the right box (before anything)
```
adb shell getprop ro.product.board          # -> jarvis
adb shell getprop ro.product.device         # -> SNA
adb shell getprop ro.build.version.incremental   # -> 16202347
adb shell getprop ro.board.platform         # -> sc2   (Amlogic S905X4)
```
If those don't match, **stop** — this package isn't for your unit.

---

## Credits (please thank these folks, not me)

- **djnice** — the original `dvfel` kernel work
- **signde** — Fire TV FEL module groundwork
- **kushmint** — onn 4K Pro FEL + player patch modules, and the ONN4k-FEL-Players builds
- **mihir-io** — the **2024 / jarvis** ports used here (FEL module + the lossless-audio pair), firmware-gated to this exact box
- **Team CoreELEC** — underlying DV/FEL groundwork
- **openensemble** — the onn 4K Pro unlock/root tooling
- **NuvioMedia** (official Nuvio TV) and **ysosrs123** (the Nuvio **Arc** GPL-3.0 fork) — the player whose native P7 FEL path makes the Zygisk patch unnecessary

I only assembled, version-matched, and documented the Arc-native finding. All the hard engineering is theirs. See **[CREDITS.md](CREDITS.md)** for full links.

---

## Part 1 — Unlock + Root

Use **openensemble's** tool and follow **its own docs** for **your exact firmware** — don't follow a random step list, because the unlock path is firmware-specific and that's where bricks happen:

➡️ https://github.com/openensemble/onn-4k-pro-unlock-root

High level: unlock bootloader → patch boot with Magisk (30.7) on the device → permanent root → Zygisk available.

### ⚠️ Firmware matters a LOT here — read before you unlock
The whole rest of this package (FEL + audio modules) is gated to firmware **`16202347`** (`URO4.260304.092`). But the openensemble tool's **hardware-tested** unlock is on the **earlier `15051976`** build, and it explicitly labels a **fresh unlock on `16202347` as UNTESTED / experimental** (see its `docs/EXPERIMENTAL_UNLOCK.md` and `docs/RESULTS.md`). So pick your route honestly:

- **Already rooted on `15051976`?** The tool's **tested** path is a **data-preserving OTA upgrade to `16202347`** that **keeps root** — then install the modules. This is the lowest-risk way onto rooted `16202347`.
- **On stock, locked `16202347`?** You'll be using the tool's **experimental** `--experimental-16202347` wizard. The authors have **not** hardware-tested a fresh unlock on this build; it carries real brick risk and requires separate "I accept bricking" acknowledgments. *(For what it's worth: I completed this experimental fresh unlock on `16202347` successfully — one data point — but that does NOT make it safe or authors-blessed. Treat the brick warning as real.)*
- **On some other build?** Match the tool's supported firmware or wait; don't force it.

### Immediately after root: block OTA (so updates don't break the firmware-gated modules)
With root (`su`):
```
settings put global ota_disable_automatic_update 1
stop update_engine
pm disable-user --user 0 com.onn.updatenotification
# and disable the GMS system-update components, e.g.:
pm disable --user 0 com.google.android.gms/.update.SystemUpdateService
# (there are several *.update.* components — disable the set)
```

### Reset-recovery gotchas (learned the hard way)
A factory reset **keeps** root, bootloader unlock, and firmware — but it **wipes Magisk modules** (FEL + OTA block gone, `/dev/dvfel` disappears), reverts the Magisk app to the **stub** (no superuser UI, `su` just hangs), and resets OTA settings. To recover:
1. Reinstall the **full** Magisk app (it does "additional setup" + reboot).
2. Reinstall the FEL module (and re-block OTA).
3. Note: automated OTA-block tools may **refuse** after a reset because the device `android_id` changed — re-block OTA **manually** with the commands above.

---

## Part 2 — Dolby Vision Profile 7 FEL

**What you need:**
1. A **Dolby-Vision-capable TV** (FEL is display-led — on an HDR10-only TV you get nothing extra).
2. The **dvfel kernel module** (Magisk): `onn_dvfel_jarvis` v2026.12.13.2
   ➡️ https://github.com/mihir-io/Onn4KPro2024-DolbyVision-FEL (release `v2026.12.13.2-jarvis`, asset `onn-dvfel-jarvis-16202347-magisk.zip` — also mirrored in [`modules/`](modules/))
   Install in Magisk → reboot → confirm `/dev/dvfel` exists:
   ```
   adb shell su -c 'ls -l /dev/dvfel'   # -> crw-rw-rw- ... 10, 116 ...
   ```
3. A **FEL-aware player.** Two routes:

### Route A (recommended) — Nuvio **Arc**, native, no Zygisk patch
Arc has its **own** Profile 7 FEL path straight to `/dev/dvfel`. Set **Dolby Vision handling = Off (native)** in Arc and play a P7 FEL title. That's it — **no kushmint Nuvio/Stremio/Syncler patch module required.** (Tested on Arc 1.2.0-arc.9.2.)

**Get Arc:** it's a GPL-3.0 community fork of the official Nuvio TV app.
➡️ https://github.com/ysosrs123/NuvioTV-Fork (releases → `1.2.0-arc.9.2` or newer)
⚠️ **The onn 4K Pro is 32-bit — install the `armeabi-v7a` APK, not arm64:**
`app-full-armeabi-v7a-release.apk`

**How to verify FEL actually engaged** (logcat while playing a P7 FEL title):
```
dvfel: DV stream N: profile 7 FEL (... tries 0)
DV_NATIVE_P7: el=FEL elInStream=true felModule=not seen devDvfel=true
dv_mode = IPT_TUNNEL   /   dolby_status: 1
```
- `el=FEL` = Full Enhancement Layer (the good one). `tries 0` = locked on first try.
- `felModule=not seen` = Arc is **not** using the kushmint patch — it drove `/dev/dvfel` itself.
- A `MediaCodec NoSupport dvhe.07.06` line is **normal** — the HW decoder can't do P7 alone, which is exactly what hands off to the dvfel path. Not an error.

I proved the patch is unneeded by **disabling and then deleting** the kushmint Nuvio patch, rebooting, and replaying — FEL fired identically with only `onn_dvfel_jarvis` present. (Full before/after logs: [`evidence/arc-native-fel-proof.md`](evidence/arc-native-fel-proof.md).)

### Route B — other players (VLC FEL / Kodi FEL / patch modules)
If you don't use Arc, kushmint's **ONN4k-FEL-Players** (VLC FEL / Kodi FEL) and the **Nuvio/Stremio/Syncler Zygisk patch modules** play P7 FEL in those apps' built-in players. They need Zygisk + the same `onn_dvfel` kernel module.
- https://github.com/kushmint/ONN4k-NuvioPatchModule
- https://github.com/kushmint/ONN4k-StremioPatchModule
- https://github.com/kushmint/ONN4k-SynclerPatchModule
> Heads-up: some of kushmint's repos describe the "2nd gen" (jarvis2) box; use the **dvfel kernel module from mihir-io** (above) for the 2024 jarvis box, and treat the patch modules as the userspace player hook on top of it. Verify on your own hardware.

**Note on sources:** Profile 7 FEL exists on **UHD Blu-ray discs**, not typical streaming. Use your own legally-obtained content.

---

## Part 3 — Lossless audio (TrueHD / DTS-HD MA / DTS:X)

**The 2024 box CAN do this** — via **mihir-io's** two modules, firmware-gated to `jarvis/SNA` build `16202347` (both mirrored in [`modules/`](modules/)):

- **TrueHD + DTS-HD MA enabler** v2.6.0 — patches the Jarvis audio HAL to add raw TrueHD/DTS-HD MA to native Auto
  ➡️ https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler (release v2.6.0)
- **Stock Passthrough Menu** v1.0.6 — exposes the hidden Amlogic Manual/sticky passthrough UI (needs a one-time ADB grant)
  ➡️ https://github.com/mihir-io/Onn4K-AudioBypass (release v1.0.6)

### ⚠️ The catch — you need eARC + a lossless decoder
**Plain HDMI-ARC cannot carry TrueHD / DTS-HD MA / DTS:X.** If your chain is TV-ARC-only, a lossless track gets re-encoded to lossy Dolby Digital or downmixed to 2.0 PCM — **zero audible gain**, and TrueHD-borne Atmos height is lost when decoded to PCM. (Lossy **DD+ Atmos** from streaming already passes over plain ARC, so you're not missing Atmos *height* on normal streams — only the **lossless** formats.)

**Install these only if you have BOTH:**
1. An **eARC** display (2019+ TV with HDMI-eARC), **and**
2. A **lossless-decoding** endpoint on eARC (an AVR or a real, non-virtualized Atmos soundbar).

### Install outline (when eARC-ready)
> These patch the **vendor audio HAL** — more invasive than the FEL module. Back up first, ADB attached.
1. Re-confirm firmware is still `16202347` (OTA could change it and break the gate).
2. Install the **TrueHD/DTS-HD MA enabler v2.6.0** → reboot.
3. Install the **Stock Passthrough Menu v1.0.6** → complete its **one-time ADB grant** → reboot.
4. Set **Passthrough = Auto** in the exposed Amlogic audio settings.
5. Verify your AVR/soundbar reports **TrueHD / DTS-HD MA / Atmos** on a lossless title.
6. Reversible: each module ships an `uninstall.sh` (remove via Magisk) to return to stock.

---

## What does NOT work on gen-1 (so you don't waste time)

- ❌ **kushmint `ONN4k-Dolby-Vision-FEL`** (and kushmint's main **lossless-audio** module) — these target the **2nd-gen jarvis2 / S905X5(M)** box. They're SHA/fingerprint-gated and will **abort or silently no-op** on the 2024 jarvis box. Use **mihir-io's** jarvis ports instead (this package).
- ❌ Expecting lossless audio to improve anything over **plain ARC** — it won't (Part 3).
- ❌ HDR10-only TV for FEL — FEL is display-led; you need a DV panel.

---

## Checksums (verify your downloads)

```
8559957e9abac0e78bdd8f5b2d67e36bdc7a9b5aa7fab69c669df501e6be75dc  onn-dvfel-jarvis-16202347-magisk.zip   (FEL kernel module, v2026.12.13.2)
cf4be5d5b842a9efeb0fc489823960274c9a24812494abced6015459bedab9df  onn-truehd-dtshd-v2.6.0.zip            (TrueHD/DTS-HD MA enabler)
bfc4e16b41310b8512585982d55371143971362bbb44cf1c8316663830ada4a4  onn-stock-passthrough-v1.0.6.zip      (passthrough menu)
```
These match the official mihir-io releases as of the versions listed, and the copies mirrored in [`modules/`](modules/). Always prefer downloading from the official repos above so you get updates and can verify against the authors' own checksums.

---

*Shared to help other 2024 onn 4K Pro owners. Corrections welcome — open an issue or PR, especially module authors. If anything here is wrong for your unit, trust your own `getprop` output and the authors' repos over this summary.*
