# Ping Wheel (Unofficial Marrow Port)

> **Unofficial port.** This repository is a clean-room Blood port of [LukenSkyne/Minecraft-Ping-Wheel](https://github.com/LukenSkyne/Minecraft-Ping-Wheel) (`v1.13.1`, MIT) for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Luken (`LukenSkyne`), `RXJpaw`, or Mojang Studios.

> **Status: `v0.0.1` pre-release (`59/59` parity).** Built and verified live on standalone Minecraft `26.4.1`. Requires Marrow `v0.3.9+` (post-`v0.3.8` `0a721568+`, `SDK_SCHEMA_HASH = 0x1AECB5AA9DDB141E`). See [`PARITY.md`](PARITY.md) for the full row-by-row matrix.

![Ping Wheel on standalone Marrow 26.4.1](docs/cover.webp)

## Features

- **Location, entity, and dropped-item pings:** Press **Mouse 5** (default, rebindable under `Options > Controls > Key Binds > Ping Wheel`) to ping blocks, moving entities (tracked at the top of their bounding box with sub-tick interpolation), and dropped items (rendered with `Ui.item_ex` at exact scale, preserving natural item colors, with no decorations or pop animation).
- **See-through and long-range raycasts:** Standing pings use `RAYCAST_VISUAL` to pass through glass, panes, iron bars, and fluids up to the full `1024` default / `2048` max range (runtime cap `4096`). Crouching switches to `RAYCAST_OUTLINE | RAYCAST_HIT_FLUIDS` so you can ping glass and fluid surfaces directly.
- **Exact camera projection and rotated icons:** Projects with per-frame `Gpu.camera_matrices()` (including hurt bob, view bob, portal/nausea warp, and active FOV zoom). Draws the default 45-degree rotated `5x5` diamond and continuous-angle off-screen `arrow.png` indicators clamped to a configurable safe zone, plus live `F3+T` detection for resource-pack `pingwheel:textures/ping.png` overrides.
- **Vanilla teams and player heads:** Reads live scoreboard `PlayerTeam` data for `AUTO` and `TEAM_ONLY` routing, `TeamColorMode` (`Full`, `Disabled`, `Ping Only`, `Labels Only`), formatted team prefixes/suffixes (stripped cleanly when label team color is off), and the `Synced to Vanilla Team` channel placeholder. Displays 8x8 author skin heads (face and hat layer) in `Hold`, `Always`, and `Compact` modes.
- **Correction period, lock, and remove:** Re-pinging within the correction period replaces your own unlocked ping (missed raycasts never reset the timer), optionally fading the ping, item icon, arrow, head, and labels to 50% opacity. Aim at an existing ping and press the ping key to lock it (`lock.png`), or press again to remove it (`cross.png`).
- **Native HUD stratum:** Draws at `HUD_PHASE_POST_HUD`, strictly behind `PauseScreen` blur and `ChatScreen`, and hides automatically on `F1`.
- **Directional audio:** Plays `pingwheel:ping` (`ping.ogg`) mapped onto a 14-block directional sphere around the listener, plus `pingwheel:lock` when locking a ping, with subtitles.
- **Channels and server-side safety:** Per-server channel overrides (`serverChannels`), strict packet validation (rejects NaN/Inf, out-of-bounds coordinates, oversized/control-byte channels, invalid UTF-8, trailing bytes, spoofed author UUIDs, and cross-dimension leaks), spectator gating, player/entity tracking toggles, and an overflow-safe per-player rate limiter.
- **Minimal capabilities (no `.WorldWrite`):** Declares only `[.WorldRead, .Render, .Hud, .Input, .Assets, .Net, .Save]`. Server replies and notices go through `Net.send_system_message`, so Ping Wheel never requests permission to modify blocks or the world.
- **Brigadier commands:**
  - Client: `/pingwheel [help | ping <x> <y> <z> | clear | config | channel [channel_name]]` (supports world, `~`, and `^` coordinates, plus world-bounds checking).
  - Server (permission level 2): `/pingwheel:server [help | default_channel [mode] | player_tracking [bool] | other_entity_tracking [bool] | allow_spectator_ping [bool] | regen_time [ms] | rate_limit [limit]]`.
- **Settings screen:** Native Minecraft dark-slate (and high-contrast) 9-slice UI via `/pingwheel config`, the `Open Settings` keybind (unbound by default), or Mod Menu (`has_config_screen: true`). Persists to `<gameDir>/config/pingwheel.bcfg`.
- **Localization:** Includes all 10 upstream locale files (`ar_sa`, `de_de`, `en_us`, `es_ar`, `fr_fr`, `pl_pl`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw`).

## Building and Testing

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-db-dir>
marrow fuse --compile . -o pingwheel.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <private-fuse-db> --release
marrow pack . -o out/pack --json
marrow check out/pack/pingwheel-0.0.1.marrow --sandbox
```

## License and Attribution

Licensed under the [MIT License](LICENSE). Original Ping Wheel is by **Luken (`LukenSkyne`)**, **RXJpaw**, and contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
