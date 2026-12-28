# Changelog

All notable changes to this unofficial Marrow port of Ping Wheel are documented here.

## 2026-12-28 v0.0.2

### Highlights

- The sound of a ping keeps coming from the right direction while you turn or move. ([#6](https://github.com/MarrowMC/pingwheel/pull/6))
- The Simplified Chinese translation is complete. ([#6](https://github.com/MarrowMC/pingwheel/pull/6))
- Requires Marrow `v0.3.18` or newer.

**Full Changelog**: https://github.com/MarrowMC/pingwheel/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

Initial unofficial, clean-room Marrow port of [LukenSkyne/Minecraft-Ping-Wheel](https://github.com/LukenSkyne/Minecraft-Ping-Wheel) `v1.13.1` (`26.4.1`, `1ba955340c58264cb3bcf09934407d0fb797b5b5`, plus world-bounds guard `810e68b5361e59664d9efa6830ba1f1242c75227`, MIT) for standalone vanilla Minecraft `26.4.1`. Not made by, endorsed by, or affiliated with Luken (`LukenSkyne`), `RXJpaw`, or Mojang Studios. Requires Marrow `v0.3.9+` (post-`v0.3.8` `0a721568+`, `SDK_SCHEMA_HASH = 0x1AECB5AA9DDB141E`).

### Highlights

- **Default Mouse 5 Pings and Glass-Aware Raycasts**: Press `Mouse 5` out of the box to ping blocks, moving entities, and dropped items up to `2048` blocks away, passing through glass and fluids while standing and hitting them while crouching. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742), [#1](https://github.com/MarrowMC/pingwheel/pull/1))
- **Vanilla Teams and Player Skin Heads**: See 8x8 author skin heads (face and hat layer) in `Hold`, `Always`, and `Compact` modes, along with live scoreboard team colors, formatted prefixes and suffixes, `AUTO`/`TEAM_ONLY` routing, and the `Synced to Vanilla Team` placeholder. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- **Exact Camera Projection and Smooth Off-Screen Arrows**: Pings stay locked onto targets through hurt bob, view bob, warp, and FOV zoom, with a true 45-degree rotated diamond, continuous-angle off-screen `arrow.png` indicators, and freely scaled dropped-item icons that fade to 50% during the correction period. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- **Commands, Settings Screen, and No World-Write Permission**: Configure all options in-game with `/pingwheel config` or Mod Menu, manage server policy with `/pingwheel:server`, and run with zero `.WorldWrite` capability because server notices use `Net.send_system_message`. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742), [#1](https://github.com/MarrowMC/pingwheel/pull/1))

### Input & Raycasting

#### Improvements

- Registered `key.pingwheel.ping_location` with a default `Mouse 5` binding (`KEYTYPE_MOUSE`, SDL3 button `5`) and `key.pingwheel.open_settings` unbound by default under the `Ping Wheel` category, including the shared `key.pickItem` guard and `key.playerlist` hold check. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742), [#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Switched standing block raycasts to `RAYCAST_VISUAL` (passing through glass, panes, iron bars, and fluids) and crouching raycasts to `RAYCAST_OUTLINE | RAYCAST_HIT_FLUIDS`, with full `1024` default / `2048` max range and camera-matrix-derived `view_forward` aiming. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Added segmented entity and `ItemEntity` raycasting, sub-tick top-of-AABB tracking, correction-period sequence replacement, and crosshair lock/remove actions (`lock.png` and `cross.png`). ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742))

#### Bug fixes

- Preserved upstream `v1.13.1` fixes so only your own unlocked pings are correctable and missed raycasts never reset the correction timer or increment the ping sequence. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742), [#1](https://github.com/MarrowMC/pingwheel/pull/1))

### HUD & Rendering

#### Improvements

- Projected pings using exact per-frame `Gpu.camera_matrices()` (including `bobHurt`, `bobView`, portal/nausea warp, and active FOV zoom) in `HUD_PHASE_POST_HUD`, strictly behind `PauseScreen` blur and hidden on `F1`. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742), [#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Rendered the default `5x5` 45-degree diamond and continuous-angle off-screen `arrow.png` indicators using `Ui.push_pose` and `Ui.pop_pose`, clamped to the configurable safe zone. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Rendered dropped-item icons with `Ui.item_ex` (`UI_ITEM_FLAG_EXACT_SIZE | UI_ITEM_FLAG_NO_DECORATIONS | UI_ITEM_FLAG_NO_POP`), keeping natural item RGB while honoring 50% correction-period opacity at sizes above `16x16`. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Rendered 8x8 author skin heads (face and hat layer) via `Ui.player_head` in `Hold`, `Always`, and `Compact` modes, with `TeamColorMode` tinting, rich team-formatted names, and `strip_formatting_codes` when label team colors are disabled. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Added zero-allocation per-tick `appearance_epoch` and `data_revision` checks so custom resource-pack `pingwheel:textures/ping.png` overrides refresh after `F3+T`. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))

### Networking, Commands & Config

#### Improvements

- Wired live `WorldRead.player_team` lookups on both client and server for `AUTO` and `TEAM_ONLY` default channel routing, team colors, and the `Synced to Vanilla Team` placeholder in `SettingsScreen`. ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Replaced `WorldWrite.send_player_message` with `Net.send_system_message` and dropped `.WorldWrite` from `marrow.blood` (caps: `WorldRead`, `Render`, `Hud`, `Input`, `Assets`, `Net`, `Save`). ([#1](https://github.com/MarrowMC/pingwheel/pull/1))
- Added strict versioned `PingLocationC2s`, `UpdateChannelC2s`, and `PingLocationS2c` codecs, authoritative sender UUID binding, cross-dimension and `WorldInfo` Y-bounds validation, spectator and entity-tracking gates, disconnect cleanup, and an overflow-safe per-player `RateLimiter`. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742))
- Added Brigadier `/pingwheel` (client, including world-bounds rejection on `ping <position>`) and `/pingwheel:server` (permission level 2), the native `kit_vanilla` `SettingsScreen` (`has_config_screen: true`, persisted to `config/pingwheel.bcfg` with per-server channels and `removeRadius` alias), directional `pingwheel:ping` and `pingwheel:lock` audio with subtitles, and all 10 upstream locales. ([`f58f742`](https://github.com/MarrowMC/pingwheel/commit/f58f742))

**Full Changelog**: https://github.com/MarrowMC/pingwheel/commits/v0.0.1
