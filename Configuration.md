# Configuration

All settings live in **`config.lua`**. Restart ALS after changing it (`restart ALS` in the server console).

> **Using the in-game editor?** Once you've saved in the editor, the vehicles and patterns in `data/als_data.json` are used **instead of** `Config.Vehicles` and `Config.Patterns` in this file. Every other setting on this page still comes from `config.lua`. See [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor#where-saves-go).

## General

| Setting | Default | Description |
|---|---|---|
| `Config.EnableDebugging` | `false` | Prints extra messages to the console, such as a bone that wasn't found on a vehicle. Turn it on while setting up vehicles |
| `Config.VehicleUpdateTime` | `60` | How often (in seconds) ALS turns off auto-repair on vehicles players are driving. Changing extras can otherwise repair damage |
| `Config.DisableGameControls` | `false` | Not used yet |

## Lights

| Setting | Default | Description |
|---|---|---|
| `Config.ELSRange` | `100.0` | How far environment light reaches |
| `Config.ELSIntensity` | `0.5` | Environment light brightness |
| `Config.PatternDistance` | `250.0` | Flash patterns only run on vehicles within this many metres of your camera. Lower = better performance |
| `Config.EnvLightDrawDistance` | `120.0` | Environment light is only drawn within this many metres of your camera |
| `Config.AutoOff` | `false` | Turn lights and siren off when the driver gets out of the vehicle |

## Sirens

| Setting | Default | Description |
|---|---|---|
| `Config.SirenAlwaysAllowed` | `false` | `true` lets players use the siren without Primary lights on |
| `Config.UseWMServerSirens` | `false` | Use [WM Server Sirens](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Sirens#wm-server-sirens) instead of the default GTA sirens |
| `Config.WMServerSirensAudioBank` | `'dlc_serversideaudio/oiss_ssa_vehaud_lspd_new'` | WM audio bank to load |
| `Config.WMServerSirensSoundSet` | `'oiss_ssa_vehaud_lspd_new_soundset'` | WM sound set |
| `Config.SirenTones` | 4 tones | Sound name for each tone. See [Sirens](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Sirens) |

## Editor

| Setting | Default | Description |
|---|---|---|
| `Config.EditorRequireAce` | `true` | Only allowed players can open the editor and save. `false` lets **anyone** use it (not recommended) |
| `Config.EditorAce` | `'als.editor'` | The ace permission that unlocks the editor |
| `Config.EditorAllowedPlayers` | `{}` | Player IDs that can use the editor without the ace. See [Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions) |
| `Config.EditorDataFile` | `'data/als_data.json'` | Where editor saves are stored, relative to the ALS folder |

## Vehicles and patterns

These are big enough to have their own pages:
- **`Config.Vehicles`** → [Vehicle Setup](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Vehicle-Setup)
- **`Config.Patterns`** → [Patterns](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Patterns)

## Performance tips
- Lower `Config.PatternDistance` and `Config.EnvLightDrawDistance` on busy servers. Lights far away are hard to see anyway.
- Keep environment lights to what you need. Two to four per vehicle usually looks great.
- Leave `Config.EnableDebugging` off on a live server.
