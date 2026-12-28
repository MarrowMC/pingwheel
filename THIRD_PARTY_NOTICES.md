# Third-Party Notices

This repository is an **unofficial Marrow port** of **Ping Wheel**. It is not made by, endorsed by, or affiliated with Luken (LukenSkyne), RXJpaw, the upstream Ping Wheel contributors, or Mojang Studios.

## Upstream Project

- **Name:** Ping Wheel
- **Repository:** https://github.com/LukenSkyne/Minecraft-Ping-Wheel
- **Pinned branch / tag:** `26.4.1` / `v1.13.1-fabric-26.4.1` (also `v1.13.1-forge-26.4.1`, `v1.13.1-neoforge-26.4.1`)
- **Pinned commit SHA:** `1ba955340c58264cb3bcf09934407d0fb797b5b5`
- **Additional reference fix:** `810e68b5361e59664d9efa6830ba1f1242c75227` (world-bounds guard on `/pingwheel ping`, `command.pingwheel.ping.reject`)
- **License:** MIT (GitHub license blob SHA `a0e67c59e256f7c3923124634d93acd228cc31b9`, preserved verbatim in `LICENSE-UPSTREAM`)
- **Original author:** Luken (`LukenSkyne`)
- **Upstream contributors:** `RXJpaw` and community translators

## Imported Upstream Static Assets

All `.blood` source files in this repository are clean-room implementations written for standalone Marrow. Only the following MIT-licensed static resources were copied from `common/src/main/resources/` at commit `1ba955340c58264cb3bcf09934407d0fb797b5b5`:

- `assets/pingwheel/icon.png` (from `common/src/main/resources/icon.png`, 512x512 RGBA)
- `assets/pingwheel/sounds.json`
- `assets/pingwheel/sounds/ping.ogg` (mono 48 kHz Ogg Vorbis, 7,616 bytes)
- `assets/pingwheel/textures/arrow.png` (64x64 RGBA)
- `assets/pingwheel/textures/cross.png` (15x15 RGBA)
- `assets/pingwheel/textures/lock.png` (15x15 RGBA)
- `assets/pingwheel/textures/ping.png` (1x1 RGBA resource-pack override sentinel)
- `assets/pingwheel/lang/{ar_sa,de_de,en_us,es_ar,fr_fr,pl_pl,tr_tr,uk_ua,zh_cn,zh_tw}.json` (`en_us.json` also includes `command.pingwheel.ping.reject` from upstream commit `810e68b5361e59664d9efa6830ba1f1242c75227`; `zh_cn.json` synced from upstream commit `bb740f3be367124ccdeb625ea63964fe9f696ca9`)

## Audit Notes and Exclusions

- No nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files exist in the upstream repository.
- Upstream Gradle wrapper files, build scripts, Java sources, loader metadata, and `.github/` screenshots were excluded and never executed.
- Upstream `pingwheel` uses the `pingwheel` resource namespace (renamed from `ping-wheel` in upstream `v1.12.0`).
