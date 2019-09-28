![](https://i.imgur.com/7rOdaq5.png)

<p align="center">
This is a quick overview of the <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/locale/en-lang.yml">default lang.yml configuration</a>.
</p>

<p align="center">
This is the same for all different types of language version. The available languages are <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/en-lang.yml">English</a>, <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/es-lang.yml">Spanish</a>, <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/tw-lang.yml">Traditional Chinese</a>, and <a href="https://github.com/RockinChaos/ItemJoin/blob/master/files/locales/cn-lang.yml">Simplified Chinese</a>.
</p>

<p align="center">
If you don't want a message to be sent, fully <b>remove</b> it from below or make it blank. The information below will be listed without any message text so you can be shown exactly what each identifier means.
</p>

---

#### en-Version: 7
> This should NEVER be touched, modifying this will cause the en-lang.yml file to break and regenerate.


#### Prefix: '&7[&eItemJoin&7]'
> This is the prefix that will be sent at the beginning of every single message sent in the language file.

## General
> These are simply general messages sent from the plugin item usages.

#### failedOverwrite
> This is the message that is sent when the player has an item in the slot designated for an ItemJoin item, causing the item to not be given because items-Overwrite is set to false in the items.yml, failing to give `%failcount%` items.

#### failedInventory
> This is the message that is sent when there are no available slots in the player's inventory, failing to give `%failcount%` items.

#### itemChargeSuccess
> This is the message sent once an ItemJoin command is successfully executed by an ItemJoin item and charged for by being hooked into the Vault economy, being charged `%cost%`.

#### itemChargeFailed
> This is the message sent once an ItemJoin command is attempted to be executed by an item but the player does not have the `%cost%` to be able to afford it from their `%balance%`.

---

### Commands
> These messages are specific to the plugin commands.

## Default
> These are general messages sent from various command actions.

#### unknownCommand
> This is the message sent when the executing user did not send a proper plugin command, meaning the command does not exist.

#### noPermission
> This is the message sent when the executing user is lacking the proper permissions for the plugin command.

#### configReload
> This is the message sent when the plugin configuration files are successfully reloaded.

#### notPlayer
> This is the message that is sent when the executor is not a player, which means this command is not available for the console window.

#### targetNotFound
> This is the message sent when the `%targetplayer%` does not exist or was misspelled.


## UI
> These are general messages sent from various actions in the `itemjoin menu` command.

#### creatorLaunched
> This is the message sent when the `/itemjoin creator` is successfully launched.

#### itemSaved
> This is the message sent when the `%item%` is successfully saved to the items.yml file.

#### notInteger
> This is the message sent when the specified `%input%` is not a valid integer value.

#### noMatch
> This is the message sent when the specified `%input%` is not a valid material type.

#### inputType
> This is the message sent to let the player know what part or `%type%` of the item they are defining, such as Material, Name, Lore, etc.

#### inputSet
> This is the message sent when the specified `%type%` is successfully recognized and set to the item.

#### normalExample
> This is the message sent to let the player know what input the plugin is expecting in the format shown by the `%example%`.


## Item
> These are general messages sent from various command actions.

#### notInHand
> This is the message sent when the executing player is not holding an item in their hand.

#### invalidItem
> This is the message sent when the ItemJoin item does not exist.


## Info
> These messages are sent in relation to the `/itemjoin info` command.

#### material
> This is the message sent for the `%item%` material.

#### dataValue
> This is the message sent (if a data-value exists) for `%item%`.


## Save
> These messages are sent in relation to the `/itemjoin save` command.

#### playerSavedItem
> This is the message sent when the executing player successfully saves the item they are holding as `%item%`.

#### playerFailedSavedItem
> This is the message sent when the executing player tries to save the custom item as `%item%` while not holding an item.

#### invalidSyntax
> This is the message sent when the executing player fails to properly identify the `/itemjoin save` command.


## List
> These messages are sent in relation to the `/itemjoin list` command.

#### worldHeader
> This is the message sent to identify the `%world%` that becomes before the itemRow (or noItemsDefined).

#### itemRow
> This is the message sent for the worldHeader if the `%item%` exists in the world.

#### noItemsDefined
> This is the message sent when there is no item specified for the specific world.


## World
> These messages are sent in relation to the `/itemjoin world` command.

#### worldHeader
> This is the message sent before worldRow and worldsFoundHeader to identify that you are in the world, (worldRow).

#### worldRow
> This is the message sent after the worldHeader to show that the executing player is in `%world%`.

#### worldsFoundHeader
> This is the message sent to identify the found worlds.


## Updates
> These messages are sent in relation to the `/itemjoin updates` command.

#### checking
> This is the message sent to the console window to log the `%player%` that requested to check for plugin updates.

#### forcing
> This is the message sent to the console window to log the `%player%` that requested to force update the plugin.


## Get
> These messages are sent in relation to the `/itemjoin get`, `/itemjoin getOnline` command(s).

#### toYou
> This is the message the recipient receives when they are successfully given the `%amount%` of `%item%`.

#### toTarget
> This is the message sent to `%targetplayer%` when they are successfully given the `%amount%` of `%item%`.

#### youHaveItem
> This is the message sent when the player already has the `%item%`.

#### triedGive
> This is the message sent when the `%player%` tried to give the `%item%` to the `%targetplayer%` but it already exists in their inventory.

#### targetHasItem
> This is the message sent when `%targetplayer%` already has `%item%`.

#### noPermission
> This is the message sent if the Commands-Get in the config.yml is set to true and the player does not have the proper permissions to receive the item such as `itemjoin.ultra`, given a custom or default permission node.

#### targetNoPermission
> This is the message sent if the Commands-Get in the config.yml is set to true and the `%targetplayer%` does not have the proper permissions to receive the item such as `itemjoin.ultra`, given a custom or default permission node.

#### invalidSyntax
> This is the message sent when the executing player fails to use the `/itemjoin get` commands correctly.

#### usageSyntax
> This is the message sent after the invalidSyntax to show the executing player the proper usage.

#### toOnlinePlayers
> This is the message sent when the executing player has successfully given the `%amount%` of the `%item%` to `%players%`.

#### onlinePlayersHaveItem
> This is the message sent if all the online players already have the `%item%`.

#### invalidOnlineSyntax
> This is the message sent when the executing player fails to use the `/itemjoin getOnline` command correctly.


## GetAll
> These messages are sent in relation to the `/itemjoin getAll` command(s).

#### toYou
> This is the message sent to the player when the items are successfully given.

#### toTarget
> This is the message sent to you when the items are successfully given to `%targetplayer%`.

#### noPermission
> This is the message sent if the Commands-Get in the config.yml is set to true and the player does not have the proper permissions to receive the item such as `itemjoin.ultra`, given a custom or default permission node.

#### targetNoPermission
> This is the message sent if the Commands-Get in the config.yml is set to true and the `%targetplayer%` does not have the proper permissions to receive the item such as `itemjoin.ultra`, given a custom or default permission node.

#### triedGive
> This is the message sent to the `%targetplayer%` when it returns that their inventory already has all the items and the `%player%` tried to give them.

#### youHaveItems
> This is the message sent to the player when it returns that their inventory already has all the items.

#### targetHasItems
> This is the message sent to the `%targetplayer%` when it returns that their inventory already has all the items.


## Remove
> These messages are sent in relation to the `/itemjoin remove`, `/itemjoin removeOnline` command(s).

#### fromYou
> This is the message the recipient receives when they successfully have had the `%item%` removed.

#### fromTarget
> This is the message the `%targetplayer%` receives when they successfully have had the `%item%` removed.

#### triedRemove
> This is the message sent when the `%targetplayer%` tried to remove the `%item%` but it doesn't exist in their inventory.

#### invalidSyntax
> This is the message sent when the executing player fails to use the `/itemjoin remove` commands correctly.

#### usageSyntax
> This is the message sent after the invalidSyntax to show the executing player the proper usage.

#### notInInventory
> This is the message sent when the `%item%` does not exist in the inventory.

#### notInTargetInventory
> This is the message sent when the `%targetplayer%` does not have the `%item%` in their inventory.

#### fromOnlinePlayers
> This is the message sent when the executing player has successfully removed the `%amount%` of the `%item%` from `%players%`.

#### notInOnlinePlayersInventory
> This is the message sent if all the online players do not have the `%item%` in their inventory.

#### invalidOnlineSyntax
> This is the message sent when the executing player fails to use the `/itemjoin removeOnline` command correctly.'


## RemoveAll
> These messages are sent in relation to the `/itemjoin removeAll` command(s).

#### fromYou
> This is the message sent to the player when the items are successfully removed from their inventory.

#### fromTarget
> This is the message sent to you when the items are successfully removed from `%targetplayer%`.

#### triedRemove
> This is the message sent to the `%targetplayer%` when it returns that their inventory is empty.

#### noItemsInInventory
> This is the message sent to the player when there are no items in the inventory.

#### noItemsInTargetInventory
> This is the message sent when `%targetplayer%` inventory is empty. The target player is the player identified via `/itemjoin removeAll <player>`.


## Database
> These messages are sent in relation to the `/itemjoin purge` command(s).

#### purgeWarn
> This is the warning message sent upon the first time typing the purge command for the `%purgedata%` for the `%targetplayer%`. This will be sent before the purgeConfirm message.

#### purgeSuccess
> This is the message sent once the executor successfully purges the information from the database file.

#### purgeConfirm
> This is the message sent after the executor tries to execute the purge command `%command%`.

#### purgeTimeOut
> This is the message sent when the executor fails to confirm the database information purge within five seconds.


## Enabled
> These messages are sent in relation to the `/itemjoin enable` command(s).

#### forPlayer
> This is the message sent when the `%player%` has been successfully enabled.

#### forTarget
> This is the message sent when the `%player%` has successfully enabled items for targetPlayer.

#### forPlayerFailed
> This is the message sent when the `%player%` already has been enabled.

#### forPlayerWorld
> This is the message sent when `%player%` has been successfully enabled in `%world%`.

#### forTargetWorld
> This is the message sent when the `%player%` has been successfully enabled in `%world%` for the targetPlayer.

#### forPlayerWorldFailed
> This is the message sent when the `%player%` already has been enabled in `%world%`.

#### globalPlayers
> This is the message sent when all players are successfully enabled.

#### globalPlayersFailed
> This is the message sent when all players are already enabled.


## Disabled
> These messages are sent in relation to the `/itemjoin disable` command(s).

#### forPlayer
> This is the message sent when `%player%` has been successfully disabled.

#### forTarget
> This is the message sent when the `%player%` has successfully disabled items for targetPlayer.

#### forPlayerFailed
> This is the message sent when the `%player%` already has been disabled.

#### forPlayerWorld
> This is the message sent when `%player%` has been successfully disabled in `%world%`.

#### forTargetWorld
> This is the message sent when the `%player%` has been successfully disabled in `%world%` for the targetPlayer.

#### forPlayerWorldFailed
> This is the message sent when the `%player%` already has been disabled in `%world%`.

#### globalPlayers
> This is the message sent when all players are successfully disabled.

#### globalPlayersFailed
> This is the message sent when all players are already disabled.