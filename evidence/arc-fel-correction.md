# Correction — Nuvio Arc does NOT render Profile 7 FEL on the 2024 onn 4K Pro

**Short version:** an earlier version of this repo claimed Nuvio **Arc** plays Dolby Vision **Profile 7 FEL** natively (so you could skip the patch modules). **That claim was wrong.** Arc plays a P7 file as a Dolby Vision picture built from the **base layer + RPU**, but it does **not** composite the **Full Enhancement Layer**. My thanks to the Nuvio **Arc** developer for the correction.

Device: 2024 onn 4K Pro — board `jarvis`, device `SNA`, Amlogic S905X4, Android 14, firmware `16202347`, Magisk 30.7. FEL kernel module `onn_dvfel_jarvis` v2026.12.13.2 → `/dev/dvfel`.

---

## What I originally cited as "proof" (and why it isn't)

During playback of a P7 FEL remux in Arc (Dolby Vision handling = Off), I saw:

```
dvfel: DV stream N: profile 7 FEL (... tries 0)
DV_NATIVE_P7: el=FEL elInStream=true felModule=not seen devDvfel=true
MesonDisplayServer: "Dolby Vision Mode": current dv_mode = IPT_TUNNEL
SystemControl: [ubootenv.var.dolby_status]: value [1]
```

I read that as "FEL is engaged." It isn't. Every one of those lines is either **stream detection** or **capability**, not **rendering**:

- **`dvfel: … profile 7 FEL`** is printed by the module's **recognizer**, which identifies the DV stream type for **any** player, whether or not the FEL layer is ever used. When a player *actually feeds* the enhancement layer, that same line ends with **`, FEL session`**. Mine had **no such suffix**.
- **`el=FEL` / `elInStream=true`** mean the enhancement layer was **found in the file**, not that it was decoded and composited.
- **`devDvfel=true`** only means the `/dev/dvfel` **node exists**. Arc **never opens it**. With DV handling = Off, Arc hands the file to the box unchanged → base-layer DV.
- **`dv_mode=IPT_TUNNEL` / `dolby_status=1`** just mean the display switched into Dolby Vision. A P7 played **without** its FEL (base layer + RPU, i.e. MEL-equivalent output) lights these up **identically**. So "the TV says Dolby Vision" proves nothing about FEL.

In other words, all my evidence was equally consistent with "FEL composited" and "FEL discarded, base layer shown" — and the developer who wrote the `DV_NATIVE_P7` logging confirms it's the latter on the onn.

## What the box itself shows

The `onn_dvfel_jarvis` module exposes these controls under `/sys/class/dvfel/`:

```
debug  dvstream  open_driver_fixed  seek_wait_ms  startup_wait_ms  wait_el  wait_seek_only  wait_timeout_ms
```

`dvstream` (recognition) is **separate** from the actual feed path, and there's an explicit **`wait_el`** (wait-for-enhancement-layer) knob — consistent with "recognition happens for everyone; a real FEL *session* only starts when a player feeds the EL." The node is a standard char device (`10, NNN`) that is **not held open when idle**.

## How to verify FEL properly (the right way)

Don't trust the recognition/capability lines. During playback, FEL is genuinely engaged only when **both**:

1. the dvfel recognition line ends with **`, FEL session`**, and
2. the **player process holds `/dev/dvfel` open**:
   ```
   adb shell su -c 'lsof /dev/dvfel'           # or: ls -l /proc/<player-pid>/fd | grep dvfel
   ```

The module guide's **red FEL test pattern** is the on-screen check: a FEL-capable player shows a steady "THIS DEVICE CAN DECODE FEL"; a non-FEL player does not.

## Bottom line

- **FEL on gen-1 works** — but through a player that feeds `/dev/dvfel`: the **patched VLC FEL / Kodi FEL** builds or the **kushmint Nuvio/Stremio/Syncler Zygisk patch modules**, on top of the `onn_dvfel_jarvis` kernel module.
- **Nuvio Arc is not** that player. It's a good P7-capable app, but it outputs base-layer DV, not FEL.
- Rooting the box + loading the dvfel module is necessary but **not sufficient** — the player choice is what makes FEL actually render.

Thanks again to the Arc developer for the correction, and for being generous about it.
