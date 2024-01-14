![](https://i.imgur.com/7rOdaq5.png)
---

<p align="center">
ItemJoin-v6.0.5-SNAPSHOT
</p>

## Changelog

**Added:**
* `dynamic-count` itemflag.
  * Automatically sets the items count back to its original defined stack size defined in the items.yml.
  * The `dynamic` or `animate` itemflag must be enabled for this to function.
  * This was originally a feature by default but now must be specified via this new itemflag.
* `color` option for JSON books.
  * Specify the text and then the color as such; `<text:Hello World!><color:#663e10>`

**Fixed:**
* SkinsRestorer API bugs...
* Hex colors not properly functioning for custom book pages or the `messages` command identifier.

---

<p align="center">
ItemJoin-v6.0.4-SNAPSHOT
</p>

## Changelog

**Added:**
* 1.20.3/1.20.4 Support.
  * Note that old JSON books will likely break!
  * Note that old items with the glowing itemflag will likely break!
* `splittable` itemflag.
  * Items with this itemflag will not allowed to be "split" if their amount is greater than 1.
  * Blocks both right-click splitting and click-dragging.
* `damage` command instance.
  * You can specify the amount of damage (durability) an item takes upon executing the command.
  * If durability hits 0 (or below) it will be automatically removed.
  * Example;
```
  example-item:
    id: DIAMOND_SWORD
    slot: 0
    interact:
      - 'damage: 15'
      - 'message: &cI have lost 15 durability points!'
```
* `on-kill` command executor.
  * Executes the command set upon killing a Player.
  * Example;
```
  example-item:
    id: IRON_SWORD
    slot: 0
    on-kill:
      - 'message: &aYou killed a player!'
```

**Fixed:**
* Null check bug fixes for Legacy Minecraft.
* Java 8 support.
  * Some newer methods were accidentally implemented resulting in errors in Java 8.
* Death-drops bugfix with multi-slots.
* Major recipe bug that caused a server crash.
  * Typically only occurred if you had an item with the `vanilla` itemflag defined and tried to craft items.
* Implemented fall-back toggle messages into the lang.yml files.
  * Furthermore the plugin prefix has been removed from custom toggle messages that are defined per-item.
* CheckforUpdates bugfix.
  * Just wasn't working, accidentally hard-coded instead of checking config.yml.
* GameProfiles/PlayerProfiles are now properly cached.
* Auto Chat-Tab-Completion for the upgrade command. Was still set to autoupdate which no longer exists.


**Changed:**
* `enchantment:` and `enchantments:` are now acceptable on an item.
  * Previously only `enchantment:` would function.
* `/itemjoin dump` has been switched to a self-hosted paste alternative.
  * Pastebin has been dropped, mainly because of it being blocked in quite a few regions.
* Relocated ChaosCore package to be directly inside the main package.
  * Fixes conflicts with other plugins using ChaosCore.


**Removed:**
* Minecraft 1.7 support.
  * According to statistics, nobody is using this version and it was A PAIN to support.
  * There is no reason to be using this instead Minecraft 1.8 should be used to avoid combat mechanics...

---

<p align="center">
ItemJoin-v6.0.3-RELEASE
</p>

## Changelog

**Added:**
* 1.20.2 Support
* respawn-point trigger.
  * An item with the respawn-point trigger defined will ONLY be given if the player is NOT spawning in a bed, anchor, or spawn-point.
  * To further clarify, the item will be given if spawning randomly in the wilderness, or at a set spawn such as an EssentialX spawn.
* Added Italian Language by Ale1x
* Latest SkinsRestorer Support.
* Region triggers now support the auto-remove itemflag.
* Armor Trim Support.
  * You can now specify trim-meta for your item to change its trim and trim color, this can be done manually or in the menu.
  * This should be defined as `trim-meta: MATERIAL:PATTERN` on your item, this could look as follows; `trim-meta: LAPIS:COAST`.
  * List of supported materials; https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimMaterial.html#AMETHYST
  * List of supported patterns; https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimPattern.html
  * Example item;
```
  trim-test:
    id: DIAMOND_CHESTPLATE
    slot: CHESTPLATE
    trim-meta: LAPIS:COAST
```


**Fixed:**
* Bug with enchantments not working after reload.
* GameProfile bug fixes.
  * Designed a GameProfile caching system.
* first-life itemflag bugfix.
  * Simply just wasn't working.
* Item Recipe bugfix for Legacy Minecraft.
* ProtocolAPI & TinyProtocol bugfixes.
* Arbitrary slot bugfix for Legacy Minecraft.
* JSON bugfix for Legacy Minecraft.
* Bugfix for Book items in Legacy Minecraft.
* Bugfix for global ItemMovement bypass.
  * Despite a bypass being set, all itemMovement was blocked.
* Custom map image bugfix.
* NMS Checker.
  * Using ItemJoin on a version of Minecraft NEWER than the version it was compiled for will now properly throw a not-supported warning.
* Arbitrary slot bugfix for get and getall commands.
  * If one of the listed arbitrary slots were missing, it would say you had all items despite missing a defined slot.
  * Now all slots will be properly filled.


**Changed:**
* Reformatted a lot of the major code structure.
* Implemented a "query" test in the menu.
  * Currently only setting the name of the item triggers the new query menu.


**Removed:**
* BetterNick dependency support.
  * It's a dead plugin that can't be downloaded anymore, use NickAPI instead.

---

<p align="center">
ItemJoin-v6.0.2-RELEASE
</p>

## Changelog

**Added:**
* 1.20/1.20.1 Support
* ALLAY support to the item-store itemflag.
  * ALLAYs will no longer be able to take your item if the item is using the item-store itemflag.


**Fixed:**
* VirusTotal (False Flag) bugfix.
* Major SQL/Database bugfixes.
* Legacy skull items bugfix.


**Changed:**
* The glowing itemflag will now only register the glowing enchantment when the itemflag is actually used.

---

<p align="center">
ItemJoin-v6.0.1-RELEASE
</p>

## Changelog

**Fixed:**
* Major bug preventing the SQL data from being loaded (breaking multiple features).
* Database purging bug.
* Enchant glowing bug on legacy Minecraft versions.

---

<p align="center">
ItemJoin-v6.0.0-RELEASE
</p>

## Changelog

**Added:**
* Minecraft 1.19.4 Support.
* NMS Check.
  * You will now receive a warning if you are using ItemJoin on an unsupported version of Minecraft.
  * This will cause the plugin to enter compatibility mode and attempt to function as normal (although not guaranteed).
* PlaceholderAPI support for Enchantments.
* Teleport trigger
  * You can now give players items upon teleporting to new locations.
  * This also applies to the Active-Commands in the config.yml.
* /itemjoin dump
  * Thank goodness, I can finally debug bug reports.
* hide-enchants itemflag.
  * This... hides enchantments :)
* not-hat itemflag.
  * Prevents the item from being equipped via the /hat command.
  * This applies to any plugin which uses the /hat command.
* ItemCommand executors to Active-Commands (config.yml).
  * All executors for items now function for Active-Commands excluding delay and swap-item for obvious reasons.
  * The only addition is Active-Commands support the first-join executor whereas ItemCommands do not.
* Portuguese language (pt-lang.yml) thanks to DeskTecc.
* ignoreErrors in the config.yml.
  * Setting this to true will prevent admins from receiving messages upon login and reloading about ItemJoin errors.
* Grindstone to the item-modifiable itemflag.


**Fixed:**
* A bug that made items from recipes lose their properties.
* Bug that prevented crafting slots from being cleared using clear-items.
* Bug with specific slots being able to bypass the item-modifiable itemflag.
* 2x2 crafting recipe bugfix.
* Items that are supposed to be in the player's crafting menu would be moved to the hotbar.
* Misc NBT bugfix.
* `/itemjoin getall` bugfix (console).
* Server crashing bugfix.
* Duplicate condition fail-messages being sent if more than one command was specified in a list.
* Condition fail-messages being sent when using a command action that wasn't even sent...
* ItemMap fetching bugfix.
  * Now more simple and more likely to return an ItemMap instead of null.
* Enchantment level checking
  * If the level is detected to be below 1 it will automatically set the level as 1.
* Animation / Dynamic bugfixes.
* Major WorldGuard rework/bugfix.
* ItemCommands bugfix.
* on-equip bugfix.
  * Now properly only functions on right-clicking.
* leather-color PlaceholderAPI bugfix.
  * Simply wasn't working at all...
* Menu bugfixes.


**Changed:**
* Major plugin recode.
  * Now implements the use of the "ChaosCore" API.
  * This should make updating the plugin easier as well as streamline updates across all of my plugins.
* Default config.yml no longer uses the console executor to set players to creative, instead it is now permission-based.
* ChestSort Support.
  * If the player instance returns null (cannot find the player) then the ChestSort event is ignored and ItemJoin items are allowed to be moved.
* Model-Data now supports Placeholders.
* Reworked potions, now they even get the proper potion skin related to their potion effect!


**Removed:**
* Slot identifier from NBT Tags.
  * This is simply just no longer needed and causes unnecessary headaches.
  * The items (node name) specified as the path of the item are used instead to identify the item features.