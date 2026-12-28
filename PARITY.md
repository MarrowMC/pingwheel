# Ping Wheel Parity Manifest (`v1.13.1` -> Marrow `26.4.1`)

- **Upstream:** [LukenSkyne/Minecraft-Ping-Wheel](https://github.com/LukenSkyne/Minecraft-Ping-Wheel)
- **Pinned tag / branch:** `v1.13.1-fabric-26.4.1` / `26.4.1`
- **Pinned commit:** `1ba955340c58264cb3bcf09934407d0fb797b5b5` (plus world-bounds fix `810e68b5361e59664d9efa6830ba1f1242c75227` and `zh_cn.json` sync `bb740f3be367124ccdeb625ea63964fe9f696ca9`)
- **License:** MIT (blob `a0e67c59e256f7c3923124634d93acd228cc31b9`, preserved in `LICENSE-UPSTREAM`)
- **Upstream resource namespace:** `pingwheel` (verified: renamed from `ping-wheel` in upstream `v1.12.0`)
- **Target:** Standalone Marrow (`sdk: "^0.3.18"`), Blood `0.0.25`, unmodified vanilla Minecraft `26.4.1`
- **Verified snapshot:** `snap-0a721568` (`marrow 0.3.8` post-release, `SDK_SCHEMA_HASH = 0x1AECB5AA9DDB141E`)
- **Capabilities:** `[.WorldRead, .Render, .Hud, .Input, .Assets, .Net, .Save]` (`0x000000000000107b`; no `.WorldWrite`)
- **Status:** `SHIPPED` (`v0.0.2` pre-release; `59/59` applicable rows `done`, `0` `blocked`, `0` `todo`)

## Summary Counts

- **Blocks / Items / Recipes / Tags / Loot / Advancements / Worldgen / Entities / Effects / Fluids / Particles:** `0` upstream (N/A)
- **Applicable parity rows:** `59` total (`59` `done`, `0` `blocked`, `0` `todo`)
- **Optional external-mod / legacy-loader rows (N/A on standalone Marrow):** `4`

## 1. Keybinds & Input (`InputUtils.java`)

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `KB-01` | `key.pingwheel.ping_location` registration | Registered in category `pingwheel:name` (`key.category.pingwheel.name`), rebindable & saved in `options.txt` | `done` | `TBL_KEYBIND` `pingwheel:ping_location`, `KEYCTX_INGAME`; verified with `key.keyboard.g` and default `key.mouse.5` |
| `KB-02` | `key.pingwheel.ping_location` default `Mouse 5` | `InputConstants.Type.MOUSE`, `MOUSE_BUTTON_5` (`5` in `26.4.1` SDL3) | `done` | `pack.add_mouse_keybind` with `DEFAULT_PING_MOUSE_BUTTON = 5` (`KEYTYPE_MOUSE`); verified on fresh `options.txt` (`key.mouse.5`) and Key Binds (`Button 5`, `Reset` disabled, `no_03_keybinds_mouse5_default.png`) |
| `KB-03` | `key.pingwheel.open_settings` | Default unbound (`UNKNOWN`), opens `SettingsScreen` | `done` | `TBL_KEYBIND` `pingwheel:open_settings`, `default_key: 0`; verified `Not Bound` in Key Binds and live with `key.keyboard.k` |
| `KB-04` | `key.pickItem` shared-binding guard | When bound to same key as `keyPickItem`, only fires on `MISS` or (`!creative && ENTITY`) | `done` | `client_refresh_keybinds` + `consume_ping_hotkey` (vanilla `26.4.1` `KeyMapping.MAP` is `Map<Key, List<KeyMapping>>`) |
| `KB-05` | `key.playerlist` hold check & tooltip label | Holds `Tab` (or rebound key) to show author info; tooltip inserts localized name & key | `done` | `Input.keybind_down(key_player_list_hash())` + `Input.keybind_text`; verified live (`06_tab_author_head_hold.png`, `11_settings_synced_team.png`) |

## 2. Raycast, Controller & Ping Lifecycle (`PingController`, `PingManager`, `PingView`, `Raycast`, `GameContext`)

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `RC-01` | Standing block raycast (`VISUAL`) | `ClipContext.Block.VISUAL` + `Fluid.NONE` (passes through glass, glass panes, iron bars, fluids) | `done` | `WorldRead.raycast_shapes(..., RAYCAST_VISUAL)`; verified live pinging diamond block at `9.5m` through glass (`03b_glass_raycast_visual.png`) |
| `RC-02` | Crouching block raycast (`OUTLINE` + `ANY`) | `ClipContext.Block.OUTLINE` + `Fluid.ANY` when camera entity is crouching | `done` | `RAYCAST_OUTLINE \| RAYCAST_HIT_FLUIDS`; verified live hitting the glass face at `3.6m` (`03c_glass_raycast_crouch.png`) |
| `RC-03` | Raycast distance up to `1024` / `2048` | `min(raycastDistance, pingDistance)` (default `1024`, max `2048`) | `done` | Runtime and `SimHost` raycast cap raised to `4096.0` (Marrow `#672`); verified in `marrow test` |
| `RC-04` | Entity raycast (incl. `ItemEntity`) | Skips camera entity & spectators, inflates AABB by `pickRadius + 0.25`, closest of block/entity wins | `done` | Segmented 64-block `entity_query_box` + `ray_aabb_clip` (`0.25` inflate; optional per-entity `getPickRadius()` is deferred core polish) |
| `RC-05` | Entity tracking & top-of-AABB anchor | Follows tracked entity by UUID at `getPosition(tickDelta) + (0, bbHeight, 0)` | `done` | Per-tick sample + `partial_tick` lerp; verified live on moved pig (`04_item_and_entity_pings.png` -> `05_entity_moved_tracked.png`) |
| `RC-06` | Dropped `ItemEntity` icon capture | Copies `ItemEntity.getItem()` when `itemIconVisible` is `true` | `done` | `WorldRead.entity_item(eid, ENTITY_HAND_MAIN)` + `stack_handle_icon_key`; verified live (totem & apple) |
| `RC-07` | Correction period & sequence replacement | Replaces own unlocked ping with same `(author, sequence)` within `correctionPeriod`; `5.0s` = infinite | `done` | Verified live (`03_correction_replace.png`) and in unit tests |
| `RC-08` | `v1.13.1` fix: own pings only | `isCorrectable()` is `false` for other players' pings and locked pings | `done` | `PingView.is_correctable` + unit test |
| `RC-09` | `v1.13.1` fix: missed raycast timer | Missed raycast does not reset `lastPing` or increment `pingSequence` | `done` | `client_poll_ping_action_dir` + unit test |
| `RC-10` | Crosshair target, lock & remove | Non-correctable ping within `interactionRadius` (closest to center): first press locks, second removes (or removes immediately when `pingDuration == 60`) | `done` | Verified live (`02_lock_hover.png`, `02b_cross_hover_locked.png`, `audio_02_lock_subtitle.png`) |
| `RC-11` | Expiry & back-to-front sort | Removes non-permanent pings with `age > pingDuration * 20`; sorts descending by distance | `done` | Bounded to `MAX_ACTIVE_PINGS = 256` (evicts oldest unlocked first) |
| `RC-12` | Join / leave / dimension tracking | Sends `UpdateChannelC2s` on join, clears pings on leave, filters sound/render/target by dimension | `done` | Tracked via `WorldIdentity.world_epoch` + `player_vitals` |
| `RC-13` | `pingDistance` receive filter | Drops inbound pings farther than `pingDistance` when `< 2048` (`0` hides, `2048` unlimited) | `done` | `client_accept_ping_packet` |

## 3. Projection & 2D HUD Rendering (`GameRendererMixin`, `GuiMixin`, `GuiRendererMixin`, `OverlayRenderer`, `PingLocationRenderer`, `DirectionIndicatorRenderer`, `DrawContext`)

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `RN-01` | HUD stratum & `F1` hide | Drawn after `Hud.extractRenderState`, behind `Screen` blur, hidden when `hud.isHidden()` | `done` | `HOOK_HUD_PHASE` at `HUD_PHASE_POST_HUD`; verified live (`08_pause_blur.png`, `09_f1_hidden.png`) |
| `RN-02` | Exact camera `view`/`proj` matrices | `cameraState.viewRotationMatrix` + `projectionMatrix` with `bobHurt`, `bobView`, portal/nausea skew, and active FOV zoom | `done` | `Gpu.camera_matrices()` (`CAM_MAT_VALID`) plus `view_forward` for raycast direction; verified live during hurt-bob/FOV (`07c_camera_bob_hurt_fov.png`) and at 16:9 and 21:9 |
| `RN-03` | Distance-based scale | `max(1.0, 2.0 / dist^0.3) * 0.5 * (pingSize / 100)` | `done` | `calculate_ping_scale` (`@budget(max_heap_allocs: 0)`) |
| `RN-04` | Default diamond icon (`5x5` rotated `45 deg`) | `rotateZ(PI / 4)` + `fill(0, 0, 5, 5, color)` | `done` | `Ui.push_pose(cx, cy, scale, scale, QUARTER_PI)` + `5x5` `Ui.surface` + `Ui.pop_pose()`; verified live (`01_block_pings_near_far.png`, `12e_compact_head.png`) |
| `RN-05` | Custom `pingwheel:textures/ping.png` override | Drawn at `12x12` when `getResourceStack(id).size() > 1` | `done` | `Data.read_data_resource(DATA_DOMAIN_CLIENT, ..., 1)` + PNG IHDR parse; zero-alloc per-tick `appearance_epoch` / `data_revision` check refreshes after `F3+T` (`09b_f3t_reload.png`) |
| `RN-06` | `lock.png` and `cross.png` hover icons | Drawn at `12x12` centered when ping is targeted | `done` | Verified live (`02_lock_hover.png`, `02b_cross_hover_locked.png`) |
| `RN-07` | Scaled `ItemEntity` icon with alpha | `guiGraphics.item` scaled freely (incl. `>= 18px`), `0.5` alpha when `correctionPeriodVisible`, no decorations/pop | `done` | `Ui.item_ex` with `apply_opacity_rgba(COLOR_WHITE_RGBA, opacity)` and `UI_ITEM_FLAG_EXACT_SIZE \| UI_ITEM_FLAG_NO_DECORATIONS \| UI_ITEM_FLAG_NO_POP`; verified live at 300% (`12b_item_ex_300pct_half_opacity.png`, `12c_item_ex_300pct_full.png`) |
| `RN-08` | Distance label (`%,.1f` + `unit.pingwheel.meters`) | `SHADOW_BLACK` (`0x00000040`) plate at `yOffset = -1.5`, unshadowed text, opacity applied | `done` | Verified live (`01_block_pings_near_far.png`, `12b_item_ex_300pct_half_opacity.png`) |
| `RN-09` | Author name label (`HOLD` / `ALWAYS`) | Drawn at `yOffset = 1.75` using `PlayerTeam.formatNameForTeam` (reset when `!labelUseTeamColor`) | `done` | `WorldRead.player_team` + `GLYPH_FLAG_RICH` when team-colored; `strip_formatting_codes` strips `§<code>`, `§#RRGGBB`, and `§x§R§R§G§G§B§B` otherwise; verified live (`06b_team_red_ping_and_head.png`) |
| `RN-10` | Author 8x8 player skin head (`HOLD` / `ALWAYS` / `COMPACT`) | Face `(8,8)` + hat `(40,8)` from `PlayerInfo.getSkin().body().texturePath()` with opacity | `done` | `Ui.player_head(..., PLAYER_HEAD_FLAG_HAT)` with opacity tint; verified live in `HOLD`, `ALWAYS`, and `COMPACT` (`06_tab_author_head_hold.png`, `06b_team_red_ping_and_head.png`, `12e_compact_head.png`) |
| `RN-11` | `TeamColorMode` (`FULL`, `DISABLED`, `PING_ONLY`, `LABELS_ONLY`) | Tints ping/arrow and/or labels with `PlayerTeam.getColor().rgb()` | `done` | `WorldRead.player_team` + `resolve_ping_rgba` / `resolve_label_rgba` in `team.blood`; verified live and in unit tests |
| `RN-12` | `correctionPeriodVisible` 50% opacity | Own correctable pings render at `0.5` opacity | `done` | Verified live across diamond, `arrow.png`, scaled `item_ex`, player head, and labels (`12b_item_ex_300pct_half_opacity.png`, `12d_diagonal_arrow_300pct.png`) |
| `RN-13` | Off-screen & behind-camera safe-zone clamping | `calculateAngleRectIntersection` on `[safeZoneLeft/Top, w-Right/h-Bottom]`, flips when behind camera, ping icon offset `12` inward | `done` | Verified live at `1280x720` and `3440x1440` (`07_offscreen_left.png`, `07b_behind_diagonal_arrow.png`, `uw_02_offscreen_3440x1440.png`) |
| `RN-14` | Continuous-angle `arrow.png` rotation | `rotateZ(atan2(dy, dx))` on `pingwheel:textures/arrow.png` (`10 * 0.25 * pingSize`, offset `-5`) | `done` | `Ui.push_pose(edge.x, edge.y, arrow_scale, arrow_scale, angle)` + `Ui.sprite` at `(-10, -5, 10, 10)` + `Ui.pop_pose()`; verified live (`07b_behind_diagonal_arrow.png`, `12d_diagonal_arrow_300pct.png`) |

## 4. Networking & Server Authority (`ServerCore`, `RateLimiter`, `*Packet`, `TeamContextHandler`)

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `NT-01` | `PingLocationC2s` (`ping-wheel-c2s:ping-location`) | `(channel, pos, entity?, sequence, dimension)` | `done` | Versioned strict codec; rejects NaN/Inf, OOB, >128 chars, bad UTF-8, control bytes, trailing bytes |
| `NT-02` | `UpdateChannelC2s` (`ping-wheel-c2s:update-channel`) | `(channel)` | `done` | Versioned strict codec; 256-case fuzz tested |
| `NT-03` | `PingLocationS2c` (`ping-wheel-s2c:ping-location`) | `(channel, pos, entity?, sequence, dimension, author)` | `done` | Author always bound from authoritative `sender_id` `WorldRead.player_uuid` (anti-spoof) |
| `NT-04` | Corrupt packet notice | Logs warning & sends version-mismatch system message to sender | `done` | Sent via `Net.send_system_message` (no `.WorldWrite` required) |
| `NT-05` | Channel isolation & auto-sync | Updates sender channel if changed; delivers only to matching channel | `done` | Tested in `SimHost` and live E2E |
| `NT-06` | Cross-dimension hardening | Rejects spoofed `dimension != sender_dim`, checks `WorldInfo` Y bounds, delivers only to same-dimension recipients | `done` | Strict server-side anti-leak hardening |
| `NT-07` | `defaultChannelMode` (`AUTO`, `DISABLED`, `GLOBAL`, `TEAM_ONLY`) | `DISABLED` rejects `""`; `GLOBAL` sends to all; `AUTO`/`TEAM_ONLY` isolate by `PlayerTeam` | `done` | Live `WorldRead.player_team` on server; verified live (`team_only` rejects teamless player, allows after joining team) and in `SimHost` |
| `NT-08` | `allowSpectatorPing` | Blocks spectator pings when `false` (default) | `done` | `PlayerVitals.game_mode == GAME_MODE_SPECTATOR` |
| `NT-09` | `playerTrackingEnabled` & `otherEntityTrackingEnabled` | Strips `entity` UUID independently for online players vs non-player entities | `done` | Tested in `SimHost` |
| `NT-10` | Per-player `RateLimiter` | Sliding-window burst `rateLimit` (default `5`), `msToRegenerate` (default `1000`), `0` disables | `done` | Overflow-safe `i64` ms, `@budget(max_heap_allocs: 0)` |
| `NT-11` | Disconnect cleanup | Removes player from channel and rate-limiter tables on logout | `done` | `HOOK_PLAYER_LEAVE` -> `server_on_player_disconnect` |

## 5. Commands (`ClientCommandBuilder`, `ServerCommandBuilder`)

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `CM-01` | `/pingwheel` & `/pingwheel help` | Client Brigadier, prints 5 subcommands + localized descriptions | `done` | `MCMD v1` `.Client`, `perm_level: 0` |
| `CM-02` | `/pingwheel ping <position>` | `Vec3Argument.vec3()` (world, `~`, `^`, `+0.5` int X/Z centering) + world-bounds reject (`810e68b5`) | `done` | Verified live (`10_brigadier_client_cmd.png`, cyan `<position>`, not red) |
| `CM-03` | `/pingwheel clear` | Clears all local pings | `done` | Verified live |
| `CM-04` | `/pingwheel config` | Opens `SettingsScreen` | `done` | Verified live (`13_relaunch_settings_persisted.png`) |
| `CM-05` | `/pingwheel channel [channel_name]` | Gets/sets channel (`""` resets to default; rejects `> 128` chars), saves & syncs | `done` | Verified live (`10c_command_responses.png`, `no_02_client_cmd_allowed.png`) |
| `CM-06` | `/pingwheel:server` & `help` (op level 2) | Server Brigadier, `LEVEL_GAMEMASTERS` (`perm_level: 2`), `v1.13.1` help order | `done` | Verified live (op allowed, non-op denied in `04_nonop_and_keybinds_720p.json`) |
| `CM-07` | `/pingwheel:server default_channel [mode]` | Get/set with suggestions `auto`, `disabled`, `global`, `team_only` | `done` | Verified live (`10b_brigadier_server_cmd.png`) |
| `CM-08` | `/pingwheel:server {player_tracking,other_entity_tracking,allow_spectator_ping} [bool]` | Get/set + persist | `done` | `MCMD v1` + `server_on_command` |
| `CM-09` | `/pingwheel:server {regen_time,rate_limit} [int>=0]` | Get/set + persist + refresh `RatePolicy` | `done` | Verified live (`10c_command_responses.png`) |

## 6. Config, `SettingsScreen`, Audio & Assets

| ID | Feature | Upstream Behavior | Marrow Status | Notes |
| --- | --- | --- | --- | --- |
| `CF-01` | `ClientConfig` (12 visible + 6 hidden + `removeRadius` alias) | All defaults, validation, `serverChannels` keyed by `ServerData.ip`, change-gated save | `done` | Stored in `<gameDir>/config/pingwheel.bcfg` via `marrow.Save`; `Ui.server_address` for remote IP |
| `CF-02` | `ServerConfig` (6 fields) | `defaultChannelMode`, `playerTrackingEnabled`, `otherEntityTrackingEnabled`, `allowSpectatorPing`, `msToRegenerate`, `rateLimit` | `done` | Stored under `server.*` in `pingwheel.bcfg` |
| `CF-03` | `SettingsScreen` + Mod Menu (`OPEN_CONFIG`) | 4 sections, 10 options (sliders/cycles/toggles), centered 128-char `Ping Channel` field with `Synced to Vanilla Team` placeholder, tooltips, `Done`, pauses SP, saves on close | `done` | Native `kit_vanilla` dark/high-contrast 9-slice UI; `has_config_screen: true`; verified live at 720p & 1440p + relaunch persistence (`11_settings_synced_team.png`, `13_relaunch_settings_persisted.png`, `uw_03_settings_3440x1440.png`) |
| `AU-01` | `pingwheel:ping` (`ping.ogg`) & `pingwheel:lock` | `TBL_SOUND` + `sounds.json` (incl. `ui.button.click` event ref at pitch `1.3`) + subtitles | `done` | Verified live via `--audio-wav` (`max_volume: -12.4 dB`, 2 bursts, `audio_01_ping_subtitle.png`, `audio_02_lock_subtitle.png`) |
| `AU-02` | Directional ping sound mapping | `SoundSource.MASTER`, `pingVolume / 100`, mapped to `min(dist, 64) / 64 * 14` blocks toward ping | `done` | `Ui.play_client_sound_voice` with per-tick `SOUND_UPDATE` repositioning, `Ui.client_voice_state` pruning, 32-voice cap eviction, and `SOUND_STOP` on disconnect/world swap/dimension change |
| `AS-01` | Textures & icon | `arrow.png`, `cross.png`, `lock.png`, `ping.png`, `icon.png` | `done` | Copied verbatim under `assets/pingwheel/` |
| `AS-02` | All 10 locales | `ar_sa`, `de_de`, `en_us`, `es_ar`, `fr_fr`, `pl_pl`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_tw` | `done` | `en_us.json` and `zh_cn.json` each have 81 keys (`zh_cn.json` synced from upstream `bb740f3be367124ccdeb625ea63964fe9f696ca9`, +45 keys) |

## 7. Optional External-Mod / Legacy-Loader Rows (N/A)

| ID | Feature | Reason N/A |
| --- | --- | --- |
| `NA-01` | `DistantHorizons` async LOD raycast | Optional third-party Fabric/Forge mod, not present on standalone Marrow |
| `NA-02` | `FTBTeams` team context | Optional third-party mod, not present on standalone Marrow |
| `NA-03` | `Simple Voice Chat` group context | Optional third-party mod, not present on standalone Marrow |
| `NA-04` | `LegacyMigrationHandler` (`ping-wheel.json` / `options.txt` rename) | Pre-`v1.12.0` Fabric/Forge migration; `ping-wheel` never shipped on Marrow (`removeRadius` config alias is still supported) |
