# Chat commands

*Add your own /commands to FSCore's chat command box.*

FSCore has a chat command box (`/balance`, `/help` and more). Your mod can add its own commands.

## A command that shows information

```lua
local core = MyMod.fscore()
if core ~= nil and core.SlashCommands ~= nil and not MyMod.hooked.command then
    core.SlashCommands.register({
        name        = "well",                                   -- typed as /well
        description = "How full the wishing well is",           -- shown in /help
        phase       = "read",
        aliases     = { "wishingwell" },                        -- optional: /wishingwell works too
        handler     = function(args, userId)
            local coins = core.get("mymod", "coins") or 0
            return "The wishing well holds " .. coins .. " coins."   -- the text shown to the player
        end,
    })
    MyMod.hooked.command = true
end
```

- Register on **every machine** (like everything else).
- `args` holds the words typed after the command: `/well top` gives `args[1] = "top"`.
- **`phase = "read"`** runs on the typing player's own machine. Use it for showing information.
- **`phase = "action"`** runs your handler **on the server** (FSCore sends it there for you) and shows the text you return to the player who typed it. Use it for commands that change something, and check who is asking: FSCore does not limit action commands to admins. There, `userId` is the player's FSCore id (a player who hasn't made an FSCore profile yet shows up as `"farm_<number>"`).

## An admin-only action command

```lua
core.SlashCommands.register({
    name    = "fillwell",
    description = "Admin: fill the wishing well",
    phase   = "action",
    handler = function(args, userId)
        if not MyMod.isAdmin(userId) then return "Admins only." end
        core.set("mymod", "coins", 100)
        return "The well is full."
    end,
})
```

How you decide who is an admin is up to your mod: for example, a list of user ids in your own settings file.

---

[All pages](README.md) · Also on [fscore.gg/modders/chat-commands](https://fscore.gg/modders/chat-commands/)
