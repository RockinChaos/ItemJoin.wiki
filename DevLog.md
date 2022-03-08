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
ItemJoin-v5.2.4-SNAPSHOT
</p>

## Changelog

**Added:**
* Minecraft 1.18.2 Support
  * Previous versions of ItemJoin do not function on 1.18.2.
* ignoreDepend to the config.yml.
  * You can now specify a plugin or list of plugins for ItemJoin ignore hooking into such as AuthMe or WorldGuard.
  * This will need to be manually added to previously generated config files.
```
General:
  CheckforUpdates: true
  Metrics-Logging: true
  Log-Commands: true
  ignoreDepend: NONE
  Debugging: false
```

**Fixed:**
* Bugfix for Player Heads breaking including the loss of the skin texture.
* Major bug fixes for recipes.
  * This includes a fix for using the same exact materials and same patterns for multiple recipes but having different NBT Data for each.
* Protocol bugfix
* Major WorldGuard bugfixes
  * WorldGuard items were essentially non-functional until `/itemjoin reload` was executed after the server had started.



**Changed:**
* Specifying `Chinese` as the Language will now default to Simplified Chinese instead of Traditional Chinese.
* There is now a permission check if specified for a recipe item.
  * Players will be required to have this permission in order to craft the recipe item.


**Removed:**
* ...