# Editor Permissions

Only allowed players can open the [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor) and save changes. Everyone else can still use lights and sirens as normal.

A player can use the editor if **either** of these is true:
1. They have the editor's **ace permission**, or
2. Their **ID is listed** in `Config.EditorAllowedPlayers`.

The server checks again on **every save**, so a player can't get around it by forcing the editor open on their own game.

## Option 1: ace permission (recommended)

Give the permission in `server.cfg`. To a group:
```cfg
add_ace group.admin als.editor allow
```
Then put players in that group:
```cfg
add_principal identifier.fivem:123456 group.admin
```
Or give it to one player directly:
```cfg
add_ace identifier.fivem:123456 als.editor allow
```

Restart the server after changing `server.cfg`.

**Using a different permission name:** change it in `config.lua` to fit your server's setup, for example:
```lua
Config.EditorAce = 'yourserver.staff'
```

## Option 2: list players in `config.lua`

No `server.cfg` changes needed:
```lua
Config.EditorAllowedPlayers = {
    'fivem:123456',
    'discord:123456789012345678',
}
```
- Any identifier type works: `fivem:`, `license:`, `discord:`, `steam:`.
- Capitals don't matter.
- Restart ALS after changing it.

> ⚠️ **`config.lua` is also sent to every player's game**, so players can see the IDs in this list. FiveM and Discord IDs are fine; **avoid `license:` IDs** here. Use the ace option for those.

## Finding a player's ID
When a player joins, their identifiers are printed in the **server console**, for example `identifier.fivem:123456`. In `server.cfg` use the full `identifier.fivem:123456`; in `Config.EditorAllowedPlayers` use `fivem:123456`.

## Letting everyone use the editor
On a **private test server** you might want everyone to have access. Either:
```cfg
add_ace builtin.everyone als.editor allow
```
or in `config.lua`:
```lua
Config.EditorRequireAce = false
```
> Don't do this on a live server. Anyone could change every player's lights.

## What players without access see
Pressing **F7** or typing `/alseditor` shows *"You don't have permission to use the ALS editor."* in chat. Nothing else changes for them.
