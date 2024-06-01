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
ItemJoin-v6.0.7-SNAPSHOT
</p>

## Changelog

**Added:**
* 


**Fixed:**
* 1.17.0 - 1.17.1 bug with not being able to join the server when defining a custom book item.
* JSON Books being non-functional for Legacy Minecraft versions 1.8 - 1.20.4.
* Legacy Minecraft animation spam when updating the Player Inventory.
  * Even if no action was taken to the player inventory a force update was incorrectly triggered.
* Legacy PotionMeta bug.
  * ItemMeta was incorrectly specified in the reflection.
* Another VirusTotal false-flag.
  * This is very unlikely to happen again, the method has been entirely rewritten.
* `commands-cost` bug.
  * Users with a balance in the negatives (less than zero) would not be allowed to execute commands regardless of `commands-cost` being specified.
  * `commands-cost` being set to zero or not defined now allows the commands to execute properly.



**Changed:**
* 


**Removed:**
* 