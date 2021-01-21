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
ItemJoin-v5.1.1-SNAPSHOT
</p>

## Changelog

**Added:**
* Support for Minecraft 1.16.5.
* `RETURN_SWITCH` to the Clear Items Options.
  * If you define a set of worlds to clear items from when switching worlds if you have this option enabled and players return to a world where items are not cleared their inventory will be restored.
* `map-id` is back.
  * You can now specify a map id for a custom map but leaving this undefined will allow ItemJoin to select a map id to use by itself.
  * Only define this if you know what you are doing or experience conflicts with another plugin.
* Vanilla Map ID's
  * If you do not define a custom-map-image the `map-id` defined will now select the defined VANILLA map (or canvas rendered by another plugin).
* Definable NBT Properties.
  * You can now define `properties` for each of your custom items.
  * You can define a single property or a list of properties separated by a comma.
  * Format is `Identifier:Value` and for clarification, these are called NBTTags.
  * Example; `properties: 'TranslatableDisplayName:&aUltra &cItem, Slot:33'`
  * This will add `TranslatableDisplayName` with the String value `&aUltra &cItem` and add `Slot` with the Integer value 33`.
  * This is mainly useful for implementing features from other plugins.
* Purge `first-commands`
  * The purge command now supports the `first-commands` table.
* `first-join` trigger to the active commands in the config.yml.
* `Region-Access` trigger.
  * Gives the item when entering a specified region and removes it when exiting.
  * Note: Defining Both `Region-Enter, Region-Leave` will do nothing as you should use this new trigger instead.
* `Region-Egress` trigger.
  * Gives the item when leaving a specified region and removes it when entering.
* [Citizens](https://www.spigotmc.org/resources/citizens.13811/) Support
  * Items are now only given to real players instead of being given to Citizens.

**Fixed:**
* Major skull item changes, resolved Mojang API Authentication.
* Bug with legacy skull items.
* Bug with crafting items incorrectly dropping when `death-drops` were defined.
* WorldGuard bug fix.
* Vault bug fix.
* Consumable item bugs.
* Async bug fixes.
* Bugfix with ItemJoin Commands.
* Fixed Protocol Handlers.
* `inventory-modify` itemflag now properly blocks Creative mode shift+click to DESTROY items.
* Disposable fixes.
* Overwrite fixes.
* Synchronized Item Commands.


**Changed:**
* `Count-lock` now supports Arrows when using a Bow or Crossbow.
* `Count-lock` now supports consumable items.
* `item-store` now supports brewing stands.
* `table` is now redefined as `database` in the config.yml.
* `/itemjoin autoupgrade` is now defined as `/itemjoin upgrade`



**Removed:**
* ...