# Skills, XP and levels

*Give XP in FSCore's nine skills, read levels and titles, and unlock things at a level.*

FSCore tracks nine skills for every player. Players level up, earn titles and unlock perks. Your mod can give XP for its own activities, and check levels.

## The nine skills

| Skill id | For |
|---|---|
| `agronomy` | fields and crops |
| `husbandry` | animals |
| `forestry` | trees and wood |
| `logistics` | hauling, deliveries, clean-up |
| `mechanical` | repairs and machines |
| `business` | buying, selling, trading |
| `community` | helping the town and other players |
| `angling` | fishing |
| `mining` | the mine |

## Give XP (server)

```lua
local core = MyMod.fscore()
if g_server ~= nil and core ~= nil and core.Reputation ~= nil then
    core.Reputation.addXP(userId, "husbandry", 10)
    core.Reputation.flush()   -- optional: show it on the player's phone right away
end
```

FSCore handles everything else: level-up messages, titles, perks, the player's own XP bonus and the server's XP multiplier. Be fair: keep your XP in line with FSCore's own jobs, so players can't level up just by using your mod.

## Read levels (any machine)

```lua
local rep = core.Reputation
local level = rep.getLevel(userId, "husbandry")              -- 1 to 20 (25 from FSCore 1.1)
local title = rep.getTitle(userId, "husbandry")              -- their highest title in that skill (nil = none yet)
if rep.hasMinLevel(userId, "husbandry", 5) then
    -- unlocked!
end
```

`hasMinLevel` returns `false` for a player who hasn't made their FSCore profile yet.

## React to a level-up (server)

```lua
core.subscribe("REPUTATION_LEVEL_UP", function(data)
    if data == nil or data.skill ~= "husbandry" then return end
    -- data.userId reached data.newLevel (data.title is their new title)
end, MyMod)
```

To lock a store item behind a level, use `minSkill` / `minLevel` in [Stores](05-store.md).

---

[All pages](README.md) · Also on [fscore.gg/modders/skills](https://fscore.gg/modders/skills/)
