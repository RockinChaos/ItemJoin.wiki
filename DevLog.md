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


**Changed:**
* `enchantment:` and `enchantments:` are now acceptable on an item.
  * Previously only `enchantment:` would function.
* `/itemjoin dump` has been switched to a self-hosted paste alternative.
  * Pastebin has been dropped, mainly because of it being blocked in quite a few regions.


**Removed:**
* Minecraft 1.7 support.
  * According to statistics, nobody is using this version and it was A PAIN to support.
  * There is no reason to be using this instead Minecraft 1.8 should be used to avoid combat mechanics...