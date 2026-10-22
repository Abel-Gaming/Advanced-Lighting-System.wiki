# Sirens

ALS has four siren tones. One plays at a time, and every nearby player hears it from the vehicle.

| Tone | Key | Config slot |
|---|---|---|
| **Wail** | Left Alt | `[1]` |
| **Yelp** | Y | `[2]` |
| **Priority** | H | `[3]` |
| **Hi-Lo** | N | `[4]` |

## How sirens behave
- **Primary lights must be on** to use the siren. To allow sirens without lights, set:
  ```lua
  Config.SirenAlwaysAllowed = true
  ```
- Press the playing tone's key again to turn the siren **off**. Press another tone's key to **switch** to it.
- Turning **Primary lights off** also turns the siren off.
- The game's own siren sound is muted while an ALS tone plays, so you only hear the ALS tone.
- Players who drive into range of a vehicle whose siren is already on will hear it.

## Default GTA sirens
With `Config.UseWMServerSirens = false` (the default), ALS uses sounds built into GTA V:

```lua
Config.SirenTones = {
    [1] = 'VEHICLES_HORNS_SIREN_1',            -- Wail
    [2] = 'VEHICLES_HORNS_SIREN_2',            -- Yelp
    [3] = 'VEHICLES_HORNS_AMBULANCE_WARNING',  -- Priority
    [4] = 'VEHICLES_HORNS_POLICE_WARNING',     -- Hi-Lo
}
```

## WM Server Sirens
ALS supports **[WM Server Sirens](https://github.com/Walsheyy/WMServerSirens)**, which streams custom siren audio from your server.

1. Install WM Server Sirens and make sure it starts **before** ALS in `server.cfg`.
2. In `config.lua`:
   ```lua
   Config.UseWMServerSirens = true
   Config.WMServerSirensAudioBank = 'dlc_serversideaudio/oiss_ssa_vehaud_lspd_new'
   Config.WMServerSirensSoundSet = 'oiss_ssa_vehaud_lspd_new_soundset'
   ```
3. Set the tone names. `Config.SirenTones` already switches to the WM names when `UseWMServerSirens` is on. Change them to the sounds you want from the [WM sound ID table](https://github.com/fk-1997/Server-Sided-Sounds-and-Sirens/blob/main/IDTABLE.md#table-with-soundbank-soundset-and-audiostring).
4. Restart ALS.

> The audio bank, sound set and tone names must all come from the same pack in the ID table, or the siren won't play.

## Siren not playing?
See [Troubleshooting → Sirens](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Troubleshooting#sirens).
