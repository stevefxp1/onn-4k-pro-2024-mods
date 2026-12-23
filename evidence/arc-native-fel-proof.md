# Evidence — Nuvio Arc plays Profile 7 FEL natively on the 2024 onn 4K Pro (no Zygisk patch)

Device: 2024 onn 4K Pro — board `jarvis`, device `SNA`, Amlogic S905X4, Android 14, firmware `16202347`, Magisk 30.7.
Player: Nuvio **Arc** 1.2.0-arc.9.2, **Dolby Vision handling = Off (native)**.
FEL device node from Magisk module `onn_dvfel_jarvis` v2026.12.13.2 → `/dev/dvfel` (char 10,116).
Test content: a Dolby Vision **Profile 7 FEL** UHD remux (`dvhe.07.06`, 4K). Logs below are trimmed/sanitized (timestamps, PTS, host, and title metadata removed).

---

## Run 1 — kushmint Nuvio patch INSTALLED (but Arc ignores it)

```
PlayerViewModel: VIDEO_TRACK: mime=video/dolby-vision codecs=dvhe.07.06 size=3840x2160 selected=true
MediaCodecInfo: NoSupport [codec.profileLevel, dvhe.07.06, video/dolby-vision] [c2.amlogic.dolby-vision.dav1.decoder]   <-- expected: HW can't do P7 alone; triggers the dvfel path
PlayerViewModel: VIDEO_DECODER: name=c2.amlogic.dolby-vision.dav1.decoder software=false

[kernel] dvfel: DV stream 2: profile 7 FEL (tries 0)                 <-- /dev/dvfel locks onto P7 FEL, first try
PlayerViewModel: DV_NATIVE_P7: el=FEL elInStream=true felModule=not seen devDvfel=true
                                       ^el=FEL (Full EL)  ^Arc did NOT use the kushmint patch  ^Arc used /dev/dvfel itself
MesonDisplayServer: "Dolby Vision Mode": current dv_mode = IPT_TUNNEL
SystemControl: [ubootenv.var.dolby_status]: value [1]
```

`felModule=not seen` with the patch *installed* already shows Arc isn't using it. To remove all doubt:

## Run 2 — kushmint Nuvio patch DISABLED, box rebooted, then DELETED

Only the `onn_dvfel_jarvis` kernel module remained; `/dev/dvfel` still present. Replayed the same title:

```
[kernel] dvfel: SC2 (jarvis) ... loaded                              <-- only the kernel FEL module is active this boot
[kernel] dvfel: DV stream 1: profile 7 FEL (tries 0)                 <-- identical result, NO userspace patch present
PlayerViewModel: DV_NATIVE_P7: el=FEL elInStream=true felModule=not seen devDvfel=true
MesonDisplayServer: "Dolby Vision Mode": current dv_mode = IPT_TUNNEL
SystemControl: [ubootenv.var.dolby_status]: value [1]
```

## Conclusion
Arc's native Profile 7 FEL on the 2024 onn 4K Pro depends on **nothing from the kushmint Zygisk patch** — only the `/dev/dvfel` kernel module. For Arc users, the Nuvio/Stremio/Syncler patch modules can be skipped entirely. (The patch modules remain the route for FEL in VLC/Kodi/Stremio/Syncler if you don't use Arc.)

This also indicates Arc's native `DV_NATIVE_P7` path works on **jarvis / S905X4**, not only on the Ugoos AM9 Pro as sometimes assumed.
