<html>
<body>
<!--StartFragment--><html><head></head><body><h1>In-Game Editor</h1>
<p>The editor lets you set up vehicles and patterns <strong>while in game</strong>, see the changes on your car as you make them, and save them for every player. No server restart is needed.</p>
<p><strong>Open it:</strong> press <strong>F7</strong> or type <code>/alseditor</code>.
You need editor access. See <a href="https://claude.ai/chat/Editor-Permissions">Editor Permissions</a>.</p>
<blockquote>
<p>💡 Sit in the vehicle you want to edit before opening the editor. Most tools, such as the bone list, light markers and step preview, work on the car you're in.</p>
</blockquote>
<hr>
<h2>Vehicles tab</h2>
<h3>Adding a vehicle</h3>
<ul>
<li><strong>+ This car</strong> adds the car you're sitting in by its spawn name. It's greyed out if the car is already listed.</li>
<li><strong>+ New</strong> adds a car by typing its spawn name (letters, numbers, <code>-</code> and <code>_</code>).</li>
<li>Pick a vehicle from the drop-down to edit it. The car you're in is marked <em>(this car)</em>.</li>
</ul>
<h3>Vehicle settings</h3>

Setting | What it does
-- | --
Model | The spawn name. Rename it here
Delete | Removes the vehicle from ALS
Flash pattern | Which pattern the vehicle uses. Edit pattern jumps to it in the Patterns tab


<hr>
<h2>Live preview</h2>
<p>Every change shows on your car straight away, but <strong>only you see it</strong> until you press Save. Closing the editor or pressing Revert puts things back to the last save.</p>
<p>If another admin saves while you have unsaved changes, you'll get a message. <strong>Revert</strong> loads their changes; <strong>Save</strong> keeps yours.</p>
<h2>Where saves go</h2>
<ul>
<li>Saves are written to <strong><code>data/als_data.json</code></strong> in the ALS folder. From then on, they're used <strong>instead of</strong> <code>Config.Vehicles</code> and <code>Config.Patterns</code> in <code>config.lua</code>.</li>
<li>Every save also writes <strong><code>data/als_config_export.lua</code></strong>, which is the same setup in <code>config.lua</code> format. <strong>Copy as Lua</strong> shows the same thing in game.</li>
<li>To go back to <code>config.lua</code>: delete <code>data/als_data.json</code>, or run <code>als_reset</code> in the server console, then restart ALS.</li>
</ul>
<blockquote>
<p><strong>Tip:</strong> once you're happy with your setup, paste the export into <code>config.lua</code> so it's backed up with the rest of your config.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># In-Game Editor

The editor lets you set up vehicles and patterns **while in game**, see the changes on your car as you make them, and save them for every player. No server restart is needed.

**Open it:** press **F7** or type `/alseditor`.
You need editor access. See [[Editor Permissions](https://claude.ai/chat/Editor-Permissions)](Editor-Permissions).

> 💡 Sit in the vehicle you want to edit before opening the editor. Most tools, such as the bone list, light markers and step preview, work on the car you're in.

---

## Vehicles tab

### Adding a vehicle
- **+ This car** adds the car you're sitting in by its spawn name. It's greyed out if the car is already listed.
- **+ New** adds a car by typing its spawn name (letters, numbers, `-` and `_`).
- Pick a vehicle from the drop-down to edit it. The car you're in is marked *(this car)*.

### Vehicle settings
| Setting | What it does |
|---|---|
| **Model** | The spawn name. Rename it here |
| **Delete** | Removes the vehicle from ALS |
| **Flash pattern** | Which pattern the vehicle uses. **Edit pattern** jumps to it in the Patterns tab |

### Environment lights
Click **+ Add light**, then set:
| Field | What it does |
|---|---|
| **Bone** | Where the light comes from. The suggestions only list bones your car has |
| **Offset** | Moves the light from the bone, in metres: right, forward, up |
| **Colour** | Red, blue, green, amber or white |
| **Glows when any of these extras are on** | Click the extra numbers. Brighter numbers are extras that exist on your car |

**Click a light's card** to select it. A **glowing marker** appears on your car at that light's position, so you can line it up. **Copy** duplicates a light and **Remove** deletes it.

See [[Vehicle Setup](https://claude.ai/chat/Vehicle-Setup#environment-lights)](Vehicle-Setup#environment-lights) for tips.

---

## Patterns tab

- Pick a pattern from the drop-down. **+ New** makes a blank one and **Duplicate** copies the current one.
- **Flash delay** sets how long each step lasts, in milliseconds.
- **Delete** removes the pattern. It's disabled while a vehicle still uses the pattern.
- The page lists which vehicles use the pattern. Changes affect all of them.

### Steps
Each stage (Primary, Secondary, Warning) has its own list of steps.
- **+ Step** adds a step.
- Click the **extra numbers** in a step to turn them on or off for that step.
- **↑** moves a step up and **✕** removes it.

### Step preview
**Click a step, or an extra in it, and that step is held steady on your car**, so you can see exactly what it lights up. The step is highlighted in amber, and the bar at the top says *"Showing on car: Primary step 2"*.

- Changing the extras updates the car right away.
- **▶ Play pattern** goes back to normal flashing.
- The preview also stops when you use the S-1, S-2 or S-3 test buttons, switch patterns, leave the [Patterns](https://claude.ai/chat/Patterns) tab, Revert or close the editor.

See [Patterns](Patterns) for how patterns work and some ideas.

---

## Bottom bar

| Button | What it does |
|---|---|
| **S-1 WRN / S-2 SEC / S-3 PRIM** | Turns that stage on or off on your car, so you can test without closing the editor. Amber = on |
| **Revert** | Throws away unsaved changes and goes back to the last save |
| **Copy as Lua** | Shows your setup as `config.lua` code you can copy |
| **Save** | Saves to the server and updates every player right away |

**Unsaved changes** appears when you've changed something since the last save.

## Header

| Item | What it does |
|---|---|
| **In: model · extras …** | The car you're in and the extras it has |
| **Look around** | Releases the mouse so you can move the camera around your car. The editor fades out; press **F7** to come back |
| **✕** (or **Esc**) | Closes the editor. Unsaved changes are thrown away |

---

## Live preview
Every change shows on your car straight away, but **only you see it** until you press Save. Closing the editor or pressing Revert puts things back to the last save.

If another admin saves while you have unsaved changes, you'll get a message. **Revert** loads their changes; **Save** keeps yours.

## Where saves go
- Saves are written to **`data/als_data.json`** in the ALS folder. From then on, they're used **instead of** `Config.Vehicles` and `Config.Patterns` in `config.lua`.
- Every save also writes **`data/als_config_export.lua`**, which is the same setup in `config.lua` format. **Copy as Lua** shows the same thing in game.
- To go back to `config.lua`: delete `data/als_data.json`, or run `als_reset` in the server console, then restart ALS.

> **Tip:** once you're happy with your setup, paste the export into `config.lua` so it's backed up with the rest of your config.