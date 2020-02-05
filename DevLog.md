![](https://i.imgur.com/7rOdaq5.png)

<p align="center">
These are the changes in the latest versions of the snapshots and are pending official release.
If you are interested in testing the latest snapshot and giving some feedback, test it here; <a href="http://ci.craftationgaming.com/job/ItemJoin/">Jenkins Server</a>
Looking to provide feedback, let me know on <a href="https://github.com/RockinChaos/ItemJoin/issues">GitHub</a> or <a href="https://discord.gg/D5FnJ7C">Join Our Discord Server</a>.
</p>

<p align="center">
<b>Notice:</b> This changelog is constantly changing so each new snapshot released will reflect additional information appearing in the changelog. If you don't see something you wanted to be added it likely means I have not completed it yet and does <b>not</b> mean it will not be added when the official release is ready.
</p>

<p align="center">
</p>

![](https://i.imgur.com/2RikW8q.png)

## Changelog

**Added:**
* Officially updated to Minecraft 1.15.
* `commands-sequence: RANDOM_SINGLE`
  * This will execute ONE of the commands that have been listed for the item, randomly with all lines having equal values.
* Custom model data support.
  * Simply define `data: 12` for your item and replace 12 with the damage value you wish for the item to take. If the items max damage value is 150 and you set the custom texture to be applied for the damage value 140 you would put 10 as your `data` on the item.
  * Automagically makes the item unbreakable and hides the unbreakable text once the texture is applied.
* Massive additions to the API.
  * See; https://github.com/RockinChaos/ItemJoin/blob/master/src/me/RockinChaos/itemjoin/api/ItemJoinAPI.java
* Delete option to the ItemJoin Menu.

**Fixed:**
* Bug with skull-textures in animations/dynamic updating.
* Trimmed skull-textures to fit the bounds of the item lore for the `/itemjoin menu`.
* Bug with the item's lore for animated items saving any modified lore that was not saved in the `/itemjoin menu`.
* Bug with the item's lore for animated items saving the custom lore from the modify menu displaying helpful information.
* Bug with global commands.
* Bug with WorldGuard being enabled randomly even though it wasn't being utilized.
* Bug with WorldGuard not being enabled when using the Region-Enter clearing option.
* Bug with drop-full itemflag not functioning properly.
* Bug with give-next itemflag not functioning properly.
* Bug with skulls not having the skull-owner skins properly drawn.
* Bug with hex colors on leather armor.
* Bug with cancel-events itemflag not always working properly.
* Bug with item-craftable itemflag.
* Bug with count-lock itemflag.
* Bug with crafting items.
* Updated optional dependencies.

**Changed:**
* `commands-sequence: RANDOM`
  * This no longer has the functionality of executing a single command line randomly, this now executes ALL command lines in a random order, with all lines having equal values.
* Massive optimizations to existing code...
* Clear-items delay is now properly set to ticks instead of seconds.