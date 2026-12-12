# Walk-up prompts and compass markers

*Show "R  Do something" when a player walks up to a spot, and point the way with a compass marker.*

FSCore's walk-up prompts are the little **R  Buy fuel** / **R  Open locker** labels players see all over the map. Your mod can add its own, anywhere, in a few lines.

## Add a prompt

Register it on **every player's machine** (and the host). Prompts are drawn and pressed on the player's own machine:

```lua
local core = MyMod.fscore()
if core ~= nil and core.Interaction ~= nil and not MyMod.hooked.prompt then
    core.Interaction.registerPoint({
        id       = "mymod_wishing_well",        -- start with your mod's name
        modId    = MyMod.MOD_NAME,
        x = 512.4, y = 92.0, z = -230.8,        -- world position (stand there and type fscCoords in the console)
        radius   = 2.0,                         -- metres
        prompt   = "Toss a coin in the well",   -- shown as "R  Toss a coin in the well"
        callback = function(userId)
            MyMod.requestWish()                 -- runs on the machine of the player who pressed R
        end,
    })
    MyMod.hooked.prompt = true
end
```

- The key is **R** (FSCore's interact key everywhere). Give `key = 0` to make an **information-only** prompt with no key.
- **The callback runs on the player's own machine.** To pay, give items or XP, send your own event to the server first. See [Multiplayer](14-integration.md). The [Lemonade Stand](17-examples.md) does exactly this.

## Change or remove it

```lua
core.Interaction.setPrompt("mymod_wishing_well", "The well is dry today")
core.Interaction.setPointActive("mymod_wishing_well", false)   -- hide it for now
core.Interaction.unregisterPoint("mymod_wishing_well")
core.Interaction.unregisterAllForMod(MyMod.MOD_NAME)           -- all of yours at once
```

## Point the way: a compass marker

FSCore's compass bar at the top of the screen can show your spot (on this player's screen):

```lua
if core.Compass ~= nil then
    core.Compass.addMarker("mymod_wishing_well", {
        x = 512.4, z = -230.8,
        label = "Wishing Well",
        style = "diamond",          -- tick, diamond, triangle, circle, square or chevron
    })
end
-- later: core.Compass.removeMarker("mymod_wishing_well")
```

## Finding coordinates

Walk to the spot in game, open the console and type `fscCoords`, or read the position from GIANTS Editor. Map makers: put your prompts at the map's own buildings. For prompts that **follow** something (a vehicle, an animal), register them as the player opens your feature, like the Lemonade Stand does from the F9 menu.

---

[All pages](README.md) · Also on [fscore.gg/modders/interaction](https://fscore.gg/modders/interaction/)
