# Credits & upstream sources

All of the engineering here is **other people's work**. This repo only assembles version-matched copies and documents the gotchas. Please thank and follow the authors upstream. *(An earlier version claimed Arc played FEL natively — that was my error; corrected with thanks to the Arc developer. See [evidence/arc-fel-correction.md](evidence/arc-fel-correction.md).)*

## People

- **djnice** — original `dvfel` kernel work
- **signde** — Fire TV FEL module groundwork
- **kushmint** — onn 4K Pro FEL + player patch modules, and the ONN4k-FEL-Players builds
- **mihir-io** — the 2024 / `jarvis` ports used here (FEL module + the lossless-audio pair), firmware-gated to this exact box
- **Team CoreELEC** — underlying Dolby Vision / FEL groundwork
- **openensemble** — the onn 4K Pro unlock/root tooling
- **NuvioMedia** — the official Nuvio TV app
- **ysosrs123** — the Nuvio **Arc** GPL-3.0 fork (a solid P7-capable player); and thanks to the Arc developer for correcting my mistaken "native FEL" claim

## Upstream repositories

| Component | Author | Repo |
|---|---|---|
| Dolby Vision P7 FEL kernel module (2024/jarvis) | mihir-io (building on djnice / signde / kushmint / CoreELEC) | https://github.com/mihir-io/Onn4KPro2024-DolbyVision-FEL |
| TrueHD + DTS-HD MA enabler | mihir-io | https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler |
| Stock Passthrough Menu | mihir-io | https://github.com/mihir-io/Onn4K-AudioBypass |
| Unlock / root tooling | openensemble | https://github.com/openensemble/onn-4k-pro-unlock-root |
| Nuvio **Arc** player (GPL-3.0 fork) | ysosrs123 (fork of NuvioMedia/NuvioTV) | https://github.com/ysosrs123/NuvioTV-Fork |
| VLC FEL / Kodi FEL players | kushmint | ONN4k-FEL-Players (kushmint) |
| Nuvio / Stremio / Syncler FEL patch modules | kushmint | https://github.com/kushmint/ONN4k-NuvioPatchModule · ONN4k-StremioPatchModule · ONN4k-SynclerPatchModule |

See [NOTICE.md](NOTICE.md) for the mirroring / licensing / attribution terms.
