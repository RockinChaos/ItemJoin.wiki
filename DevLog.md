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


**Fixed:**
* Null check bug fixes for Legacy Minecraft.
* Java 8 support.
  * Some newer methods were accidentally implemented resulting in errors in Java 8.
* Death-drops bugfix with multi-slots.


**Changed:**
* `enchantment:` and `enchantments:` are now acceptable on an item.
  * Previously only `enchantment:` would function.
* `/itemjoin dump` has been switched to a self-hosted paste alternative.
  * Pastebin has been dropped, mainly because of it being blocked in quite a few regions.


**Removed:**
* Minecraft 1.7 support.
  * According to statistics, nobody is using this version and it was A PAIN to support.
  * There is no reason to be using this instead Minecraft 1.8 should be used to avoid combat mechanics...