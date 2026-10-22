# Patterns

A **pattern** decides how a vehicle's lights flash. Each vehicle uses one pattern, and many vehicles can share the same pattern.

## How a pattern works

A pattern has **three stages**, which match the three light keys:

| Stage | Key | Panel |
|---|---|---|
| `Warning` | J | S-1 |
| `Secondary` | K | S-2 |
| `Primary` | Q | S-3 |

Each stage is a list of **steps**. A step turns on a set of extras for one **flash delay**, then turns them off and moves to the next step. After the last step it starts again from the first.

```lua
Config.Patterns = {
    [1] = {
        Primary = {
            {Extras = {1,2}}, -- step 1: extras 1 and 2 on
            {Extras = {3,4}}, -- step 2: extras 3 and 4 on
        },
        Secondary = {
            {Extras = {1}},
            {Extras = {4}},
        },
        Warning = {
            {Extras = {7,9}},
            {Extras = {8}},
        },
        FlashDelay = 250 -- milliseconds per step
    },
}
```

With this pattern, Primary alternates 1+2 → 3+4 → 1+2 … every quarter of a second.

## Running stages together
Stages can run at the same time. When they do, each step shows **every extra that any running stage wants on**. For example, with Primary on step 1 (`{1,2}`) and Warning on step 1 (`{7,9}`), extras 1, 2, 7 and 9 are all on.

## Flash delay
- `FlashDelay` is in **milliseconds** and applies to every stage in the pattern.
- 150–300 ms feels like a normal emergency flash. Lower is faster.
- The editor allows 30–5000 ms.

## Pattern ideas

**Wig-wag (left/right alternate):**
```lua
Primary = {
    {Extras = {1}},
    {Extras = {2}},
},
FlashDelay = 200
```

**Double flash each side:** an empty step `{}` makes a short gap.
```lua
Primary = {
    {Extras = {1}}, {Extras = {}}, {Extras = {1}}, {Extras = {}},
    {Extras = {2}}, {Extras = {}}, {Extras = {2}}, {Extras = {}},
},
FlashDelay = 90
```

**Steady burn plus flash:** put the steady extra in every step.
```lua
Secondary = {
    {Extras = {5, 1}},
    {Extras = {5, 2}},
},
```

**Slow amber warning:**
```lua
Warning = {
    {Extras = {7, 9}},
    {Extras = {8}},
},
FlashDelay = 400
```

## Editing patterns in game
The **Patterns** tab of the [In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In-Game-Editor) does all of this with clicks:
- **Click a step**, or an extra in it, to hold that step steady on your car while you edit.
- **▶ Play pattern** goes back to normal flashing so you can see the result.
- **+ Step**, **↑** and **✕** add, move and remove steps.
- The editor shows which vehicles use the pattern. Changes affect all of them.

## Good to know
- A pattern can't be deleted in the editor while a vehicle still uses it, and you always need at least one pattern.
- Each vehicle's pattern is the same for every player. When a driver turns their lights on, the pattern is stored on their car, so everyone sees the same thing.
