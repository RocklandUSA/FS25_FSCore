# For map makers

*Make your map FSCore-ready without writing a single line of Lua: a layout file, and objects FSCore finds by name.*

Map makers don't need Lua. Two things make a map **FSCore-ready**: a **layout file** that sets FSCore up on your map by itself, and **object names** FSCore recognises.

## 1. A layout: FSCore sets itself up on your map

A layout holds where FSCore's NPCs, stores, kiosks, ATMs, job boards, zones, building lots and community projects stand on your map, plus your recommended settings. With a layout, a player starts a new save on your map and **everything is already in place**.

**Make one in game:**

1. Load your map with FSCore on a new save.
2. Set FSCore up the way you want with the admin tools (Admin Hub > Map Audit helps you find every spot).
3. Export: **Admin Hub > Map Audit > MAP PRESET > EXPORT**, or type `fscLayoutExport` in the console.
4. The file is saved as `modSettings/FSCore/layouts/<mapId>.xml` (sometimes with `<mapId>.payroll.xml` and `<mapId>.licenses.xml` next to it). Type `fscLayoutInfo` to see your map's exact id.

**Ship it** inside your map mod, in this exact folder:

```text
FS25_YourMap.zip
  modDesc.xml
  ...
  fscore/
    layouts/
      <mapId>.xml
      <mapId>.payroll.xml      (if the export made one)
      <mapId>.licenses.xml     (if the export made one)
```

FSCore looks in every active mod for `fscore/layouts/<mapId>.xml`. Or ship it as a tiny separate **FSCore Map Connector** mod (data only, no scripts) so players who don't use FSCore aren't affected. **Send us your export [on Discord](https://discord.gg/xd9B6uSEjV) and we'll make the connector for you.**

- A layout is applied **once**, on a **brand-new save**. Existing saves are never changed.
- A server owner's own file in `modSettings/FSCore/layouts/` always wins over yours.

## 2. Names FSCore finds by itself

FSCore scans the map for objects by their **node names** in GIANTS Editor. Use these words in your names and FSCore puts them to work:

| Name contains | FSCore makes it |
|---|---|
| `atm`, `cashpoint`, `bankomat` | a working ATM |
| `trashcan`, `trashbin`, `dumpster`, `garbagecan`, `litterbin`, `wastebin`, `recyclebin` | a bin players can search for finds |
| `vendingmachine` | a vending machine |
| `mailbox`, `letterbox`, `postbox` | a mail stop for Shiftit postal routes |

**Tip:** a dumpster only joins a refuse route when the truck can drive straight at it. Leave a clear lane in front of it: no wall, fence, tree or drop.

## 3. Keep your map's own characters

FSCore's **Remove Map NPCs** setting (on by default) hides a map's built-in characters, because FSCore brings its own NPCs. It never removes buildings, vehicle selling points or anything building-sized. To keep a **decorative** character, give its node the user attribute **`fscoreNpc`** (any value) in GIANTS Editor.

## 4. Your server logo

Put `fscoreServerLogo.dds` in your map's folder and FSCore shows it on its arrival screen.

---

[All pages](README.md) · Also on [fscore.gg/modders/map-makers](https://fscore.gg/modders/map-makers/)
