At this time, users can create as many different patterns as they want. One downfall currently in early development is that there are only two flashes. This limits the customization of the ELS flash patterns. I plan to update this in the future. The flash delay will be how quickly the lights flash.

To create a pattern in the configuration file, you can copy and paste the following:<br>
`
[1] = {
        Stages = {
            {Extras = {1, 2, 7}}, -- First Flash
            {Extras = {3, 4, 9}}  -- Second Flash
        },
        FlashDelay = 250
    }
`
<br><br>
Personally to create patterns, I will go in game, spawn the vehicle, and use something like vMenu to enable/disable the extras and find which order I prefer the extras to flash in.
<br>
<hr>
Below is an example of a configuration file:<br>
![](https://github.com/Abel-Gaming/Advanced-Lighting-System/blob/main/Media/Screenshot%202024-05-08%20015912.png?raw=true)