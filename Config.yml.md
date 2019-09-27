![](https://i.imgur.com/7rOdaq5.png)

**Index:**
* [General](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#general) - These are typically general maintenance settings that do not affect functionality.
* [Settings](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#general) - These settings will take effect globally throughout the plugins system.
* [Permissions](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#permissions) - These permissions if enabled, determine whether the permission(s) is/are applied to certain players.
* [Clear-Items](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#clear-items) - This is the section to enable the clearing of items.
* [Active-Commands](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#active-commands) - This is the command(s) executed upon the player performing the defined trigger(s), for the specified world(s).
* [Prevent](https://github.com/RockinChaos/ItemJoin/wiki/Config.yml#prevent) - This determines if the action is allowed for all items in the specified worlds.

<p align="center">
This is a quick overview of the <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/configs/config.yml">default config.yml configuration</a>.
</p>

---

#### config-Version: 7
> This should NEVER be touched, modifying this will cause the config.yml file to break and regenerate.


#### Language: 'English'
> This identifies the language that ItemJoin will use as well as the lang file that it will generate.
Current, the available languages are [English](https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/en-lang.yml), [Spanish](https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/es-lang.yml), [Traditional Chinese](https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/tw-lang.yml), and [Simplified Chinese](https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/cn-lang.yml). However, editing the en-lang.yml can allow you to modify the English language to what you prefer.


## General
> These are typically general maintenance settings that do not affect functionality.

#### CheckForUpdates: true
> Setting this to false will stop ItemJoin from checking for updates and notifying you if an update has been found upon starting the server, or reloading the server.


#### Metrics-Logging: true
> This should always be kept true, this simply allows ItemJoin to anonymously send data of your item count, server version, most used dependencies, java version, etc. A way to think of this is it being a statistics page. If you wish to not be included set this to false. This tool will be really useful in allowing me to increase the quality of the ItemJoin updates as well as supported Minecraft Versions.
You can see the ItemJoin stats page here; https://bstats.org/plugin/bukkit/ItemJoin


#### Log-Coloration: true
> Setting this to false will simply make all text output from ItemJoin into console be in simple black and white, rather than the magical colors I have chosen.


#### Log-Commands: true
> Setting this to false will stop the console from logging any of the commands that are executed from ItemJoin items.


#### Debugging: false
> Setting this to true may help identify a bug you found when reporting it to the developer, it creates more detailed logs and outputs in the console window for debugging later on.
> It is recommended to keep this false unless you are experiencing issues with ItemJoin and need help.



## Settings
> These settings will take effect globally throughout the plugins system.

#### HeldItem-Slot: DISABLED
> This works in a fairly simple way, this option is meant for you to be able to define what slot you want the player that logs in and changes worlds to be selected on.
So say you define slot 3 to be what you want the players to be selected on when joining and switching worlds this will be the slot selected, usually great to use if you have a special item in that slot.
So simply put, this option forces the players to have this specific slot as their selected slot.
You may only define slots 0-8, as you only have 9 slots in your hot-bar. If you wish for it to be disabled, set it to None.


#### DataTags: true
> Setting this from true to false or vice versa will require you to fully clear the player's inventory, old items will break. When this is set to true ItemJoin will give items NBTTags to help identify them as ItemJoin items, if this is set to false it will simply define it within the items name in a way that you won't see it. Keeping this set to true will allow some ItemJoin features to work better so it is best to keep this set to true by default.
If you don't understand what this does please do not touch it, there should be no change when setting this to false that you would notice.




## Permissions
> These permissions if enabled, determine whether the permission(s) is/are applied to certain players.

#### Obtain-Items: false
> Setting this to false will allow all players to get any and all items regardless of what permissions they have. However, setting this to true will enable ItemJoin permissions for items.


#### Obtain-Items-OP: false
> Setting this to true will require ops to have each item's permissions in order to receive them, rather than getting all items by default. Keeping this false will allow ops to bypass all Item permissions and receive every item.


#### Commands-Get: false
> Setting this to true will require players to have the item's permission when receiving an item that is being given via /itemjoin get <item> or /itemjoin get <item> <player>.
If the player lacks the specific item's permission, an error message will be sent to both parties that yourself or the specified is lacking the permission. Obviously depending on which of the two commands are executed.
Note this does not give or revoke any permissions for a player to run this command, that is still linked to the itemjoin.get and itemjoin.get.others permission nodes.


#### Commands-OP: false
> Setting this to true will require ops to have each commands permissions or itemjoin.all or itemjoin.* in order to use each command. Ops will not get each command by default if this is set to true.

> itemjoin.(reload, updates, autoupdate, creator, purge, save, get, get.others, remove, remove.others, enable, enable.others, disable, disable.others, list) are no longer given to Opped players by default, you will now have to set **Commands-OP** in the config.yml to false to allow ops to get these commands by default (however this is the default selected setting, setting it to true will require ops to be given these permissions).

> Keeping this false will allow ops to execute the following commands by default, without permissions.

> itemjoin.(reload, updates, autoupdate, creator, purge, save, get, get.others, remove, remove.others, enable, enable.others, disable, disable.others, list).


#### Movement-Bypass: false
> Setting this to true will enable the use of the itemjoin.bypass.inventorymodify permission node. If this is kept false simply giving the player the permission node will not allow them to bypass the inventory modification itemflag.
This was implemented because some server owners were using the * permission node which would force the server to give the player every single permission node on the server...


## Clear-Items
> If enabled this will clear items from their inventory upon performing the specified action for the specified type. The available types(s) are ALL for all items or ITEMJOIN for only the ItemJoin items.

#### Type: ItemJoin
> There are two options for this, either ItemJoin or All.

> ItemJoin - Specifies only ItemJoin items to be the items cleared.

> All - Specifies any item within the player's inventory to be cleared.


#### Delay-Tick: 2
> This is the time in half-seconds before the items will be cleared from the player's inventory. This is useful to combat other plugins giving after the inventory is cleared or restoring a players inventory.

> If this is set equal to or higher than the items-Delay value in the items.yml it will automatically increase the items-Delay by one half-second to prevent the items from being removed after they are given.


#### Join: DISABLED
> Setting this to true will either clear All Items or Only ItemJoin items upon joining the server, depending on what the Clear-Items option is set to do. Also, instead of setting this to true you can define specific worlds that you wish to clear in if a player joins within that world.

> Example of specific worlds defined: `Join: world, world_nether, world_the_end`


#### World-Switch: DISABLED
> Setting this to true will either clear All Items or Only ItemJoin items upon switching to a different world, depending on what the Clear-Items option is set to do. Also, instead of setting this to true you can define specific worlds that you wish to clear in if a player switches to that specific world(s).

> Example of specific worlds defined: `World-Switch: world, world_nether, world_the_end`


#### Region-Enter: DISABLED
> Setting this to true will either clear All Items or Only ItemJoin items upon entering a region, depending on what the Clear-Items option is set to do. Also, instead of setting this to true you can define specific regions that you wish to clear in if a player enters that specific region(s).

> Example of specific regions defined: `Region-Enter: region1, region2`


#### Options: PROTECT, RETURN
> Currently, there is only two option(s), that being PROTECT and RETURN. To these options, simply set this to DISABLED.

> PROTECT - will protect ALL ItemJoin items that are First-World or First-Join items so they will not be cleared upon world-switch or join.

> RETURN - will return any cleared items when exiting the region that was entered. This option only works with the Region-Enter clearing event.


#### Bypass: OP, CREATIVE
> Currently, there is only OP and CREATIVE for this, adding CREATIVE will allow players that are in creative-mode to not be affected by Clear-Items, meaning their inventory will not be cleared.
Adding OP will allow players that are oped to not be affected by Clear-Items, meaning their inventory will not be cleared.



## Active-Commands
> This is the command(s) executed upon the player performing the defined trigger(s), for the specified world(s).

#### Commands
```
 commands:
  - 'itemjoin get <item> <player>'
  - 'first-join: say This is a command only executed once per world, per player.'
```
> This is where you list the commands you wish to execute, keep in mind these are executed as Console so if you wish for them to relate to a specific player you will have to use %player% and other placeholders.
There is also the option to execute these commands only once per player, via; first-join.

#### trigger: JOIN
> Currently, there is only one trigger, that being JOIN.

> This will execute the command(s) upon the player performing the trigger.

#### enabled-worlds: world, world_nether
> These are the list of the worlds separated by commas to execute the commands upon joining the server.



## Prevent
> This determines if the action is allowed for all items in the specified worlds. To disable an action, simply set the action to true for all worlds or list each world separated by a comma.

#### Pickups: DISABLED
> Setting this to true will prevent players from picking up any items on the server.


#### itemMovement: DISABLED
> Setting this to true will prevent players from moving around any items in their inventory on the server.

#### Bypass: CREATIVE, OP
> Currently, there is only OP and CREATIVE for this, adding CREATIVE will allow players that are in creative-mode to not be affected by the pickups or item movement restrictions, meaning players in creative or oped players will be able to move and pick up items despite the defined setting.