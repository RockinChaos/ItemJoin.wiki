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
ItemJoin-v5.2.1-SNAPSHOT
</p>

## Changelog

**Added:**
* New Dutch Localization.
  * Simply change the Language in your config.yml to `Dutch` and the `nl-lang.yml` file will be generated.
  * Thank you Marijn2341

**Fixed:**
* Random Hikari Leak.

**Changed:**
* Hikari Leaks are now sent as debug messages rather than a large stack trace.
  * Leaks are automatically killed if they exceed the set threshold.



**Removed:**
* ...