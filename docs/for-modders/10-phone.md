# Phone texts and notifications

*Text a player on their FSCore phone, or pop a notification - from your mod.*

Every FSCore player carries a phone. Your mod can **text** them (it lands in Messages like a text from a person) or show a quick **notification**.

## Send a text (server)

```lua
local core = MyMod.fscore()
if g_server ~= nil and core ~= nil and core.Phone ~= nil then
    core.Phone.sendSystemText("fsc_sys_mymod", "Wishing Well", userId, "Your wish came true: +$50!")
end
```

- The **sender id must start with `fsc_sys_`**. Add your mod's name after it.
- The **sender name** is what the player sees as the contact (`"Wishing Well"`).
- Texts are saved in the player's phone, and a player who is offline gets them at their next login.

## Show a notification

```lua
-- on a player's machine: shows on that player's screen
core.Phone.sendNotification("Wishing Well", "The well is full again.")

-- on the server: to one player ...
core.Phone.sendNotification("Wishing Well", "The well is full again.", nil, userId)
-- ... or to everyone (no user id)
core.Phone.sendNotification("Town news", "The fair opens tomorrow!")
```

## Phone apps (advanced)

`core.Phone.registerApp(appId, { name = "My App", order = 50, module = MyApp })` adds an app to the phone's home screen. Your `module` draws the screen itself: `draw(x, y, w, h)`, `onOpen()`, `onClose()`, `update(dt)`, `handleMouseEvent(...)`. Custom app icons aren't supported yet; apps show a standard tile. For most mods, **texts and notifications are all you need.**

---

[All pages](README.md) · Also on [fscore.gg/modders/phone](https://fscore.gg/modders/phone/)
