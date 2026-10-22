# Changelog

## v1.2 – In-Game Editor & Sync Overhaul

### New
- **In-game editor** (F7 / `/alseditor`): set up vehicles, environment lights and patterns in game, with live preview, light markers, step preview, S-1/S-2/S-3 test buttons, Revert, Copy as Lua and Look around. Saving updates every player instantly. See [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor).
- **Editor permissions** through an ace (`Config.EditorAce`) or a player list (`Config.EditorAllowedPlayers`). See [Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions).
- New config options: `Config.PatternDistance`, `Config.EnvLightDrawDistance`, `Config.EditorRequireAce`, `Config.EditorAce`, `Config.EditorAllowedPlayers`, `Config.EditorDataFile`.
- New console commands: `als_reload`, `als_reset`.

### Performance and sync
- Every player now flashes in step, timed from the server's shared clock. This fixes lag and flicker across clients.
- One loop drives all vehicles. Extras are only changed when their state changes, and bones and extras are looked up once instead of every frame.
- Patterns and environment light only run near your camera.

### Fixes
- Turning off one stage no longer switches off every extra while other stages are running.
- Stages that share extras no longer fight each other.
- The panel and keys follow the vehicle you're in, so they stay correct when you switch cars.
- `Config.AutoOff` now works.
- Vehicles that come into view with lights or sirens already on now show them.
- Siren sounds are cleaned up when a vehicle leaves or ALS restarts.
- The correct WM Server Sirens audio bank loads at startup.
- `ALS:toggleExtra` now takes a network ID.

### Upgrading from 1.1
1. Replace the ALS folder, then copy your `Config.Vehicles` and `Config.Patterns` into the new `config.lua`.
2. Make sure `set onesync on` is in `server.cfg`.
3. Give yourself editor access (see [Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions)).
4. Restart the server.

## Earlier versions
<!-- Add your v1.1 and v1.0 release notes here. -->
