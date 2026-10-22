<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Vehicle Setup</h1>
<p>A vehicle needs two things to work with ALS:</p>
<ol>
<li>It must be an <strong>emergency vehicle</strong> (vehicle class 18). This is set in the vehicle's <code>vehicles.meta</code>.</li>
<li>It must be <strong>listed in ALS</strong>, either in <code>Config.Vehicles</code> or added with the <a href="https://claude.ai/chat/In-Game-Editor">In-Game Editor</a>.</li>
</ol>
<blockquote>
<p>💡 The <a href="https://claude.ai/chat/In-Game-Editor">In-Game Editor</a> is the easiest way to do everything on this page: get in the car, press <strong>F7</strong>, and click <strong>"+ This car"</strong>.</p>
</blockquote>
<h2>Adding a vehicle in <code>config.lua</code></h2>
<p>Vehicles are listed by their <strong>spawn name</strong>, the name you'd use with a spawn command:</p>
<pre><code class="language-lua">Config.Vehicles = {
    ["lspd1"] = {
        Pattern = 1,
        EnvironmentLights = {
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "red",   Extras = {1,3} },
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "blue",  Extras = {2,4} },
            { Bone = "extra_1", Offset = vector3(0.0, 0.0, 0.0), Color = "white", Extras = {3,4} },
        }
    },
}
</code></pre>

Field | What it is
-- | --
Pattern | The number of the pattern from Config.Patterns this vehicle uses. See Patterns
EnvironmentLights | The coloured light cast around the vehicle. Optional; leave it as {} for none


<h3>Choosing a bone</h3>
<ul>
<li><code>extra_1</code>, <code>extra_2</code>, … sit where each extra is, which is usually right on the light bar. This is the easiest choice.</li>
<li><code>siren1</code> to <code>siren20</code> are the light positions on many emergency models.</li>
<li><code>bodyshell</code> or <code>chassis</code> are the centre of the car. Use an offset to move the light from there.</li>
<li><code>headlight_l</code>, <code>taillight_r</code> and similar are also available.</li>
</ul>
<p>In the editor, the <strong>Bone</strong> box suggests only bones that exist on the car you're in, and the selected light shows as a <strong>glowing marker</strong> on the car so you can see where it sits.</p>
<p>If a bone doesn't exist on the model, that light is skipped. Turn on <code>Config.EnableDebugging</code> to get a console message when this happens.</p>
<h3>Tips</h3>
<ul>
<li>One light per colour per side usually looks best. For example, red over the left of the bar and blue over the right, each tied to the extras on that side.</li>
<li>Use the offset to push light out in front of or behind the car, for example <code>vector3(0.0, 2.5, 0.5)</code> for in front.</li>
<li>Light is drawn from the bone's position each frame, so it follows the car as it moves and turns.</li>
</ul>
<h2>See also</h2>
<ul>
<li><a href="https://claude.ai/chat/Patterns">Patterns</a> – make the extras flash</li>
<li><a href="https://claude.ai/chat/In-Game-Editor">In-Game Editor</a> – do all of this in game</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Vehicle Setup

A vehicle needs two things to work with ALS:
1. It must be an **emergency vehicle** (vehicle class 18). This is set in the vehicle's `vehicles.meta`.
2. It must be **listed in ALS**, either in `Config.Vehicles` or added with the [[In-Game Editor](https://claude.ai/chat/In-Game-Editor)](In-Game-Editor).

> 💡 The [[In-Game Editor](https://claude.ai/chat/In-Game-Editor)](In-Game-Editor) is the easiest way to do everything on this page: get in the car, press **F7**, and click **"+ This car"**.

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
| `Pattern` | The number of the pattern from `Config.[Patterns](https://claude.ai/chat/Patterns)` this vehicle uses. See [Patterns](Patterns) |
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
- [[Patterns](https://claude.ai/chat/Patterns)](Patterns) – make the extras flash
- [[In-Game Editor](https://claude.ai/chat/In-Game-Editor)](In-Game-Editor) – do all of this in game