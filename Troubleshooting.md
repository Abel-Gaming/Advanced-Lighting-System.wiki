# Troubleshooting

Start here: turn on `Config.EnableDebugging = true` in `config.lua`, restart ALS, and watch the **F8 console** in game and the **server console** for ALS messages.

## Lights

### Nothing happens when I press Q / K / J
- **Is it an emergency vehicle?** ALS only works in vehicle class 18 (emergency). Check the model's `vehicles.meta`.
- **Is the vehicle set up in ALS?** Its **spawn name** must be in `Config.Vehicles`, or added with the editor. Open the editor (F7): the header shows the name ALS sees for your car, and the drop-down marks it *(this car)* if it's listed.
- **Is ALS locked?** Look for a red **LOCK** on the panel and press your lock key.
- **Did you change the key?** Check **Settings → Key Bindings → FiveM**.

### The panel shows the stage on, but nothing flashes
- The pattern's extras don't exist on this model. Open the editor's **Patterns** tab and click a step. Only the brighter extra numbers exist on your car.
- The pattern's stage has no steps, or its steps have no extras selected.

### Other players don't see my lights, or they look different
- **OneSync must be on:** `set onesync on` in `server.cfg`.
- **The driver should control the lights.** FiveM only lets the player who controls the car change what's stored on it.
- Lights only run within `Config.PatternDistance` of each player's camera (250 m by default).

### Environment light isn't showing
- With debugging on, look for *"Bone '…' not found on vehicle model"*. Pick a bone the car has. The editor's **Bone** box only suggests ones that exist.
- The light only glows while one of its **extras** is on. Check the extras on its card.
- The offset may push it somewhere odd. Select the light in the editor and look for the **marker** on your car.
- It only draws within `Config.EnvLightDrawDistance` of your camera (120 m by default).
- It's hard to see in daylight. Test at night, or raise `Config.ELSIntensity`.

### Car repairs itself when lights flash
Changing extras can repair damage in GTA. ALS turns auto-repair off on vehicles players are driving. If you still see it, lower `Config.VehicleUpdateTime`.

### Other extras, like my push bar, turn off
ALS only switches off extras that are used in a pattern. If a cosmetic extra turns off, it's in one of your patterns. Remove it from the pattern's steps.

## Sirens

### Siren doesn't play
- **Primary lights must be on**, unless `Config.SirenAlwaysAllowed = true`.
- **Using WM Server Sirens?** The audio bank, sound set and tone names in `config.lua` must match the WM pack, and WM must start before ALS. See [Sirens](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Sirens#wm-server-sirens).
- Try `Config.UseWMServerSirens = false` to check whether the default GTA sounds work.

### Siren keeps playing after the car is gone
Restarting ALS stops all siren sounds. If it keeps happening, please open an issue with steps to reproduce it.

## Editor

### "You don't have permission to use the ALS editor."
You need the editor permission or to be listed in `Config.EditorAllowedPlayers`. See [Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions). Restart the server after changing `server.cfg`.

### F7 does nothing
- Another resource may use F7. Rebind *"ALS: Open vehicle editor"* in **Settings → Key Bindings → FiveM**, or use `/alseditor`.
- If you pressed **Look around**, the editor is faded out. Press F7 to come back.

### "Could not write data/als_data.json"
The `data` folder is missing from the ALS folder. Create an empty folder named `data` inside ALS and save again.

### My `config.lua` changes don't do anything
Once you've saved in the editor, `data/als_data.json` is used **instead of** `Config.Vehicles` and `Config.Patterns`. Either make the change in the editor, or delete `data/als_data.json` (or run `als_reset`) and restart ALS.

### My mouse is stuck after the editor closed, or ALS restarted
Press **Esc** or **F7**. If the mouse is still stuck, reconnect to the server.

## Still stuck?
Open an issue and include:
- what you expected and what happened
- your `config.lua` (remove any private IDs)
- any ALS lines from the F8 console and the server console
- whether OneSync is on
