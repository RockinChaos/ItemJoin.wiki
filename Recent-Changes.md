![](https://i.imgur.com/7rOdaq5.png)
---

<p align="center">
ItemJoin-v6.1.9-RELEASE
</p>


## Changelog

#### Added:

*   **Support 26.3** ([de88d6b](https://github.com/RockinChaos/ItemJoin/commit/de88d6bfee066733e1756cd6b9016cb94c928acd))

#### Fixed:

*   **preserve nbt keys and types** ([7f5ff0c](https://github.com/RockinChaos/ItemJoin/commit/7f5ff0c8f86930b0f4033ba16d8e459b673b4149))

---

<p align="center">
ItemJoin-v6.1.8-RELEASE
</p>


## Changelog

#### Added:

*   **Support 26.2** ([bb433cc](https://github.com/RockinChaos/ItemJoin/commit/bb433cc2e01f5c37cab349dc806e06889f1ce57a))
*   **Support 26.1/26.1.1/26.1.2** ([7bb385a](https://github.com/RockinChaos/ItemJoin/commit/7bb385aea530bcd8f11896ad03b2e84aae564c92))

#### Fixed:

*   **move-next itemflag** ([32f0377](https://github.com/RockinChaos/ItemJoin/commit/32f037788518aa1866535f90b34b77c694773712))
    *   Fixes issues with offhand and armor slots not functioning properly with the move-next itemflag.
*   **death-keep itemflag** ([78f04e6](https://github.com/RockinChaos/ItemJoin/commit/78f04e6bb88fc7766765e523f1bdecbe807eccde))
*   **display banner pattern in menu** ([e029188](https://github.com/RockinChaos/ItemJoin/commit/e029188e5534c42250595e572132ba7d203fdb59))
*   **show failed to give in debug** ([8fa6ce1](https://github.com/RockinChaos/ItemJoin/commit/8fa6ce11e2e07a2a37208eff4989aa7a162f1388))
*   **item-store itemflag for shelfs and glow item frames** ([41b5d6b](https://github.com/RockinChaos/ItemJoin/commit/41b5d6bde1916cfe545e01eddca6e0ea762b5704))
*   **TradeSelectEvent registration error** ([81f9cbd](https://github.com/RockinChaos/ItemJoin/commit/81f9cbd0a2ef6743b7f7406d18b4060d26fb637a))
*   **fix(folia): safely schedule player tasks and clean up state** ([71bce47](https://github.com/RockinChaos/ItemJoin/commit/71bce47107e71b515e238c53475eae2b16a610ee))
*   **anvil container on 1.12** ([bda6a42](https://github.com/RockinChaos/ChaosCore/commit/bda6a426d0b86173865b054d77e4c7ef50dbd6f8))
*   **SkinsRestorer throwing errors** ([2c071ef](https://github.com/RockinChaos/ChaosCore/commit/2c071efcd77b7253b47544a4509cf45676858c38))
*   **fix(protocol): restore scheduling and reload safety** ([85ccbce](https://github.com/RockinChaos/ChaosCore/commit/85ccbcee78eb6559208ade9d2f523516c080e603))

#### Chore:

*   **check before enabling** ([aa1cae3](https://github.com/RockinChaos/ItemJoin/commit/aa1cae3ff83cacf9cbee106e5ef76ef8d9dfa8d8))
*   **update deps** ([6cc458d](https://github.com/RockinChaos/ItemJoin/commit/6cc458de56cc47b8286baf11262256e651dcc9f3))

---

<p align="center">
ItemJoin-v6.1.7-RELEASE
</p>


## Changelog

#### Added:

*   **Support 1.21.11** ([8858957](https://github.com/RockinChaos/ItemJoin/commit/88589575222236a87af0ae138f32784f9fe2110a))
*   **UUID String for skull owner** ([57fbb5d](https://github.com/RockinChaos/ItemJoin/commit/57fbb5d548a8f7c58414960a9e4be9b094393e1d))
    *   You can now specify the UUID of the player skin as the skull-owner to be set for the item.
*   **translatable update messages** ([a427733](https://github.com/RockinChaos/ItemJoin/commit/a4277338b5da5b1815e4bef009b930db0247ba0e))
*   **itemflag messages** ([b7cedd5](https://github.com/RockinChaos/ItemJoin/commit/b7cedd5306e1e7606048f86757a90f640a5e9d91))
    *   You can now specify messages that will be sent when an itemflag is triggered. 
    *   Support has been added for the following itemflags; placement, inventory-modify, cancel-equip, not-hat, cancel-events, item-store, item-modifiable, item-craftable, item-repairable, ip-limit, death-drops, self-drops, and erase-drops. 
    *   A message is defined by simply specifying the itemflag name `-message` e.g: `self-drops-message: '&cYou cannot drop items!'`

#### Fixed:

*   **Folia AuthMe support** ([19a14ea](https://github.com/RockinChaos/ItemJoin/commit/19a14ea1f5a838fcc90c24d7012247f9c51005db))
*   **item-repairable itemflag** ([c16b966](https://github.com/RockinChaos/ItemJoin/commit/c16b9665d85927ad6f25d02da64c1285a59d8cd2))
    *   Shift+Clicking the item into a crafting table would occasionally result in the item not being returned to the player.
*   **death-keep for crafting items** ([a5e1ff7](https://github.com/RockinChaos/ItemJoin/commit/a5e1ff7a836dc2d554fd1260e7eabdee0a03c2bf))
    *   Items were being incorrectly dropped when the gamerule keepInventory was true. 
    *   If dying fast enough, it was also possible to have the items be dropped on death.
*   **incorrect cooldown for on\_hold commands** ([a7876b7](https://github.com/RockinChaos/ItemJoin/commit/a7876b737c5ccf084117efceb218afcc8192abaf))
*   **item-store itemflag storing in pots** ([c736778](https://github.com/RockinChaos/ItemJoin/commit/c736778fbc6f3905c2b8481ff0b1527d018f7329))
    *   item-store will now properly block the storage of items in `FLOWER_POT` and `DECORATED_POT`.
*   **folia delay ticks exception** ([c0b78bc](https://github.com/RockinChaos/ChaosCore/commit/c0b78bc661e9291ca52b02d5e9b173ed9b281c7a))
*   **windowId on paperspigot** ([4f0728a](https://github.com/RockinChaos/ChaosCore/commit/4f0728a51b3962978cd45ce5be26559e4b0ed793))
*   **database failure when isClosed not supported** ([63590ef](https://github.com/RockinChaos/ChaosCore/commit/63590ef7fec64d45a3d98a2494641e1faeebabcc))
    *   Fixes a major bug that prevented data from being fetched from the database when the isClosed method wasn't implemented in the specific sql driver version. 
    *   The fallback is to assume connections aren't closed to allow the statement to try executing. If it fails, the connection will then be assumed closed and tries to get the connection again.
*   **rendering menu pages that do not exist** ([cec60a0](https://github.com/RockinChaos/ChaosCore/commit/cec60a062cc82640075de3b628b21f5b5b768996))
*   **updateInventory** ([9abb123](https://github.com/RockinChaos/ChaosCore/commit/9abb123a5449f1ee999da02e4cefacb6ccbe1bcb))
    *   Fixes the updateInventory function in Legacy Minecraft Versions due to incorrectly not using the windowId. 
    *   This fixes ghost items when viewing an open container.
*   **implement proper reflections caching** ([ed16760](https://github.com/RockinChaos/ChaosCore/commit/ed167601876713c5c38a08a7b8f67c69a2634fb5))
    *   Improves performance, especially on papers new on-the-fly remapping, which is not performant.

#### Changed:

*   **implement proper reflections caching** ([32820bd](https://github.com/RockinChaos/ItemJoin/commit/32820bd7aefbcc19aeef591a79d869ad2e54014f))
    *   Improves performance on server forks utilizing on-the-fly remapping.
*   **rewrite item animation handler** ([6ba7f8a](https://github.com/RockinChaos/ItemJoin/commit/6ba7f8a0e37d0603c95b106accfa0909f5973cb1))
    *   Fixes item animations still being ran when the animations were suppose to be closed. 
    *   Fixes duplicate animation tasks when using `/ij remove` and `/ij get` causing animation flicker. 
    *   Fixes animation flicker when two players are viewing the same inventory. 
    *   The item(s) will now animate based on the first viewing player. 
    *   Fixes the accidental closing of animations when items are removed or lost. Items could exist in containers so we should continue trying to animate.
*   **support 1.21.4+ pick item handling** ([3da6ac7](https://github.com/RockinChaos/ItemJoin/commit/3da6ac766ddf5016e71860d71f37b429fc920964))
*   **improve handling crafting** ([e2194bc](https://github.com/RockinChaos/ItemJoin/commit/e2194bc4eeb3bffb905a055b9af709a00f23f3fd))

#### Removed
*  **ProtocolLib as soft depend** ([d4406c4](https://github.com/RockinChaos/ItemJoin/commit/d4406c43672e48e75994f73e68cca919c6a8f01d))
*  **Temporarily disabled SkinsRestorer support** ([212e042](https://github.com/RockinChaos/ChaosCore/commit/212e042d3bf3a9c6f6b7ce90f1f52e7245d09e34))
    *   API in newer versions of SkinsRestorer has become unstable, resulting in server crashes when fetching skins on the main thread.

---

<p align="center">
ItemJoin-v6.1.6-RELEASE
</p>


## Changelog

#### Added:
* Support 1.21.9/1.21.10 ([fa6e625](https://github.com/RockinChaos/ItemJoin/commit/fa6e625d539b57167e2322b0883805f6dc5fd701))
* Support Crafters ([a33395d](https://github.com/RockinChaos/ItemJoin/commit/a33395dcf4310cb1bf5d49e83e234a3af49f75fc))
  * Custom Recipes will now be properly handled by crafters.

#### Fixed:
* toggle command overwriting items ([631d3bd](https://github.com/RockinChaos/ItemJoin/commit/631d3bd92e449dd4a9bf69444e18e786eb8b2fd0))
  * Toggling an item will no longer overwrite items unless the item explicitly allow overwrite or global overwrite is enabled.
* toggle command tab completion ([fe9e9b2](https://github.com/RockinChaos/ItemJoin/commit/fe9e9b234461b6a907bf3062cfa887e57a7663e7))
  * Fixes tab completion not functioning for toggle commands.
* cache isPaper and isFolia ([e051413](https://github.com/RockinChaos/ChaosCore/commit/e051413e6812f752ec82d536a734e0a71d146631))

#### Changed:
* cache isPaper and isFolia ([9da46a3](https://github.com/RockinChaos/ItemJoin/commit/9da46a3245375799f3c3c0c421b1bcbfd195d963))

---

<p align="center">
ItemJoin-v6.1.5-RELEASE
</p>


## Changelog

#### Added:

* use-cooldown visual ([61868a0](https://github.com/RockinChaos/ItemJoin/commit/61868a045bb01fe12c75cc6676cc3b28d0c1c7cb))
  * The use-cooldown is now visually shown on the custom item in server versions 1.21.3+.
* Support 1.21.8 ([aaa02bf](https://github.com/RockinChaos/ItemJoin/commit/aaa02bf0cfa062a7493e8dc89551bcaaf32577cb))
* Support 1.21.7 ([abd6b80](https://github.com/RockinChaos/ItemJoin/commit/abd6b80809dabf9ffaaabbb48ff66e3ab25f2b56))
* #getNodes API method ([120cd19](https://github.com/RockinChaos/ItemJoin/commit/120cd19d63875a687f5f1a58150df37edba335b6))
  * Returns a list of all defined itemNodes.

#### Fixed:

* multi-slot items ([f61f21c](https://github.com/RockinChaos/ItemJoin/commit/f61f21c57541924d65c20965fd2c6a6767a62ace))
  * Fixes multi-slots being ignored, only the first slot was being given.
* zero commands cost in menu ([bef06ad](https://github.com/RockinChaos/ItemJoin/commit/bef06ad4e776e38f072e4e93d0a769f6415a2de1))
* delayed item commands on paper ([04b3b67](https://github.com/RockinChaos/ItemJoin/commit/04b3b672f97bc04705874c5048da8477673157d8))
  * Paper changed to region schedulers which was causing a noticeable delay when running item commands.
* use-cooldown bugs ([6e60579](https://github.com/RockinChaos/ItemJoin/commit/6e605795f8e331424ac325bd4a4e590cfdce3c38))
  * Was not well designed causing a cooldown to trigger for the wrong item or to trigger when it shouldn't have. Use cooldown is now triggered properly upon the respective action.

* null paper edge case ([8794941](https://github.com/RockinChaos/ItemJoin/commit/8794941406c19104b60ad357939060fa4e04b7ca))
* properties ([01c436a](https://github.com/RockinChaos/ItemJoin/commit/01c436a39720a59a51f9d264b2f310fe73e85ff5))
  * Fixes properties being cut off when saving. Fixes tag list errors on 1.20.5+.
* vanilla-control itemflag ([46f3161](https://github.com/RockinChaos/ItemJoin/commit/46f3161724648a2c36b8599d026a76c65f49ef78))
  * Wasn't properly being identified as a custom item when a name and lore were not specified.
* item-store trade errors ([9062aa8](https://github.com/RockinChaos/ItemJoin/commit/9062aa8a213e31dd23c58c16f19cffbb367368f7))
  * Was throwing errors on older server versions.
* permissions detected as clickable links ([a050e98](https://github.com/RockinChaos/ItemJoin/commit/a050e98802ec91ee5b560a9427d23a9fffbb865e))
* region-enter duplicating items ([7fe7d68](https://github.com/RockinChaos/ItemJoin/commit/7fe7d6865092fc64af0d6b8c2669c6ce4bf79954))
* dummy attributes ([c3514cf](https://github.com/RockinChaos/ItemJoin/commit/c3514cf1fbe9a57970885d8d5864243bfb239cce))

#### Changed:

* improve region handling performance ([d9068d0](https://github.com/RockinChaos/ItemJoin/commit/d9068d04ac23b84d9ab7ddcb865a08019ca25640))
  * Will help avoid expensive calls when they're unnecessary.
* bump commons-lang ([7ca0e85](https://github.com/RockinChaos/ItemJoin/commit/7ca0e85d18733cd552443abc300d92764623cb01))
* improve API docs ([12db9ed](https://github.com/RockinChaos/ItemJoin/commit/12db9ed3d6c26c79962c9aba2b360efce3983783))
  * Clarifies some functionality of the API functions

#### Remove:

* commons-lang ([f0c6c7b](https://github.com/RockinChaos/ItemJoin/commit/f0c6c7b15219496e5da110ec4cfc0c9fdc7356ac))

---

<p align="center">
ItemJoin-v6.1.4-RELEASE
</p>


## Changelog

#### Added:

* Support 1.21.6 ([7cf4c15](https://github.com/RockinChaos/ItemJoin/commit/7cf4c15f74a2b505e3e8971be5bfe9239743846e))
* model components ([5d7162a](https://github.com/RockinChaos/ItemJoin/commit/5d7162a30829afd5b2f5d0aa9068f47b31377361))
  * You can now specify model components for the 1.21.4+ resource packs.
  * You can specify multiple values, example; `strings: 'chest_old, tutorial_sword'`
  * Example of all available options;
```
    model-components:
      strings: 'chest_old'
      colors: ORANGE
      flags: 'true'
      floats: '20.0'
```

#### Fixed:

* always-give itemflag ([c04e592](https://github.com/RockinChaos/ItemJoin/commit/c04e59213ee8d8dced4e18df2256a0090c49d9ea))
  * The proper function of the always-give itemflag is to ALWAYS give the item upon performing a trigger or getting the item via commands, regardless of the player already having the item or not. This wasn't being respected and was not giving the item in the designated slot FIRST before adding it to the next available if the designated slot was occupied.
* incorrectly detecting empty slots ([1d1d8e5](https://github.com/RockinChaos/ItemJoin/commit/1d1d8e5f7cede4c6f1d36d8aa42e94fd8fe10a40))
  * Fixes an issue with Paper where empty slots are no longer null, instead they are Material.AIR.

---

<p align="center">
ItemJoin-v6.1.3-RELEASE
</p>


## Changelog

#### Added:

*   support custom sounds ([3af8c5f](https://github.com/RockinChaos/ItemJoin/commit/3af8c5fc3212568b178c7ad55fd415b2ebf481ed))
    * Sounds from resource packs are now supported for commands-sounds and teleport-sound.
* Support 1.21.5 ([00e7936](https://github.com/RockinChaos/ItemJoin/commit/00e79362b8f43de510e14600f7a87bc957dcd7da))

#### Fixed:

*   economy balance checking ([3617208](https://github.com/RockinChaos/ItemJoin/commit/3617208c11c671f56b60ea9258345818ccc179d1))
    * Now only checks the players economy balance if the custom item is using a commands-cost. Fixes edge case errors with users not using economy while having a registered economy plugin in a disabled state.
* pale_oak_boat enum not present ([0e0ceaa](https://github.com/RockinChaos/ItemJoin/commit/0e0ceaa44179652c6f41686cd72f5a29c23d0d51))
    * Issue was with paper or related forks..
* item-store itemflag with villager trades ([65fe312](https://github.com/RockinChaos/ItemJoin/commit/65fe3120fe586e3c66bf71915fa5c99024785062))
    * Now properly prevents the trading of items with the item-store itemflag.
* Wait for MySQL connection ([9c40ad6](https://github.com/RockinChaos/ItemJoin/commit/9c40ad67e6f289cf329d959661cdab4f9c34b0ee))
    * Players were able to join the server before the MySQL connection was established, resulting in players getting items they had already received. When the server is starting up, it will now wait for the plugin to successfully establish MySQL connection. Fixes issues with first-join and ip-limit.
* interact offhand commands ([0d1c6fa](https://github.com/RockinChaos/ItemJoin/commit/0d1c6fad4e5d49c0e4621ea293a55863909782be))
    * Certain command executors like damage and swap-item were non-functional for the offhand slot when using the interact command action.
* ItemMeta is not PotionMeta ([54d6cd1](https://github.com/RockinChaos/ChaosCore/commit/54d6cd11fbef260e87cc8ee577c016d595f74abb))
* 1.21.5 Paper Spigot deobfuscation ([90230a1](https://github.com/RockinChaos/ChaosCore/commit/90230a101a4baf60348485a46f4fc9f28ad38c3a))
* SkinsRestorer proxy mode ([a6b191c](https://github.com/RockinChaos/ChaosCore/commit/a6b191c3dabc9d284f1462f9609f7ac81fc1586b))
    * Fixes the console spam regarding SkinsRestorer being in the unsupported proxy mode.

#### Changed:

*   update deprecated ([8d76a2a](https://github.com/RockinChaos/ItemJoin/commit/8d76a2a434a0abf7be2fc16308bf6a7985d68746))
    * Adds support for the new 1.21.5 methods.
* remove trim patterns enum ([a5b1dc9](https://github.com/RockinChaos/ItemJoin/commit/a5b1dc9e39d55fd4d6c5e819019a3a2f85a18030))
    * This isn't needed and was very convoluted. The trim pattern is literally just the NamespaceKey name + "_ARMOR_TRIM_SMITHING_TEMPLATE". Not defining static values allows us to dynamically support new patterns.
* French translation corrections ([94af689](https://github.com/RockinChaos/ItemJoin/commit/94af6893e451f0c0194d7088bf8cce9ec16eef19))
    * Corrected by wokonago on Discord.


---

<p align="center">
ItemJoin-v6.1.2-RELEASE
</p>


## Changelog

#### Added:

*   1.21.4 Support ([1362df8](https://github.com/RockinChaos/ItemJoin/commit/1362df83e4368519685a853fa4ef284d5c33ebb9))
*   custom item models ([c9ba735](https://github.com/RockinChaos/ItemJoin/commit/c9ba7357080ceedd056ce6e7d38ff08607c56817))
    *   model-data now supports model names in Minecraft 1.21.4+, versions below this will still take the numerical input. 
    * Example; `model-data: example:custom_sword`
*   saving NBT Properties ([519a776](https://github.com/RockinChaos/ItemJoin/commit/519a77636b7470d56b531ed7d090ad877d3ca38a))
    *   When saving an item via the in-game menu, NBT Properties will now be pulled. This is VERY helpful as it adds support for plugins like ItemsAdder, ExecutableItems, and other custom item plugins without having to utilize their API (manually adding support).
*   nbt package nesting ([c1aafc3](https://github.com/RockinChaos/ItemJoin/commit/c1aafc31a53a9d40ba0b77929673602de3fdd742))
    *   NBT Properties now support nesting, so you can implement keys inside a package. 
    * A package is defined by specifying it as a route, e.g package.key. Example with a key having no package and two keys with a package. 
    * Example; `properties: 'itemsadder.id:icon_next_orange, itemsadder.namespace:_ianternal'`
*   dyeing leather horse armor ([1f13d52](https://github.com/RockinChaos/ItemJoin/commit/1f13d52914d638aef1189fea5b2641a402eca3a8))
    *   Minecraft versions 1.14+ now supports dyeing leather horse armor. The functionality is identical to leather armor.
*   FIRST-WORLD active-commands tigger ([d0f0a85](https://github.com/RockinChaos/ItemJoin/commit/d0f0a8517da6f017a16222be19c22c81ec0021e9))
    *   Command(s) will be executed in every specified world upon entering the world.

#### Fixed:

*   major paper spigot packet issue ([7f5e34e](https://github.com/RockinChaos/ChaosCore/commit/7f5e34ef480a79510a87f894a5413ac95243c5ec))
    *   Was causing the selected hotbar item to become "latched" but only server-side, this was not visible on the client causing various bugs.
*   NBT Properties Nesting/Listing ([7e487b0](https://github.com/RockinChaos/ItemJoin/commit/7e487b0af5ff68d2d5c842118044eb5b5c9f8b87))
    *   This... never functioned from day 1... just randomly noticed this wasn't working....
*   chestsort indexoutofbounds ([6b4e03d](https://github.com/RockinChaos/ItemJoin/commit/6b4e03d54b1e6c32ab262d05209b97d0c8778c11))
    *   Would occur when other plugins utilize the ChestSort API with an inventory lacking viewers. Now these calls will simply be ignored since they can't be handled anyways.
*   folia item commands ([6696fb2](https://github.com/RockinChaos/ItemJoin/commit/6696fb21fba9c1d1efaeafa61cae947f5b3f4b15))
*   dropping items running commands ([3264876](https://github.com/RockinChaos/ItemJoin/commit/3264876e054df260f1857044a39034cc8afedd18))
    *   If you dropped an item with an interact command while holding it, the command had a chance of being ran. Recent changes broke the old check method for drops resulting in the drops check being ran after the interact event already triggered.
*   database pipeline ([a61a596](https://github.com/RockinChaos/ItemJoin/commit/a61a596b080c8f891e530843d43d8b8ba0d568a4))
    *   Various fixes that should help improve database connectivity to prevent executions while the connection is refused.
*   move-next loading legacy methods ([c346e55](https://github.com/RockinChaos/ItemJoin/commit/c346e55b87b9b8f6f59878b8884c1bb42da064ab))
    *   Was causing major lag when the first player joins the server as Spigot was force loading unsafe legacy methods as a result of #setData being called for the move-next itemflag. Furthermore this lag could result in the loss of the item being moved.
*   improved %player\_interact% accuracy ([1581b21](https://github.com/RockinChaos/ItemJoin/commit/1581b21f48676f2cfb55c4737c0878e490304537))
    *   The value wasn't being passed from events that directly include this variable. No need to calculate when we already have the player.
*   database columns ([ea8be06](https://github.com/RockinChaos/ItemJoin/commit/ea8be06d78d7e027c6cb49397ee2f1e2e03fcbee))
    *   Changed the larger varchar to text to force MySQL servers to use the max 60k length.
*   table purging ([a9f3f5e](https://github.com/RockinChaos/ItemJoin/commit/a9f3f5e972a1be711ff7977aca37cefcd9be3701))
    *   Tables failed to purge if a player argument was missing.
*   use-cooldown ([6c8d3f0](https://github.com/RockinChaos/ItemJoin/commit/6c8d3f01bf2a899e5434534d85a12852da898e10))
    *   Simply wasn't working with entities like ender pearls. It only was respecting fireworks and block placements.
*   data saving to database ([3cc56b3](https://github.com/RockinChaos/ItemJoin/commit/3cc56b3ac2c6c406814006250994a3f1341b4c34))
    *   Larger inventories were failing to save to the database due to the limited character size.
*   crafting definition ([735359a](https://github.com/RockinChaos/ItemJoin/commit/735359a9d6be754f3db29142de11900de1016843))
*   old enum resolving ([9ac611f](https://github.com/RockinChaos/ItemJoin/commit/9ac611f61fc7f1ffb7546972b1924beaca21a8ac))
    *   1.21.3 contained a change to replace old enums with the registry, this resulted in no longer being able to resolve the old enum names. A change has been implemented to attempt to resolve the old names but it likely will stop working in the future.
*   return items compression ([465739e](https://github.com/RockinChaos/ItemJoin/commit/465739edc2cf2a3807b47cee328ebef48d1536db))
    *   Some MYSQL hosts couldn't handle the large Base64 string so it is now compressed to half its original size.
*   return items ([7288016](https://github.com/RockinChaos/ItemJoin/commit/7288016ce05c6099f5eda55d80e902157f38cecf))
    *   This simply wasn't working, items were being cleared after these items are returned instead of before.
*   cancel-equip armor ([1984055](https://github.com/RockinChaos/ItemJoin/commit/1984055b2ea81bd0f6663c360cfb263278e1c4ca))
*   hide-attributes itemflag ([50fea47](https://github.com/RockinChaos/ItemJoin/commit/50fea477e3af5b9296d4b37d1c09696d49461e3e))
    *   Paper changed their ItemFlag functionality in 1.20.5 to be different than Spigot. This change made it impossible to hide default attribute values without setting dummy data.
*   cross-platform experimental features ([26a4cca](https://github.com/RockinChaos/ItemJoin/commit/26a4ccabff906132769ea416d102283fdebab00d))
    *   Experimental features added by Spigot are sometimes missing in other forks like Purpur.

#### Changed:

*   middle click support ([4861b26](https://github.com/RockinChaos/ItemJoin/commit/4861b267d00813f29546286c296da20a90abe503))
    *   Middle click support for item commands has been removed in 1.21+. Blame Microsoft.
*   folia tweaks ([a184e1b](https://github.com/RockinChaos/ItemJoin/commit/a184e1b63970813130d478e536b789c539631db3))
* Performance improvement ([71318ac](https://github.com/RockinChaos/ChaosCore/commit/71318ac98c7af587f53b011577ab1454ebfc5164))
  * Introduces class caching when using Reflections.


---


<p align="center">
ItemJoin-v6.1.1-RELEASE
</p>


## Changelog

**Added:**
* 1.21.2/1.21.3 Support ([0953236](https://github.com/RockinChaos/ItemJoin/commit/0953236a904bccc2b2777a95219f74772c54add4))
* first-wild trigger ([1ac6f2d](https://github.com/RockinChaos/ItemJoin/commit/1ac6f2df26c0969619ca48909d58023591e26c1b))
  * Gives the item once upon the player joining for the first time. It will also give the item to the player every time they respawn as long as they didn't respawn at a bed or anchor.
* respawn-point trigger ([b073f20](https://github.com/RockinChaos/ItemJoin/commit/b073f208274ff85e4ebc16943b49bb63bfde2fec))
  * Gives the player the item upon respawning as long as they respawned at a bed or anchor.


**Fixed:**
* memory usage ([19500db](https://github.com/RockinChaos/ItemJoin/commit/19500dbdbe8a05d6f59014d75eab09d6dfc7c5bb))
* respawn trigger(s) ([4d99408](https://github.com/RockinChaos/ItemJoin/commit/4d994088d7af8ffeee9c00f0406e1d7ed9cc1faa))
* deprecated compatibility ([cd7e1a8](https://github.com/RockinChaos/ItemJoin/commit/cd7e1a8964fd307c2e455f0c00cea95e56e7cc9b))
* revealing ghost items ([deeaec3](https://github.com/RockinChaos/ItemJoin/commit/deeaec3d3dc0ca5a4e901eddffa03a53fda12b0e))
* CarbonSpigot Support ([38b34c7](https://github.com/RockinChaos/ItemJoin/commit/38b34c77f1786f2c49b168e88799d0dfdd4c730d))
  * Implements a fallback for when the #isEmpty method is missing from the Bukkit Inventory.
* Menu ConcurrentModificationException ([2ba14c3](https://github.com/RockinChaos/ItemJoin/commit/2ba14c39a8ff71ac65b84c1bf7505ae14f84143f))
* null item when animating ([c5105b4](https://github.com/RockinChaos/ItemJoin/commit/c5105b4c35371835fc8a3ea9ccd90869323ba6ad))
  * Sometimes animations would cause an item to return null.
* invisible menu items ([f8edb6f](https://github.com/RockinChaos/ItemJoin/commit/f8edb6f059e76f50ff7045109e5dc204680585ab))
* disabled regions ([9f6364d](https://github.com/RockinChaos/ItemJoin/commit/9f6364d7ff5559c9399ddeb518ef8f67236612d4))
* Metrics Logging ([6e0b69e](https://github.com/RockinChaos/ItemJoin/commit/6e0b69e2fd8c2697e092dfcd6bd6f7f0c27414f7))
  * Setting Metrics-Logging to false in the config.yml ended up doing nothing because the value wasn't being checked programmatically.
* menu saving ([3e26789](https://github.com/RockinChaos/ItemJoin/commit/3e267896d453d47b936aa516c68b427cefdf4cc3))
  * Trying to save a modified or new custom item via /itemjoin menu would incorrectly fail when an item count or command cost was not specified.
* region messages ([8e510a6](https://github.com/RockinChaos/ItemJoin/commit/8e510a6ad9ede82f96d6198a0d21a282d35b291e))
  * Region triggers for custom items were causing a lot of message spam for overwrite or inventory full failures in addition to debugging messages. This would happen every time the player moved which was not intended.
* Active-Commands first-join ([1475481](https://github.com/RockinChaos/ItemJoin/commit/1475481c03e8c2d23cfa528f631b187a895df39a))
  * The first-join trigger/executor was being ignored for Active-Commands defined in the config.yml. Proper function is now restored, first-join will only execute once per-world.
* slot clearing blacklist ([d86298f](https://github.com/RockinChaos/ItemJoin/commit/d86298fab406ae06129a4400449f3b6fe490c2b6))
  * Defining custom slots to be blacklisted from clearing as in; HELMET, CHESPLATE, LEGGINGS, BOOTS, and OFFHAND would be ignored.
* SkinsRestorer API ([3eee1f8](https://github.com/RockinChaos/ChaosCore/commit/3eee1f8b0ee2973f9d20e6376deadffa0ed58527))
  * When SkinsRestorer is in proxy mode or stuck loading it throws errors when initializing.


**Changed:**
* renamed respawn-point to respawn-wild ([3bdefee](https://github.com/RockinChaos/ItemJoin/commit/3bdefeed3955de7f25732d3e2ccf79c935c77f77))
  * This naming scheme was counter intuitive and confusing.
* GitLab to Jenkins ([b9ab699](https://github.com/RockinChaos/ItemJoin/commit/b9ab699d9f8bd48d39f6a5a5e597f6f54c1659f7))

---

<p align="center">
ItemJoin-v6.1.0-RELEASE
</p>

<p align="center">
<b>Notice:</b> This release contains a major change to item permissions. If you define a custom permission-node for an item, this will be required in order to get the item, ignoring any permission settings in the config.yml. It is now expected that by setting a custom permission-node you actually want to have permissions be required for that item.
</p>

## Changelog

**Added:**
* 1.21 & 1.21.1 Support.
* Folia Support.
  * Folia is a new fork of PaperSpigot that adds regionized multithreading to the server.
* no-clear itemflag
  * Prevents the player from using any plugins /clear commands to remove the custom item.
  * Executing /clear will now clear all items excluding any custom items with the no-clear itemflag.
* `%state%` placeholder for toggle command messages.
* erase-drops itemflag
  * This itemflag entirely removes the item from the player when they try to drop it or on-death.
  * Unlike the self-drops counterpart, the item is not given back.
* Polish Language translation.
  * Thanks [@Coreli0](https://github.com/RockinChaos/ItemJoin/commits?author=Coreli0)!
* selectable-delay
  * You can modify your selectable itemflag individually for each item by specifying `selectable-delay: 1` on your item to increase the amount of time the user is allowed to have the item selected before they are forced to unselect it.
  * By default, the selectable itemflag no longer has a delay, you can add this delay to increase the amount of time the user can select the item. For each numerical value (1..., 2..., 3...) adds 10 ticks, so 1 is half a second, 2 is a full second, 4 is two seconds, etc.
* disabled-regions
  * This was added as a replacement for region-priority, the idea of this is to allow the specification of enabled-regions while having the ability to disable specific regions inside the enabled-regions. There are other use cases for this but it was the main reason for being added.
  * This prevents region-enter and region-access items from being given in those regions, (region-access will have them auto-removed).
  * This also allows region-leave and region-egress items to be given in those regions (works best if they are a sub-region inside an enabled-region)
* on-join item command
  * You can now add on-join item commands to custom items.
  * This will only trigger if the player already has the custom item while joining the server, not after getting the item.
  * This respects and waits for AuthMe authorization.
* item command permissions
  * Every command action can have its own permission or set of permissions required to execute the command. In the example below I use interact, but this can be anything like interact-right, interact-left, inventory, inventory-creative, etc.
  * You can use a `!` symbol in front of the permission to invert the condition, making the permission strictly not required to execute the command. If they have that permission and it's not set to false then they will not be allowed to execute the command.
  * Example;
```
    interact:
    - 'console: eco give %player% 5000'
    interact-permission: 
    - '!itemjoin.group.owner'
    - 'itemjoin.group.newbies'
    interact-fail-message: '%prefix% &cfailed to execute the interact-right commands.'
```
* Inverted permission-node on custom items.
  * You can now use the `!` symbol to invert the permission requirement from permission-node on custom items.
  * Example; `permission-node: '!fish.cakes'` - players without this permission will be given the item.
* Entity selectors can now be used in plugin commands.
  * Example; `/itemjoin get item_1 @a[team=afk]`
* `commands-cost` can now accept placeholders and double values.
  * Example; `commands-cost: '%player_deaths%'` - increases the cost to execute a command each time the player dies.
  * Example; `commands-cost: 1.5` - will charge exactly $1.5 from the economy balance.



**Fixed:**
* AuthMe authentication.
  * AuthMe authentication was bypassed when any region trigger was defined.
* stackable itemflag duplication.
* self-drop itemflag
  * With an open GUI menu from any plugin you could drop the item from your inventory via your cursor.
* placement itemflag
  * Containers can now be opened when the placement itemflag is present.
  * Previously the itemflag would prevent containers like chests from being opened.
* item conditions
  * If a placeholder had a colon inside it, the conditions would fail to parse.
* AutoCraft bug
  * Inventories smaller than 4 slots would cause the AutoCraftEvent to break, for example a furnace.
* Data loading
  * Added a short delay to allow items to properly generate before finalizing the data.
* fireworks use-cooldown
  * The use-cooldown would fail to function with fireworks if the player was actively flying with an Elytra.
* region triggers debugging
  * Disabled "player has item" debug messages for region triggers as they are not necessary and are quite spammy.
* `/ij get` fail count
  * Using `/ij get`, `getAll`, or `getOnline` with a non-ItemJoin item occupying the custom item slot would incorrectly say the player has all items.
  * Now the number of failed items to be given will be displayed if the custom item slot is occupied.
* accidental removing of vanilla recipes.
  * Furnace, stone cutter, and enchant recipes were accidentally being removed on `/ij reload` resulting in them being non-functional.
  * The way recipes are removed has been changed to only remove ItemJoin recipes.
* crafting items death-keep and death-drops
  * Crafting items were not being returned despite having the `death-keep` itemflag defined.
  * Crafting items were not being cleared if `death-drops` was defined.
* death-keep breaking item animations.
* death-keep online check.
* death-keep itemflag with multi-slots
  * Multi-Slots were not being properly restored, instead they were being stacked.
* AuthMe authentication
  * If a user hasn't logged in but hovered over a slot that previously had an ItemJoin item, the Item Commands could be triggered.
  * AuthMe does not remove items from the player inventory, they simply are made invisible (ghosts).
* Illegal characters in chat.
  * Only occurred with alternative versions of Spigot, like PaperSpigot.
  * The issue typically was with using chat colors in item commands.
* `/ij get` enabled-worlds checks.
  * The get commands were not checking to see if the player was in an enabled world for the item.
* `Clear-Items` region clearing.
  * Items were constantly being cleared and restored instead of only doing so once.
  * The original functionality of Region-Enter clearing has been restored.
* `/ij dump` (paste api)
  * Servers would crash in some geo-blocked locations.
* count-lock bug with projectiles.
  * 1.20.5/1.20.6 broke the built-in API for blocking item consumption so a custom method has been added to replace this.
* `inventory-creative` commands.
  * A bug would occur when shift+clicking "Destroy Items" in creative mode while having an item defined with `inventory-creative` commands.
  * Clicking "Destroy Item" would cause any item in the player inventory with `inventory-creative` defined to execute.
* Check for updates bug.
  * Major version jumps would not be handled properly causing the updater to get confused.
* Purge commands.
  * Trying to purge an entire data-set (not specifying a player) would result in a "command not found" error.
* ChestSort API double-clicking bug.
  * Would cause custom items to duplicate when sorting.
* Concurrent Exceptions.
* Permission pages.
  * Would list duplicates.
* Many many miscellaneous legacy Minecraft bugs.


**Changed:**
* selectable itemflag.
  * Removed delay and added other special cases like click-dropping items and giveTo triggers.
* In `/ij menu` the CustomModelData definition will now show a preview of the model data.
* Rewrote timers to function better.


---

<p align="center">
ItemJoin-v6.0.7-RELEASE
</p>

## Changelog

**Added:**
* `Permission-Switch` trigger.
  * Adding this trigger to a custom item will allow it to be given at the moment the permission is granted to the user.
  * If the permission is revoked the custom item will be automatically removed.



**Fixed:**
* 1.17.0 - 1.17.1 bug with not being able to join the server when defining a custom book item.
* JSON Books being non-functional for Legacy Minecraft versions 1.8 - 1.20.4.
* Menu would break if items are empty or null in the items.yml.
* Menu region-egress trigger being broken.
  * Was incorrectly referenced as region-engress instead of region-egress.
* Menu disable triggers not removing all triggers.
  * A few new trigger values were missing instead, the list is just cleared rather than being checked.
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
* Dump URL is now interactable.
  * Easier to copy the URL.


---


<p align="center">
ItemJoin-v6.0.6-RELEASE
</p>

## Changelog

**Added:**
* `on-drop` item command.
  * If you drop an item with on-drop command(s) specified these will execute.
  * Example;
```
  example-item:
    id: DIAMOND_SWORD
    slot: 0
    on-drop:
      - 'message: &cCome back! You left me behind!'
```
* `model-data`, `durability`, and `data` saving using the in-game menu.
  * Previously this information was not saved when trying to import an existing item.
* Snapshot update checking.
  * If you ever download a snapshot from our [integration server](https://ci.craftationgaming.com/downloads) ItemJoin now checks for updates to see if a new snapshot is available.
  * If a snapshot update is found it can be automatically fetched via `/itemjoin upgrade`.
  * Additionally, if a snapshot is outdated because it has officially hit the release stage, you will be moved off of the snapshot branch to update to the official release. You will **not** be automatically moved to the next snapshot branch (Aka v6.0.6 to v6.0.7). If you wish to move to the new snapshot versioning you will need to manually download it. This is done to encourage updating to the official release since initial snapshots after an official release are typically unstable.


**Fixed:**
* Bug with custom items being held in a cursor was not being removed.
* Trigger conditions being erased when saving using the menu.
* MCAntiMalware false-flag bug.
* VirusTotal false-flag bug.
* World-switch null item bugfix.
* Item Statistics being lost when reloading (Enchantments, Placeholders, etc).
* `no-hat` itemflag bugfix.
  * If this was enabled on the item and you typed in chat or executed a command that contained the characters `hat` the message or command would be blocked.
  * EX; `What are you doing?` would be blocked due to `hat` existing inside `what`.
  * Now supporting types are defined, currently EssentialsX `/ehat`, CMI `/cmi hat`, and General `/hat` are currently blocked, more can be added if needed in the future.
* Null animations bugfix.
  * Items could continue to try to animate even when the player was offline or the item didn't exist for the player.
* Death-Chest / Tombstone plugin bugfix.
  * `death-drops` / `death-keep` itemflags now properly prevent the item from being stored in a death chest from plugins like AngelChest.
* Custom consumable potion effects bugfix.
  * These were functioning outside their defined enabled-worlds.
* Null crafting items bugfix.
* NMS bugfix.
  * The NMS checker would always think it was running a developer version.
  * This function exists to alert the player if they are using ItemJoin on a server version newer than what ItemJoin has been compiled and tested against.
* Arbitrary item stacking bugfix.
  * Items with the arbitrary slot specified were not automatically stacking where applicable, instead they were always given in a new slot when using the `/itemjoin get` command.
* Move-next itemflag bugfix.
  * If the player had already been given the item, it would try to move itself to the next available slot despite not needing to be given.
* Limit-switch bugfix.
  * This was just straight-up broken and non-functional when WorldGuard was enabled on the server.
* Limit-modes bugfix.
  * Old gamemode references were being used when respawning or switching worlds due to the item delay causing the item to be given (or not given) when it was supposed to.
  * Gamemodes are now properly checked at the exact time the item is to be given or removed.
* Null NBT bugfix.
  * Some item types were being detected as ItemJoin items because they had NBT data even though it didn't match ItemJoin's data.
  * NBT data is now properly checked and verified.
* Miscellaneous Menu bug fixes.
* Bug with how items are displayed as loaded.
  * The incorrect number of items successfully loaded were listed in console at startup.
  * All items would be listed if they were successfully read instead of listing items that were successfully loaded into memory.
* `disposable` itemflag duplication bugfix.
  * Items using the `disposable` itemflag but not having the `item-store` itemflag defined could result in item duplication when storing the item into chests or clicking on item-frames, armor stands, and other entities.
* Major recipe bugfix for recipes with custom ItemJoin items defined.
  * These simply wouldn't work and would break the default crafting table functionality.


**Changed:**
* `death-keep` itemflag.
  * This now functions more as a death-keep itemflag as the name implies.
  * Only items that currently exist at the time of death with the death-keep itemflag will be kept upon respawning.
  * If they do not meet the conditions to be given (enabled-worlds, enabled-regions, or limit-modes) the item will not be kept.
* PlayerAutoCraftEvent whitelisting.
  * Plugins that utilize the PlayerAutoCraftEvent to open GUI menus can now request to be added to the whitelist.
* Region triggers are now handled differently.
  * Instead of checking the regions when entering/leaving them the regions are always checked on player movement every 10 ticks.
  * This may result in higher timings but this makes the triggers more accurate reducing bugs and glitches.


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