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
ItemJoin-v5.2.3-SNAPSHOT
</p>

## Changelog

**Added:**
* Support for Minecraft 1.17.1.
* Support for 1.17+ remapped and non-remapped dev jars.
* `disabled-worlds` to custom items.
  * You can now specify specific worlds to disable instead of specifying worlds to enable.
* JSON Text for message item command executor.
  * This acts exactly the same as JSON Books except now it works for the message item command executor.
* Support for [NickAPI](https://www.spigotmc.org/resources/nickapi-advanced-nickapi-1-8-1-17.26013/).
  * Fixes bugs that may occur if a player is nicked with this plugin.
* hide-flags itemflag.
  * An item with this itemflag will have all its enchantments, attributes, unbreakable tag, etc hidden.
  * This was formerly known as the `hide-attributes` itemflag.
* Updated SkinsRestorer API to support the latest version.
* Updated ChestSort API to support the latest version.
* Updated the `/itemjoin help` messages to JSON hoverable and clickable text.

**Fixed:**
* SQL Bugfixes.
* Protocol bugfix.
* Packet bugfix.
* Async bugfix.
* In-Game Menu bugfix.
* un-equip/on-equip bugfixes.
* Query command permissions bugfix.
* RANDOM_LIST/RANDOM_SINGLE bugfix.
* Skull-Textures containing URL bugfix.
* GeyserMC bugfix.
* Magma bugfix.
* TPS Leak bugfix.
* Item-Repairable bugfix.
  * A Grindstone was able to repair an item with this itemflag despite being blocked.
* Commands permission bugfix
  * Denying permission for all commands including `itemjoin.use` would cause the plugin to break.
* ExploitFixer solution.
  * If you use ExploitFixer and you have `itemsfix` enabled in their config.yml, ItemJoin will now scream at you until you disable it ...


**Changed:**
* Using Legacy Materials now throws a soft exception and info messages.
  * If you use a numerical item id and/or data values instead of the proper string name in Minecraft 1.13+ it causes a major lag spike when these materials are attempted to be cached causing a drop in TPS.
  * These values should not be used in Minecraft 1.13+ so please use proper formatting.
  * Minecraft versions below 1.13 will remain unaffected and will benefit from numerical ids.
* Altered Bungeecord support.
  * ItemJoin-Bungee has been renamed to CloudSync and contains many fixes so ItemJoin has been updated to reflect this.
  * The old ItemJoin-Bungee version will not function with this version of ItemJoin.
* hide-attributes itemflag.
  * This flag used to hide all tags and enchantments, etc.
  * This itemflag now only hides attribute tags such as armor points and attack speed.


**Removed:**
* ...