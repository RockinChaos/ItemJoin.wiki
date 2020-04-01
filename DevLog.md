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
<b>v5.0.7-SNAPSHOT</b>
</p>

## Changelog

**Added:**
* Blacklist feature to the clear items in the config.yml.
  * How it works; `{TYPE:VALUE}`.
  * There are three types; `id`, `slot`, and `name`.
  * The value is the corresponding value for the types. Do not put any color codes for the value input for the name type, color codes are stripped and are not needed.
  * The Blacklist identifier requires an apostrophe at the beginning and end of the list of blacklisted items as shown in the example below. This is a limitation of the YML file, forgetting to do so will result in error codes.
  * In the example below BEDROCK items will not be removed, any item in slot zero will not be removed, and any item containing the name Blazefury will not be removed.
  * Example of Blacklisting;
```
Clear-Items:
  Type: ALL
  Delay-Tick: 2
  Join: true
  World-Switch: true
  Region-Enter: DISABLED
  Options: PROTECT
  Blacklist: '{id:BEDROCK}, {slot:0}, {name:Blazefury}'
```
* ClickEvent `change_page` for JSON Books.
  * Example; `<change_page:2>`

**Fixed:**
* Bug with dynamic book items breaking.
* Issues with Map Items.
* Other random bugs.

**Changed:**
* The Options for clear items now support `PROTECT_OP` and `PROTECT_CREATIVE`.
  * This prevents op and/or creative mode players from having their items cleared.
  * Removed the Bypass section for clear items, this is no longer needed.
* Removed `Log-Coloration` from the config.yml.
  * This is no longer needed as ItemJoin now uses the server logger to send messages which are no longer sent with color codes.