# Changelog

All notable releases of **ML Matchday Suite**.

## [Road to V5: LaLiga (update 1)](https://github.com/TheTobiMods/MLMatchdaySuite/releases/tag/road-to-v5-laliga-update-1) — 2027-01-01 (preview)

### New
- **Goal moment (MLBroadcast):** after a goal, the kick-off is held while the camera goes close on the scorer and the goal card comes in. On by default; `goal_moment = 0` turns it off.
- **Half-time show (MLBroadcast + MLMenus):** studio boards with the goals, the numbers, the best player so far, the other matches and the table, with the players in 3D. It ends in a LaLiga half-time menu.
- **LaLiga pre-match music (MLPreMatch):** `[prematch] music` and `music_volume`.
- **Line-ups use your Sider faces** (`cpk.root` in `sider.ini`).
- New settings: `scorebug_stays`, `portraits`, `broadcaster = none` or a list, `[general] card_size`, `[standings] live_updates`.

### Fixed
- **MLBroadcast stays out of other leagues' matches:** its changes to the game's code, the goal moment and the player picture DLL only come in for LaLiga matches.
- The game's own "distance dribbled" stat no longer shows in LaLiga. Also fixed: the scorers strip, own goals marked (OG)/(PP), the scorebug during replays and added time, the league table at full time, added-time mods such as RealAddedTime, and 16:10 screens.

### Removed
- The old DAZN look for LaLiga. LaLiga is World Feed only; a `dazn_es` setting gets the World Feed.

---

## [Road to V5: LaLiga](https://github.com/TheTobiMods/MLMatchdaySuite/releases/tag/road-to-v5-laliga) — 2026-12-30 (preview)

A first look at V5, built around LaLiga EA SPORTS. Other leagues keep their v4.1.1 graphics.

### New
- **MLBroadcast:** the LaLiga World Feed broadcast package. It includes the scorebug, line-ups, the match start card, match stats, next matches and "still to come".
- **Player pictures drawn from your own game:** `MLPortraitBaker.dll` draws the players from your installed faces and kits, on your PC. The mod ships no faces, kits or player pictures.
- **MLStandings:** a new LaLiga table with the real LaLiga logo and font. It re-sorts live in the second half.
- **MLAnnounce:** the LaLiga goal card shows the scorer walking in 3D.
- **MLInsights:** LaLiga stat boards and the player of the match in 3D.
- **MLPreMatch:** the LaLiga pre-match show.
- **MLMenus:** a compact LaLiga pause menu.

### Changed
- The suite now installs into `SiderAddons/modules/MLMatchdaySuite/`. The `sider.ini` lines become `lua.module = "MLMatchdaySuite\MLxxx.lua"`.

### Not included yet
- MLStudio and the goal moment (the camera hold on the scorer after a goal). Both come with V5.

---

## [v4.1.1](https://github.com/TheTobiMods/MLMatchdaySuite/releases/tag/v4.1.1) — 2026-12-14

### Fixed
- **MLInsights flicker:** Pinned each card's baked texture key once displayed so late-arriving portraits never trigger mid-display rebakes or dropped frames, and removed overlapping sub-rect redraws on full-shell cards to eliminate enter/exit alpha flashing.
- **MLInsights mid-display cutoffs:** Already-visible Insight cards now finish their natural hold and exit cleanly through replays, goals, corners, fouls, shots, and camera cuts instead of vanishing abruptly. Hard interruptions (pause menu, half-time, full-time, suite overlap) still dismiss immediately.
- **Slower-PC raster timeouts (`MLAnnounce`, `MLInsights`):** Raised `MLAnnounce` raster wait (`6s → 12s`) and bake budget (`0.005s`), and raised `MLInsights` staging limit (`3s → 10s`) and bake budget (`0.004s`) so slower PCs no longer drop goalscorer cards (`drop=raster_timeout`) or endlessly restage insight cards.
- **Season goal & assist tallies on modded calendars (`MLAnnounce`):** Allowed `MLAnnounce`'s read-only season scan to tolerate 1-day fixture/calendar-row date offsets (`date_mismatch`, matching `MLStandings`) so FL26/ModStudio careers keep showing season goal and assist tallies instead of falling back to `live_only`; also hid orphaned `"goal this season"` captions when genuinely in `live_only` mode.

### Improved
- **MLInsights card variety & balance:** Added cross-match memory, stronger session fatigue, opener variety, a per-launch session salt, and rebalanced under-scoring Tier-1A cards (`scoreline_ribbon`, `defensive_work`, `set_piece_corners`, `crosses_flank`, `take_ons`, `player_radial`, `shots_timeline`, `pass_waffle`, `passing_style`) alongside `avg_positions` and `xg_bubble_map`.
- **Suite-wide D3D11 hot-path performance:** Removed 2–3 redundant per-frame `VirtualQuery` syscalls on the hot D3D11 `draw()` path across `MLAlerts`, `MLAnnounce`, `MLInsights`, `MLPreMatch`, and `MLMenus`, and throttled `MLInsights` camera-state reads to 10 Hz.

---

## v4.1.0 — 2026-12-13

- **Official league logos:** Replaced hand-drawn marks for Premier League, LaLiga, Bundesliga, Serie A, and Ligue 1 with official marks (`MLAssets/league-logos.z`).
- **Game-language text & live switching:** On-screen text follows your in-game language (including live changes from System Settings) across 9 languages, with `[language]` per-league / per-ID overrides in `MLMatchdaySuite.ini`.
- **Real club names everywhere:** Added `Team.bin` fallback so promoted, second-division, UML, and custom clubs show their real name instead of `Club <id>`.
- **Pre-match standings wait:** `MLPreMatch` waits (up to 6s) while `MLStandings` is scanning so slower PCs don't show `MATCHDAY 1 / 0 pts`.
- **Optional crash diagnostics:** Added `[diagnostics] enabled = false` breadcrumb logging across all modules.

---

## v4.0.1 Community Pack — 2026-12-10

- **UML26 + UCL32 standings recovery:** `MLStandings` and `MLAnnounce` recover verified unplayed displaced league fixtures from the fixture pool, fixing blank pause-menu and standings tables on UML26 + UCL32 saves.
- **Pre-match broadcast overhaul (`MLPreMatch`):** Shipped 180 combinations (18 broadcasters × 5 directions × 2 variants), zlib broadcast font loading, Master League standings wait, and repeated weather label fix.

---

## v4.0.0 Community Pack — 2026-12-10

- Unified the 7 core suite modules with preview modules `MLPreMatch.lua` (3D stadium flyover + 18-broadcaster choreography) and `MLMenus.lua` (18-skin broadcast pause menu).
- Hardened Sider callback GC pinning, Shader Model 5.0 (`vs_5_0`/`ps_5_0`) flyover shaders, `.smk`-patched FL27 executable support, `content\stadiums\` + `content\stadium-server\` auto-detection, and FL26 `MLMenus` fail-fast exit.
