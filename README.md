# Ping Wheel (Unofficial Marrow Port)

> **Unofficial port.** This repository is a clean-room Blood port of [LukenSkyne/Minecraft-Ping-Wheel](https://github.com/LukenSkyne/Minecraft-Ping-Wheel) (`v1.13.1`, MIT) for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Luken (`LukenSkyne`), `RXJpaw`, or Mojang Studios.

> **Status: Work in progress (`BLOCKED_ON_CORE`, untagged).** The working slice is compiled, tested, and verified live on Minecraft `26.4.1`, and is waiting on 7 additive Marrow core primitives (`GAP-PW-01` through `GAP-PW-07`, zero new hook bits) before tagging `v0.0.1`. See [`PARITY.md`](PARITY.md) for the full row-by-row status.

![Ping Wheel working slice on standalone Marrow 26.4.1](docs/cover.webp)

## Features

- **Location, entity, and dropped-item pings:** Ping blocks, moving entities (tracked at the top of their bounding box with sub-tick interpolation), and dropped items (showing the item's icon).
- **Correction period, lock, and remove:** Re-pinging within the correction period replaces your own unlocked ping (missed raycasts never reset the timer). Aim at an existing ping and press the ping key to lock it (`lock.png`), or press again to remove it (`cross.png`).
- **Off-screen direction indicators:** Clamps off-screen and behind-camera pings to a configurable safe zone with `arrow.png` and the ping icon.
- **Native HUD stratum:** Draws at `HUD_PHASE_POST_HUD`, strictly behind `PauseScreen` blur and `ChatScreen`, and hides automatically on `F1`.
- **Directional audio:** Plays `pingwheel:ping` (`ping.ogg`) mapped onto a 14-block directional sphere around the listener, plus `pingwheel:lock` when locking a ping, with subtitles.
- **Channels and server-side safety:** Per-server channel overrides (`serverChannels`), strict packet validation (rejects NaN/Inf, out-of-bounds coordinates, oversized/control-byte channels, invalid UTF-8, trailing bytes, spoofed author UUIDs, and cross-dimension leaks), spectator gating, player/entity tracking toggles, and an overflow-safe per-player rate limiter.
- **Brigadier commands:**
  - Client: `/pingwheel [help | ping <x> <y> <z> | clear | config | channel [channel_name]]` (supports world, `~`, and `^` coordinates, plus world-bounds checking).
  - Server (permission level 2): `/pingwheel:server [help | default_channel [mode] | player_tracking [bool] | other_entity_tracking [bool] | allow_spectator_ping [bool] | regen_time [ms] | rate_limit [limit]]`.
- **Settings screen:** Native Minecraft dark-slate (and high-contrast) 9-slice UI via `/pingwheel config`, the `Open Settings` keybind, or Mod Menu (`has_config_screen: true`). Persists to `<gameDir>/config/pingwheel.bcfg`.
- **Localization:** Includes all 10 upstream locale files (`ar_sa`, `de_de`, `en_us`, `es_ar`, `fr_fr`, `pl_pl`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw`).

## Pending Core Gaps (Before `v0.0.1`)

- `GAP-PW-01`: Vanilla `PlayerTeam` lookup (server + client) for `AUTO`/`TEAM_ONLY` routing, `TeamColorMode`, formatted prefix/suffix, and `"Synced to Vanilla Team"` placeholder.
- `GAP-PW-02`: `Ui.player_head` for 8x8 author skin face + hat rendering in `HOLD`, `ALWAYS`, and `COMPACT` modes.
- `GAP-PW-03`: Arbitrary-angle 2D rotation in `HOOK_HUD_PHASE` (`MHP1`) for `arrow.png` and the 45-degree default diamond.
- `GAP-PW-04`: `TBL_KEYBIND` mouse-button default so `key.pingwheel.ping_location` defaults to `Mouse 5` (currently unbound by default; rebinding to `key.mouse.5` already works).
- `GAP-PW-05`: Exact per-frame camera view/projection matrices (including `bobHurt`, `bobView`, portal/nausea warp, and active FOV zoom).
- `GAP-PW-06`: `RAYCAST_VISUAL` (`ClipContext.Block.VISUAL`) for pinging through glass/panes while standing, plus raising the runtime raycast cap from `512` to `4096`.
- `GAP-PW-07`: `Ui.item_ex` in `MHP1` for item icons `>= 18x18`, 50% opacity during `correctionPeriodVisible`, and disabling inventory pop/decorations.

## Building and Testing

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-db-dir>
marrow fuse --compile . -o pingwheel.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <private-fuse-db> --release
```

## License and Attribution

Licensed under the [MIT License](LICENSE). Original Ping Wheel is by **Luken (`LukenSkyne`)**, **RXJpaw**, and contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
