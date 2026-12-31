# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Yaapu Mapping Widget: an offline GPS map widget in Lua for color-LCD RC radios running OpenTX 2.3 or EdgeTX 2.11+. User documentation (installation, configuration, tiles) lives in the [GitHub wiki](https://github.com/yaapu/HorusMappingWidget/wiki). `horus-changelog.txt` holds the release notes.

## Commands

There is no build, linter or automated test suite. The only local check is a syntax check of all Lua files:

```sh
find OTX_ETX -name '*.lua' -print0 | xargs -0 -n1 luac -p
```

This does not catch use of missing APIs: the code relies on globals supplied by the radio firmware (`lcd`, `model`, `Bitmap`, `getValue`, `getFieldInfo`, `loadScript`, `bit32`, ...). Behavior can only be verified on a radio or in a simulator, by merging `OTX_ETX/<resolution>/SD` and `OTX_ETX/color_common/SD` into the SD card root. All paths in the code are absolute from there (`/WIDGETS/YaapuMaps/...`, `/IMAGES/yaapu/maps/...`).

## One full copy per resolution

Each `OTX_ETX/c<W>x<H>/` directory is a standalone copy of the widget; no Lua is shared between them. **A logic change must be ported to all five variants.** Within each variant, `SCRIPTS/TOOLS/YaapuMaps Config.lua` is byte-identical to `WIDGETS/YaapuMaps/menu.lua` and must stay so. The files in `cfg/examples/` are identical across variants.

After a change, compare variants; only the intended differences should remain:

```sh
W=SD/WIDGETS/YaapuMaps
diff OTX_ETX/c480x272/$W/main.lua OTX_ETX/c800x480/$W/main.lua
cmp OTX_ETX/c480x272/$W/menu.lua "OTX_ETX/c480x272/SD/SCRIPTS/TOOLS/YaapuMaps Config.lua"
```

- The landscape variants (`c480x272`, `c480x320`, `c320x240`, `c800x480`) differ only in coordinates, fonts, grid size and visible menu rows. `main.lua`, `maplib.lua` and `drawlib.lua` are identical between `c480x272` and `c480x320`.
- Tile size is hardcoded as a literal throughout each `maplib.lua`: 100 px, but 80 in `c320x240` and 140 in `c800x480`. The tile images are always 100x100; that number is also passed as the scale percentage to `lcd.drawBitmap`.
- `c320x480` (portrait) differs structurally: a top panel (`TBE`) instead of the right panel (`SBE`), touch buttons in the menu, and `lcd.drawHudRectangle` for the horizon.
- **`c320x480/.../main.lua` currently contains debug code**: `getRSSI()` is stubbed to return 88, `task5HzB` does not read the GPS sensor, `backgroundTasks` calls `replayLog()` (reads `/logs/replay.plog`) instead of polling telemetry, and there are `luaDebug` prints. Do not copy these parts to other variants or use this file as the reference.

The version string is hardcoded in `menu.lua`, the Config tool and twice in `lib/drawlib.lua`, in every variant.

## Runtime architecture

- `main.lua` is the widget entry point. It owns the shared state tables `status`, `telemetry`, `conf`, `utils` and `libs`, and injects them into each module through `lib.init(status, telemetry, conf, utils, libs)` (see `utils.doLibrary`). Modules keep them as file-level locals. State is shared across widget instances; `init()` runs once.
- **Scheduler:** `backgroundTasks` runs on every `refresh`/`background` call and executes only the single most overdue entry of the `tasks` table. Add periodic work as a task (`{0, period, fn}`) rather than doing it in the draw path. `getTime()` and the periods are in 10 ms ticks.
- **Data flow:** tasks read sensors into `telemetry`; speed, course, travel distance and home distance/angle are computed from GPS positions, not read from sensors. The computed `Hdg` and `GSpd` are published back as telemetry sensors with `setTelemetryValue`. Home is set on the disarmed → armed transition seen in the CRSF `FM` sensor (`taskArmStatus`), or by the home reset channel. It is placed at the last valid position (`Sats` ≥ 5) seen while disarmed, so it is also correct if telemetry was lost during arming; without one, the first valid position within 5 s after arming is used, else home stays unset. Re-arming within 5 s keeps home. The `*` suffix in `FM` means disarmed for Betaflight/ArduPilot but armed for Rotorflight. Only models that never report "disarmed" fall back to setting it after about 5 s at near-zero speed.
- **Drawing:** `refresh` → `layout.draw` (`lib/layout.lua`: panels, custom sensors, mini HUD, and how many tile columns/rows to show) → `mapLib.drawMap` (`lib/maplib.lua`: tiles, home, vehicle, trail). `lib/drawlib.lua` has the drawing primitives and artificial horizon. `layout` is loaded lazily and dropped by `loadConfig()`, so it can be nil.
- **Memory:** libraries, tables and bitmaps are released explicitly (`utils.clearTable`, `utils.unloadBitmap`, double `collectgarbage()`). `maplib` evicts cached tile bitmaps that are off screen.

### Map providers

`conf.mapProvider` selects the functions in `setupMaps` that convert coordinates to tiles and tiles to paths below `/IMAGES/yaapu/maps/<mapType>`:

| Value | Provider | Path |
|---|---|---|
| 1 | GMapCatcher | `/zoom/x÷1024/x%1024/y÷1024/y%1024/s_y.png` |
| 2 | Google | `/zoom/y/s_x.jpg` |
| 3 | QGIS | `/zoom/x/y.jpg` |

GMapCatcher zoom is inverted: -2 is the most detailed level, whereas for the others higher means more detailed. The zoom switch handling and scale calculation branch on this. Map types and zoom limits per provider are set in `updateMenuItems()` in `menu.lua`.

### Configuration

- `menu.lua` runs both as the standalone Config tool and as a library that `main.lua` loads to fill `conf`. A new option needs an entry in `menuItems`, an assignment in `applyConfigValues()` and a default in `conf` in `main.lua`.
- Settings are saved per model as `KEY:number` pairs in `/WIDGETS/YaapuMaps/cfg/<model>_maps.cfg`. For list options the number is the **index** into the list, so reordering or inserting values changes the meaning of existing user configs. `loadConfig` reads at most 500 bytes.
- The tool writes `1` to `<model>_maps.reload`; the widget polls that file every 2 s and reloads.
- User-selected sensors (1–6 horizontal, 7–10 vertical) come from `cfg/<model>_sensors_maps.lua`, falling back to `default_sensors_maps.lua` when that is empty, or from `profile_<1-3>_sensors_maps.lua`. The format, including `lookups` and `zoomLevels`, is documented in the comments of `cfg/examples/`.
