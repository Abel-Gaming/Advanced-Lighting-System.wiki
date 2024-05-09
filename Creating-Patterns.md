At this time, users can create as many different patterns as they want. The flash delay will be how quickly the lights flash

To create a pattern in the configuration file, you can copy and paste the following:<br>
`
[1] = {
        Primary = {
            {Extras = {1,4}}, -- First Flash
            {Extras = {2,7}},  -- Second Flash
            {Extras = {3,9}},  -- Third Flash
            {Extras = {2,7}},  -- Fourth Flash
            {Extras = {3,9}},  -- Fifth Flash
        },
        Secondary = {
            {Extras = {4}}, -- First Flash
            {Extras = {3}}, -- Second Flash
            {Extras = {2}}, -- Third Flash
            {Extras = {1}}, -- Fourth Flash
        },
        Warning = {
            {Extras = {}}
        },
        FlashDelay = 250
    },
`
<br><br>
Personally to create patterns, I will go in game, spawn the vehicle, and use something like vMenu to enable/disable the extras and find which order I prefer the extras to flash in.
<br><br>
Below is an example of a configuration file:<br>
![](https://github.com/Abel-Gaming/Advanced-Lighting-System/blob/main/Media/Screenshot%202024-05-09%20182748.png?raw=true)