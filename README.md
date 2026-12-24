# onn 4K Pro 2024 (gen-1): root + Dolby Vision P7 FEL + lossless audio

*A consolidated, firmware-matched mod guide for the **2024 ("gen-1") onn 4K Pro** (board `jarvis`, Amlogic S905X4). Everything is credited to the original module authors, with official links + checksums.*

> **⚠️ Correction (2026-12):** An earlier version of this guide claimed **Nuvio Arc plays Profile 7 FEL natively, so you could skip the patch modules.** **That was wrong**, and my thanks to the Nuvio **Arc** developer for catching it. Arc (with Dolby Vision handling = Off) plays a P7 file as a Dolby Vision picture from the **base layer + RPU**, but it does **not** render the **Full Enhancement Layer** — it never opens `/dev/dvfel`. The log lines I cited as proof were **stream-detection / capability** flags, not evidence of FEL compositing. **To actually get FEL on this box you need a FEL-aware player that feeds `/dev/dvfel` — the patched VLC FEL / Kodi FEL builds, or the kushmint patch modules.** Full write-up: [`evidence/arc-fel-correction.md`](evidence/arc-fel-correction.md).

---

### What's in this repo
- **[README.md](README.md)** — this guide (unlock/root, FEL, lossless audio)
- **[CREDITS.md](CREDITS.md)** — the authors and upstream repos (please thank them)
- **[NOTICE.md](NOTICE.md)** — mirroring / licensing / attribution note
- **[`modules/`](modules/)** — the firmware-matched Magisk zips, mirrored for convenience, with [`SHA256SUMS.txt`](modules/SHA256SUMS.txt) — **prefer the upstream repos** for the authoritative, updatable copies
- **[`evidence/`](evidence/arc-fel-correction.md)** — the Arc-FEL correction: why the earlier "native FEL" claim was wrong, and how to really verify FEL

> Found this via a short Reddit post? This repo is the full write-up. Open an issue for corrections.

---

## TL;DR

The **2024** onn 4K Pro (board **jarvis**, device **SNA**, Amlogic **S905X4**, Android 14, firmware **16202347**) can do all of this today, with firmware-matched Magisk modules:

- ✅ **Unlock + root** (Magisk)
- ✅ **Dolby Vision Profile 7 FEL** (Full Enhancement Layer — the real dual-layer thing, not MEL) on a Dolby-Vision display — **with a FEL-aware player** (see Part 2)
- ✅ **Lossless audio** — TrueHD (incl. TrueHD Atmos), DTS-HD MA, DTS:X bitstream — **but only if your audio chain supports eARC + a lossless decoder** (see Part 3)

**FEL needs a FEL-aware player.** The `dvfel` kernel module creates `/dev/dvfel`, but something has to actually **feed the enhancement layer into it.** The patched **VLC FEL** / **Kodi FEL** builds and the kushmint **Nuvio/Stremio/Syncler Zygisk patch** modules do that. **Nuvio Arc does not** — it plays P7 as a base-layer DV picture only (see the correction above). So for FEL you still need one of the patched players.

Everything here is credited to the real authors (see **[CREDITS.md](CREDITS.md)**). Download the binaries from their official repos (links below); this repo just consolidates versions, checksums, and gotchas for gen-1 owners.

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
- **kushmint** — onn 4K Pro FEL + player patch modules, and the ONN4k-FEL-Players builds (the actual FEL route)
- **mihir-io** — the **2024 / jarvis** ports used here (FEL kernel module + the lossless-audio pair), firmware-gated to this exact box
- **Team CoreELEC** — underlying DV/FEL groundwork
- **openensemble** — the onn 4K Pro unlock/root tooling
- **NuvioMedia** (official Nuvio TV) and **ysosrs123** (the Nuvio **Arc** GPL-3.0 fork) — a solid P7-capable player; and thanks to the Arc developer for correcting my mistaken "native FEL" claim

I only assembled, version-matched, and documented this for gen-1 owners. All the hard engineering is theirs — and the FEL correction is theirs too. See **[CREDITS.md](CREDITS.md)** for full links.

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
   adb shell su -c 'ls -l /dev/dvfel'   # -> crw-rw-rw- ... 10, NNN ...
   ```
   The module also creates the device on an HDR10 box — the node existing is **not** proof FEL is rendering (that was my original mistake). See verification below.
3. A **FEL-aware player that actually feeds `/dev/dvfel`.**

### Route A (the FEL route) — patched VLC FEL / Kodi FEL / patch modules
FEL only renders if the player **writes the enhancement layer to `/dev/dvfel`.** The players that do this are the **patched builds**:
- **kushmint ONN4k-FEL-Players** — VLC FEL / Kodi FEL builds with the FEL path baked in.
- **kushmint Nuvio/Stremio/Syncler Zygisk patch modules** — add the FEL path to those apps' built-in players (need Zygisk + the dvfel kernel module):
  - https://github.com/kushmint/ONN4k-NuvioPatchModule
  - https://github.com/kushmint/ONN4k-StremioPatchModule
  - https://github.com/kushmint/ONN4k-SynclerPatchModule
> Heads-up: some kushmint repos describe the "2nd-gen" (jarvis2) box; use the **dvfel kernel module from mihir-io** (above) for the 2024 jarvis box, and treat the patch builds/modules as the userspace player hook on top of it. Verify on your own hardware.

### Route B — Nuvio Arc: plays P7, but NOT FEL
Arc (Dolby Vision handling = Off) will play a Profile 7 file and your TV will show **Dolby Vision** — but from the **base layer + RPU only.** Arc does **not** open `/dev/dvfel` and does **not** composite the Full Enhancement Layer. It's a perfectly good player if you don't specifically need FEL; just don't expect the enhancement layer. (Confirmed with the Arc developer — see [`evidence/arc-fel-correction.md`](evidence/arc-fel-correction.md).)

### How to actually verify FEL (don't trust the detection lines)
Here's the trap I fell into. The kernel module prints a recognition line for **every** player, and a native-DV player logs capability flags that *look* like success. These lines look like proof but are **NOT**:
```
dvfel: DV stream N: profile 7 FEL (... tries 0)        <- recognition only; fires for ANY player
DV_NATIVE_P7: el=FEL elInStream=true devDvfel=true     <- EL *detected* in stream + node *exists*; NOT "rendered"
```
The checks that **actually** confirm FEL is engaged:
- the dvfel recognition line ends with **`, FEL session`** (a player is really feeding the EL — plain recognition has no such suffix), **and**
- the **player process holds `/dev/dvfel` open** during playback:
  ```
  adb shell su -c 'lsof /dev/dvfel'                    # or: ls -l /proc/<player-pid>/fd | grep dvfel
  ```
- the module guide's **red FEL test pattern** shows FEL decode on the TV (a steady "THIS DEVICE CAN DECODE FEL").

If `/dev/dvfel` is never opened and you never see `, FEL session`, you're watching **base-layer DV, not FEL** — regardless of how "Dolby Vision" the TV says it is.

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

- ❌ **FEL in Nuvio Arc.** Arc plays P7 as base-layer DV only; it does not render the enhancement layer. Use a patched player (Part 2, Route A).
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
