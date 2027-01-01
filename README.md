# ML Matchday Suite

[![Latest Release](https://img.shields.io/github/v/release/TheTobiMods/MLMatchdaySuite?label=Download&color=085FFF)](https://github.com/TheTobiMods/MLMatchdaySuite/releases/latest)

**Broadcast-grade Master League matchday presentation suite for SP Football Life 2027 & 2026 (Sider).**

ML Matchday Suite turns Master League matchdays into a full TV broadcast experience — realistic weekend/midweek TV scheduling, live around-the-grounds simulations and alerts, goalscorer cards, live "As It Stands" tables, in-match tactical insights, pre-match 3D stadium flyovers with broadcast graphics, and an 18-skin broadcast pause menu.

> **[Download the latest release (`v4.1.1`) →](https://github.com/TheTobiMods/MLMatchdaySuite/releases/latest)**
>
> **New preview: [Road to V5: LaLiga (update 1) →](https://github.com/TheTobiMods/MLMatchdaySuite/releases/tag/road-to-v5-laliga-update-1)**
> The LaLiga World Feed look: the new MLBroadcast package, the goal moment, a half-time show, 3D goal cards and player of the match, a new standings table, the pre-match show with music and the pause menu. It installs into `modules/MLMatchdaySuite/`, so read its release notes before you install.

---

## Modules Included

| Module | What It Does |
| --- | --- |
| **`MLSchedule.lua`** | Realistic TV matchday scheduling (Fri/Sat/Sun/Mon spreads, midweeks, rest & cup-turnaround rules, simultaneous final day). |
| **`MLSim.lua`** | Deterministic live simulation of other fixtures happening around the league, synced to match time. |
| **`MLStandings.lua`** | Live "As It Stands" league table overlays at kickoff, half-time, and full-time with official league logos. |
| **`MLStats.lua`** | Live match-telemetry reader powering in-match tactical cards and pause-menu stats. |
| **`MLAlerts.lua`** | Broadcaster-skinned around-the-grounds goal, red-card, penalty, and full-time score alerts. |
| **`MLAnnounce.lua`** | Broadcast goalscorer cards with player portraits, assists, and match clock. |
| **`MLInsights.lua`** | Dynamic in-match tactical & statistical cards (xG maps, shot maps, field tilt, passing shapes, top players, and more). |
| **`MLPreMatch.lua`** *(Preview)* | Unified 3D stadium flyover + 18-broadcaster pre-match broadcast graphics (180 combinations). |
| **`MLMenus.lua`** *(Preview, FL27)* | 18-skin broadcast pause menu (**Summary**, **The Match**, **Matchweek / As It Stands**). |

---

## Broadcast Identities & Languages

- **18 Broadcast Skins** across the Top 5 leagues + fallback:
  - **Premier League:** World Feed, Sky Sports, TNT Sports
  - **LaLiga:** World Feed, DAZN, Movistar+
  - **Bundesliga:** World Feed, Sky Sport DE, DAZN
  - **Serie A:** World Feed, Sky Sport IT, DAZN
  - **Ligue 1:** World Feed, Ligue 1+, beIN Sports
  - **Other Competitions:** TheTobi Sports (Blockline, Swiss, Sidebar)
- **9 Built-in Languages:** Follows your in-game language automatically (including live changes from System Settings): English, Spanish, German, Italian, French, Portuguese, Dutch, Swedish, and Turkish — plus per-league overrides in `MLMatchdaySuite.ini`.

---

## Compatibility

- **SP Football Life 2027 (FL27):** Full 9-module support (vanilla & `.smk`-patched executables with intact code-section prologues).
- **SP Football Life 2026 (FL26):** Core 7 modules + `MLPreMatch.lua` work natively. `MLMenus.lua` detects non-FL27 executables automatically and exits cleanly, keeping the native pause menu intact.
- **Sider:** Windows x64 Sider 7.3.3+ with `luajit.ext.enabled = 1` and `match-stats.enabled = 1`.

---

## Installation

1. **Back up** your Master League / League save first.
2. Download `MLMatchdaySuite-v4.1.1.zip` from [**Releases**](https://github.com/TheTobiMods/MLMatchdaySuite/releases/latest).
3. Copy all nine `.lua` files, the `MLAssets/` folder, and `MLMatchdaySuite.ini` into `SiderAddons/modules/`.
   - *If you previously used standalone `MLFlyover.lua`, remove it from `sider.ini` — it is built into `MLPreMatch.lua`.*
4. Add the module lines at the **bottom** of `sider.ini` (**below** competition/calendar mods like `fl26caps`, `UCL32`, `EnglishCupsCore`, `fl26swiss`, `fl27copas`), in this exact order:
   ```ini
   lua.module = "MLSchedule.lua"
   lua.module = "MLSim.lua"
   lua.module = "MLStandings.lua"
   lua.module = "MLStats.lua"
   lua.module = "MLAlerts.lua"
   lua.module = "MLAnnounce.lua"
   lua.module = "MLInsights.lua"
   lua.module = "MLPreMatch.lua"
   lua.module = "MLMenus.lua"
   ```
   *`MLPreMatch.lua` and `MLMenus.lua` are optional preview modules. Comment them out with `;` in `sider.ini` (or set `enabled = false` in `MLMatchdaySuite.ini`) if you only want the 7 core modules.*
5. Make sure `luajit.ext.enabled = 1` and `match-stats.enabled = 1` are enabled in `sider.ini`, then **cold-start** the game (never hot-reload with `Shift+R` after installing or upgrading).

---

## Configuration

All user settings live in [`MLMatchdaySuite.ini`](MLMatchdaySuite.ini) inside `SiderAddons/modules/`:
- Toggle individual modules (`[standings]`, `[alerts]`, `[announce]`, `[insights]`, `[prematch]`, `[menus]`)
- Lock or disable specific TV broadcasters (`[broadcasts]`)
- Set per-league or per-ID languages (`[language]`)
- Toggle individual Insight cards (`[insights.cards]`)
- Override stadium server path (`[prematch] stadium_root = auto`)

---

## Reporting a Bug or Crash

Please open an issue using the [**Bug / Crash Report** template](https://github.com/TheTobiMods/MLMatchdaySuite/issues/new/choose).

If you experience a crash:
1. Open `MLMatchdaySuite.ini` and set:
   ```ini
   [diagnostics]
   enabled = true
   ```
2. Cold-start the game and reproduce the crash once.
3. Attach your `SiderAddons/sider.log` **and** the Windows **Event Viewer** entry (**Windows Logs → Application → Error** for `FL_2027.exe` / `FL_2026.exe` — include **Faulting module name**, **Exception code**, and **Fault offset**).
4. Set `[diagnostics] enabled = false` again for normal play.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full release notes.
