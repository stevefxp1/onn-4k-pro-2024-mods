# Notice — mirroring, licensing & attribution

## What this repo is
A community convenience bundle + write-up for the **2024 ("gen-1") onn 4K Pro** (`jarvis` / S905X4). It gathers the firmware-matched Magisk modules that are otherwise scattered across several repos, with checksums, attribution, and setup notes. **None of the module engineering is mine** — see [CREDITS.md](CREDITS.md).

## The mirrored binaries in `modules/`
The three `.zip` files under [`modules/`](modules/) are **mihir-io's released build artifacts, redistributed as-is and unmodified**, purely so the gen-1 set is easy to find together. Each is listed with its upstream release and SHA-256 in [`modules/README.md`](modules/README.md) and in the root [README](README.md).

- **Always prefer the upstream repos** for the authoritative, updatable copies and the authors' own checksums.
- The mirror is a point-in-time snapshot of the versions named; it will **not** track upstream updates.
- Verify every download against the published SHA-256 before flashing.

## Licensing
These are community modules and **license terms vary by repo** — several are unlicensed / community-released. Redistribution here is on a good-faith, attribution-first basis for interoperability and preservation.

**Author requests honored:** if you are an author of any bundled component and you'd prefer link-only (no mirror) or different attribution, open an issue and the binary will be removed / adjusted promptly.

## The Arc player
The Nuvio **Arc** app (GPL-3.0) is **not** mirrored here — it is **linked** to its upstream source repo ([ysosrs123/NuvioTV-Fork](https://github.com/ysosrs123/NuvioTV-Fork)) so source and binary stay together per its license.

## No warranty
Unlock, root, and HAL-patching carry real brick risk. Everything here is provided as-is, with no warranty. You own the risk.

## Content
This repo covers **device capability only** — rooting, Dolby Vision FEL, and audio passthrough. It does not provide or endorse any particular content source; use media you are entitled to use.
