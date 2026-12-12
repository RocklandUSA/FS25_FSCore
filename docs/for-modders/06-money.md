# Money: pay and charge players

*Use FSCore's wallets: cash in the pocket, a personal bank account and the farm account.*

FSCore gives every player **cash** (in the pocket), a **personal bank account**, and access to their **farm's account**. Your mod can pay into them, charge them and check balances.

## The three accounts

| Account | Meaning |
|---|---|
| `"cash"` | money in the player's pocket |
| `"personal"` | the player's own bank account (the default) |
| `"farm"` | the player's farm account (the game's farm money) |

## Pay a player (server)

```lua
local core = MyMod.fscore()
if g_server ~= nil and core ~= nil and core.Economy ~= nil and core.Economy.isAvailable() then
    core.Economy.deposit(userId, 150, "cash", "Sold 3 horseshoes")
end
```

The text (`"Sold 3 horseshoes"`) appears in the player's transaction history on the FSCore phone.

## Charge a player (server)

Check first, then take:

```lua
local eco = core.Economy
local canPay, balance = eco.canAffordFrom(userId, 250, "personal")
if canPay then
    eco.withdraw(userId, 250, "personal", "Horse riding lesson")
else
    -- tell them they're short (see Phone texts)
end
```

## Check a balance (any machine)

```lua
local cash = core.Economy.getBalance(userId, "cash")
```

## Important

- **Pay and charge on the server only.** A player's machine can't move money: `deposit` and `withdraw` there only send a request, and the server refuses it for normal players. Have the player's machine send your own event, and move the money when it arrives on the server. See [Multiplayer](14-integration.md).
- Amounts are **whole dollars from 1 to 10,000,000**.
- Only use real user ids (from `core.Identity.getLocalUserId()` or `core.AdminAuth.connectionUserId(connection)`). An id FSCore has never seen gets a brand-new wallet.
- `core.Economy.INTEGRATION_VERSION` is `1`. These four functions (`deposit`, `withdraw`, `getBalance`, `canAffordFrom`) are a **frozen contract**: they keep working in every future FSCore version.

---

[All pages](README.md) · Also on [fscore.gg/modders/money](https://fscore.gg/modders/money/)
