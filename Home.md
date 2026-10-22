# ALS – Advanced Lighting System

Welcome to the ALS wiki. **ALS** is an emergency lighting and siren system for FiveM by **Abel Gaming**: flashing extras in patterns, coloured light cast around the vehicle, four siren tones, and an in-game editor, all kept in step for every player.

## Getting started
1. **[[Installation](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Installation)](Installation)** – get ALS running on your server
2. **[[Controls](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Controls)](Controls)** – default keys, commands and the on-screen panel
3. **[[In-Game Editor](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/In%E2%80%90Game-Editor)](In-Game-Editor)** – set up your vehicles without touching code

## Setting up vehicles
- **[[Vehicle Setup](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Vehicle-Setup)](Vehicle-Setup)** – add vehicles and environment lights
- **[[Patterns](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Patterns)](Patterns)** – make the lights flash the way you want
- **[[Sirens](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Sirens)](Sirens)** – siren tones and WM Server Sirens

## Server owners
- **[[Configuration](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Configuration)](Configuration)** – every `config.lua` setting
- **[[Editor Permissions](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Editor-Permissions)](Editor-Permissions)** – control who can use the editor
- **[[Troubleshooting](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Troubleshooting)](Troubleshooting)** – fixes for common problems

## Other
- **[[Changelog](https://github.com/Abel-Gaming/Advanced-Lighting-System/wiki/Changelog)](Changelog)**

---

### How ALS works, in short
Each emergency vehicle has a **pattern**. A pattern has three **stages**: Warning (S-1), Secondary (S-2) and Primary (S-3). Each stage is a list of **steps**, and each step turns on some of the vehicle's **extras** for a short time (the **flash delay**) before moving to the next step. While those extras are on, matching **environment lights** cast coloured light onto the ground and walls around the vehicle.

When a driver turns their lights on, ALS stores that on the vehicle itself, and every player's game times the flashes from the server's shared clock, so everyone sees the same flash at the same moment.