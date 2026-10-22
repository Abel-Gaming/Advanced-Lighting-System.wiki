# Installation

## Requirements
- A FiveM server with **OneSync turned on**. ALS syncs lights and sirens through entity state bags, which need OneSync.
- Emergency vehicles (vehicle class 18) whose model files have light **extras** set up.

## Steps

1. **Download** the latest release and extract it.
2. **Copy the `ALS` folder** into your server's `resources` folder. It can go inside a category folder such as `resources/[development]`.
3. **Edit `server.cfg`** and add:
   ```cfg
   set onesync on
   ensure ALS
   ```
   If you already `ensure` the category folder ALS sits in (for example `ensure [development]`), you don't need the `ensure ALS` line.
4. **Give yourself editor access.** Pick one of these (see [Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions)):
   ```cfg
   add_ace group.admin als.editor allow
   add_principal identifier.fivem:YOUR_FIVEM_ID group.admin
   ```
   or add your ID to `Config.EditorAllowedPlayers` in `config.lua`.
5. **Restart the server.** When you join, the chat shows *"Loaded Advanced Lighting System by Abel Gaming"*.

## Check it works
1. Spawn one of the vehicles listed in `config.lua` (for example `lspd1`).
2. Press **Q** to turn on Primary lights. The extras should flash and the on-screen panel should show **S-3** lit.
3. Press **F7** to open the editor.

## File layout
```
ALS/
├─ fxmanifest.lua
├─ config.lua          ← your settings, vehicles and patterns
├─ sh_data.lua         ← shared editor data helpers
├─ s_main.lua          ← server: editor saving and syncing
├─ cl_*.lua            ← client scripts
├─ html/               ← the in-game editor's UI
└─ data/
   ├─ als_data.json            ← created when you save in the editor
   └─ als_config_export.lua    ← config.lua-ready copy of your last save
```

> Keep the `data` folder, even when it's empty. The editor saves into it.

## Updating
1. Back up your `config.lua` and the `data` folder.
2. Replace the ALS folder with the new version.
3. Put your `config.lua` settings and your `data` folder back. Check the [Changelog](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Changelog) for any new config options.
4. Restart ALS.
