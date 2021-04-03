![](https://i.imgur.com/7rOdaq5.png)
---

<p align="center">
These are the changes in the latest versions of the snapshots and are pending official release.
If you are interested in testing the latest snapshot and giving some feedback, test it here; <a href="http://ci.craftationgaming.com/job/ItemJoin/">Jenkins Server</a>
Looking to provide feedback, let me know on <a href="https://github.com/RockinChaos/ItemJoin/issues">GitHub</a> or <a href="https://discord.gg/D5FnJ7C">Join Our Discord Server</a>.
</p>

<p align="center">
<b>Notice:</b> This changelog is constantly changing so each new snapshot released will reflect additional information appearing in the changelog. If you don't see something you wanted to be added it likely means I have not completed it yet and does <b>not</b> mean it will not be added when the official release is ready.
</p>

<p align="center">
ItemJoin-v5.2.2-SNAPSHOT
</p>

## Changelog

**Added:**
* `Database.prefix` to the config.yml.
  * You can now change the default `ij_` prefix for tables in your SQLite/MySQL database.
  * Do note, changing this does not transfer existing data.
* `%player_hit%` placeholder.
  * This placeholder is specifically for item commands where a player is damaged such as `on-hit`.
* Support for [ItemJoin-Bungee](https://github.com/RockinChaos/ItemJoin-Bungee).
  * You can now execute any BungeeCord command as the executing item commands player via `bungee:` 
  * Example (A friends plugin found on spigot); 
```
  example-item:
    id: DIAMOND
    slot: 0
    interact:
      - 'bungee: friends'
```
* `teleport` itemflag for Arrows.
  * Teleport Arrows, adding this itemflag will make it so the player is teleported to the arrows' landing location when fired by a BOW or CROSSBOW.
  * If you want to add an [effect](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html) you can add `teleport-effect: ENDER_SIGNAL` to the arrow item and it will be displayed when the arrow lands at its landing location.
  * If you want to add a [sound](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) you can add `teleport-sound: ENTITY_ENDERMAN_TELEPORT` to the arrow item and it will be played when the arrow lands at its landing location.
  * Example, (this works with ARROW and TIPPED_ARROW);
```
  example-item:
    id: ARROW
    slot: 0
    itemflags: teleport
    teleport-sound: ENTITY_ENDERMAN_TELEPORT
    teleport-effect: ENDER_SIGNAL
```
* `death-keep` itemflag.
  * Retains the custom item on-death so it will exist in the player's inventory upon respawn.
* Dynamic pages for `/itemjoin list`
  * If you have a lot of items (exceeding 15 items) there will now be multiple `/itemjoin list` pages so they do not get cut-off.

**Fixed:**
* Bugfix for the `RETURN` config option.
* Bugfix for `inventory-close` itemflag on Crafting slots.
* Bugfix for crafting items being given with an open inventory resulting in duplication.
* Performance increases, item commands, and item animations are now run aSync.
* WorldGuard bug fixes.
  * If the user logs out and is teleported outside/inside a region while offline the items will still be given/removed.
* `/ij upgrade` command now has its permission `itemjoin.upgrade` properly defined.
* Crafting alias'
  * `C[1]`, `C(1)`, and `CRAFTING(1)` now function as alternative alias' to `CRAFTING[1]`
* UI Bugfix, not being able to create or save custom items on Legacy Minecraft.

**Changed:**
* Slot requirement has been removed.
  * If a slot is not defined for an item it will default to `Arbitrary`.
  * If the `Arbitrary` slot is defined in the `/ij menu` then it will not be saved to the items.yml since it automatically defaults.
  * This officially makes it so the only requirement to create a custom item is to define an `id` (material) and it will be given.
* Enabled-Worlds now defaults to ALL or GLOBAL if not defined.
  * If the enabled-worlds is set to ALL or GLOBAL in the `/ij menu` then it will not be saved to the items.yml since it automatically defaults.
* First-Join/First-World/First-Life/IP-Limits logic.
  * If these triggers were removed from an item after they were given to a player they would still function instead of having their database data ignored.
  * If a player gets an item under these conditions and then the condition is removed from the item, it will now correctly be given again.
* `use-cooldown` now supports the placement of blocks and entities.
  * Example, If an item material is set to be a BOAT and you add a `use-cooldown` then the boat can only be placed into the water when the cooldown is complete.
* `on-hit` item commands now support Projectiles.
  * Examples; `ENDER_PEARL`, `EGG`, `FISHING_ROD`



**Removed:**
* Hikari
  * Absolutely the worst API for handling SQLite and MySQL.
  * I wrote my own method and implemented it so there are now some major database performance increases and bug fixes.