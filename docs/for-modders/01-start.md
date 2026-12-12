# Quick start: your first FSCore-compatible mod

*Ten minutes from an empty folder to a mod that talks to FSCore - and still works without it.*

FSCore is a free **super mod** for Farming Simulator 25: a backpack, money in your wallet and bank, skills and XP, a phone, stores, jobs, walk-up prompts, an F9 radial menu and much more. Every one of those is an **engine** your mod can plug into.

When your mod plugs in, FSCore players get more to do - and your mod gets FSCore's players. **Free, and you keep your mod.**

## What you need

- Farming Simulator 25 and **FSCore** from [ModHub](https://www.farming-simulator.com/mod.php?mod_id=364584&title=fs2025) or our [download page](https://fscore.gg/get/).
- A text editor. **VS Code** is free and great for Lua.
- Basic FS25 modding: a mod is a folder (or zip) with a `modDesc.xml` and your scripts.

> **Never coded before?** Start with the [Lemonade Stand example](17-examples.md). It is a complete, working mod with comments on every line that matters. Copy it, rename it, change it.

## Step 1: the mod folder

```text
FS25_MyFirstFSCoreMod/
  modDesc.xml
  icon_myMod.dds           <- your mod icon (see "FSCore compatible")
  scripts/
    MyMod.lua
```

## Step 2: modDesc.xml

```xml
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<modDesc descVersion="117">
    <author>Your Name</author>
    <version>1.0.0.0</version>
    <multiplayer supported="true"/>
    <title><en>My First FSCore Mod</en></title>
    <description><en><![CDATA[Works with FSCore - fscore.gg]]></en></description>
    <iconFilename>icon_myMod.dds</iconFilename>
    <extraSourceFiles>
        <sourceFile filename="scripts/MyMod.lua"/>
    </extraSourceFiles>
</modDesc>
```

**Don't** add FSCore under `<dependencies>` unless your mod is useless without it. Then players who don't have FSCore can still use your mod, and you reach everyone.

## Step 3: find FSCore

FSCore puts its whole public API in one place: **`g_currentMission.FSCore`**. Every engine hangs off it: `.Inventory`, `.Economy`, `.Reputation`, `.Services`, `.Interaction`, `.Radial`, `.Phone` and so on.

```lua
MyMod = {}
MyMod.MOD_NAME = g_currentModName
MyMod.MOD_DIR  = g_currentModDirectory

--- FSCore's API, or nil when FSCore is not installed
function MyMod.fscore()
    if g_currentMission == nil then return nil end
    return g_currentMission.FSCore
end
```

## Step 4: plug in once, from update()

Mods load in **any order**, and some FSCore engines appear a moment after the map loads (the F9 menu, for example). So don't plug in from `loadMap`. Check in `update()` and plug in each engine **once**, as soon as it is there:

```lua
MyMod.hooked = {}

function MyMod:loadMap(name)
    MyMod.hooked = {}
end

function MyMod:update(dt)
    local core = MyMod.fscore()
    if core == nil or not core.isReady() then return end   -- no FSCore (yet): do nothing

    if not MyMod.hooked.hello then
        print("[MyMod] FSCore " .. core.getVersion() .. " found - hello!")
        MyMod.hooked.hello = true
    end
end

function MyMod:deleteMap()
    MyMod.hooked = {}   -- FSCore forgets all registrations when the map closes
end

addModEventListener(MyMod)
```

## Step 5: test it

1. Zip the **contents** of the folder (modDesc.xml at the top of the zip) as `FS25_MyFirstFSCoreMod.zip`.
2. Put it in your mods folder next to `FS25_FSCore.zip`.
3. Start a save with both mods ticked. Open `log.txt` (Documents/My Games/FarmingSimulator2025) and look for `[MyMod] FSCore 1.0.0.4 found - hello!`
4. Now untick FSCore and load again. Your mod must load **without a single error**.

## Next

- Read the [golden rules](02-golden-rules.md): six short rules that keep your mod working in multiplayer.
- Pick an engine from the menu: [backpack items](04-inventory.md), [stores](05-store.md), [money](06-money.md), [walk-up prompts](08-interaction.md), [F9 menu](09-radial-menu.md) and more.
- Make it official with the [FSCore Compatible icon template](18-branding.md).

---

[All pages](README.md) · Also on [fscore.gg/modders/start](https://fscore.gg/modders/start/)
