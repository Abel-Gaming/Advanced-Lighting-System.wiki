# Vehicle Setup

A vehicle needs two things to work with ALS:
1. It must be an **emergency vehicle** (vehicle class 18). This is set in the vehicle's `vehicles.meta`.
2. It must be **listed in ALS**, either in `Config.Vehicles` or added with the [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor).

> 💡 The [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor) is the easiest way to do everything on this page: get in the car, press **F7**, and click **"+ This car"**.

## Adding a vehicle in `config.lua`

Vehicles are listed by their **spawn name**, the name you'd use with a spawn command:

```lua
Config.Vehicles = {
    ["lspd1"] = {
        Pattern = 1,
        EnvironmentLights = {
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "red",   Extras = {1,3} },
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "blue",  Extras = {2,4} },
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "white", Extras = {3,4} },
        }
    },
}
```

| Field | What it is |
|---|---|
| `Pattern` | The number of the pattern from `Config.Patterns` this vehicle uses. See [Patterns](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Patterns) |
| `EnvironmentLights` | The coloured light cast around the vehicle. Optional; leave it as `{}` for none |

## Extras

ALS flashes lights by turning **vehicle extras** on and off. Extras are numbered parts of the model (usually 1–12), and on emergency vehicles the light bar segments are normally extras.

**Finding which extra is which:**
- Open the in-game editor while sitting in the car. The header shows the extras the car has, for example *"In: lspd1 · extras 1, 2, 3, 4, 7, 8, 9"*.
- In the **Patterns** tab, click a step and toggle its extras. The car shows exactly what each extra lights up.
- Or check the model in OpenIV, or the vehicle's documentation.

> ALS only switches off extras that are used in a pattern. Cosmetic extras, such as push bars, are left as they are.

## Environment lights

Environment lights cast coloured light onto the ground and nearby walls, so a flashing car lights up its surroundings at night. Each one glows **while any of its extras are on**.

| Field | What it is | Example |
|---|---|---|
| `Bone` | The part of the car the light comes from | `"extra_1"`, `"siren1"`, `"bodyshell"` |
| `Offset` | Metres to move the light from the bone: **right, forward, up** | `vector3(0.0, -1.5, 0.8)` |
| `Color` | `red`, `blue`, `green`, `amber` or `white` | `"blue"` |
| `Extras` | The light glows while any of these extras are on | `{2,4}` |

### Choosing a bone
- `extra_1`, `extra_2`, … sit where each extra is, which is usually right on the light bar. This is the easiest choice.
- `siren1` to `siren20` are the light positions on many emergency models.
- `bodyshell` or `chassis` are the centre of the car. Use an offset to move the light from there.
- `headlight_l`, `taillight_r` and similar are also available.

In the editor, the **Bone** box suggests only bones that exist on the car you're in, and the selected light shows as a **glowing marker** on the car so you can see where it sits.

If a bone doesn't exist on the model, that light is skipped. Turn on `Config.EnableDebugging` to get a console message when this happens.

### Tips
- One light per colour per side usually looks best. For example, red over the left of the bar and blue over the right, each tied to the extras on that side.
- Use the offset to push light out in front of or behind the car, for example `vector3(0.0, 2.5, 0.5)` for in front.
- Light is drawn from the bone's position each frame, so it follows the car as it moves and turns.

## See also
- [Patterns](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Patterns) – make the extras flash
- [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor) – do all of this in game
