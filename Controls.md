<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Controls</h1>
<h2>Default keys</h2>
<p>Every key can be changed by each player in <strong>Settings → Key Bindings → FiveM</strong>. Look for the entries starting with <em>Toggle</em>, <em>Siren Tone</em>, <em>Lock ALS</em> and <em>ALS: Open vehicle editor</em>.</p>

Key | Action
-- | --
Q | Toggle Primary lights (S-3)
K | Toggle Secondary lights (S-2)
J | Toggle Warning lights (S-1)
Left Alt | Wail siren
Y | Yelp siren
H | Priority siren
N | Hi-Lo siren
F7 | Open the ALS editor, or return to it after "Look around"
Unbound (F24) | Lock / unlock ALS controls

</body></html><!--EndFragment-->
</body>
</html># Controls

## Default keys

Every key can be changed by each player in **Settings → Key Bindings → FiveM**. Look for the entries starting with *Toggle*, *Siren Tone*, *Lock ALS* and *ALS: Open vehicle editor*.

| Key | Action |
|---|---|
| **Q** | Toggle **Primary** lights (S-3) |
| **K** | Toggle **Secondary** lights (S-2) |
| **J** | Toggle **Warning** lights (S-1) |
| **Left Alt** | **Wail** siren |
| **Y** | **Yelp** siren |
| **H** | **Priority** siren |
| **N** | **Hi-Lo** siren |
| **F7** | Open the **ALS editor**, or return to it after "Look around" |
| *Unbound* (F24) | **Lock / unlock** ALS controls |

### How the controls behave
- Light keys only work when you're in an **emergency vehicle** (class 18) that is set up in ALS.
- The three stages are independent: you can run Warning, Secondary and Primary on their own or together.
- **Sirens need Primary lights on**, unless the server has turned on `Config.SirenAlwaysAllowed`.
- Pressing the key for the siren tone that's already playing turns the siren off. Pressing a different tone switches to it.
- Turning **Primary off also turns the siren off**.
- **Lock** stops all ALS keys from doing anything until you unlock it, which is handy so you don't hit them by accident. The lock key is F24 by default, which most keyboards don't have, so bind it to a key of your choice.
- The **driver** should control the lights. The vehicle's lights are stored on the car, and FiveM only lets the player who controls the car change them.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/alseditor` | Players with editor access | Opens the [[In-Game Editor](https://claude.ai/chat/In-Game-Editor)](In-Game-Editor) |
| `/ALSPanel` | Everyone | Shows or hides the on-screen control panel |
| `als_reload` | Server console only | Reloads saved editor data from `data/als_data.json` and sends it to every player |
| `als_reset` | Server console only | Clears saved editor data. Restart ALS afterwards to go back to `config.lua` |

### Key-binding commands
The default keys run these commands. You can bind them yourself with FiveM's `bind` command if you prefer:

| Command | Action |
|---|---|
| `AG-ALS-FiveM-Primary` | Toggle Primary lights |
| `AG-ALS-FiveM-Secondary` | Toggle Secondary lights |
| `AG-ALS-FiveM-Warning` | Toggle Warning lights |
| `AG-ALS-FiveM-Siren1` | Wail |
| `AG-ALS-FiveM-Siren2` | Yelp |
| `AG-ALS-FiveM-Siren3` | Priority |
| `AG-ALS-FiveM-Siren4` | Hi-Lo |
| `AG-ALS-FiveM-Lock` | Lock / unlock ALS |

Example, typed in the F8 console:
```
bind keyboard "F5" "AG-ALS-FiveM-Lock"
```

## On-screen control panel

The panel appears in the bottom-right corner whenever you're in an emergency vehicle. Toggle it with `/ALSPanel`.

| Panel item | Meaning |
|---|---|
| **S-1 / S-2 / S-3** | Warning / Secondary / Primary stage. Amber = on |
| **WRN / SEC / PRIM** | The same three stages, shown as buttons. Amber = on |
| **HL** | Your headlights. Amber = on |
| **LOCK** | Red = ALS is locked |
| **WAIL / YELP / PRIO / HI-LO** | Siren tones. Amber = the tone that's playing |