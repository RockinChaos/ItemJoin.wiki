![](https://i.imgur.com/7rOdaq5.png)

**# Still being transferred from the spigotmc wiki, see the page here; https://www.spigotmc.org/wiki/learning-the-items-yml/**

<p align="center">
If you feel like something is missing and needs to be added or clarified please send me a message on <a href="https://www.spigotmc.org/conversations/add?to=RockinChaos">spigot</a> or <a href="https://discord.gg/D5FnJ7C">join our discord server</a> and I will add it.​
</p>
<p align="center">
If you are having troubles setting up the items, such as spacing or not knowing what an item really needs to function properly, you can put the item that you want to be given in your hand and type the command;
**/ItemJoin save <item-name>** and it will save its self to the items.yml with a few default values to get you started!
​</p>
<p align="center">
<b>Notice:</b> Item-ID's will continue to function on Minecraft v1.13 and above, however, they will no longer be supported as Item-ID's do not exist in Minecraft v1.13+. It is recommended to move away from the use of Item-ID's as soon as possible.
</p>

**Index:**
* [Creating an Item]()
* [Defining an Items Slot]()
* [Defining an Items Enabled Worlds]()
* [Defining an Items ItemFlags]()
* [Defining an Items Triggers]()
* [Defining Gamemode Limitations]()
* [Establishing ItemPermissions (Required!)]()
* [Establishing ItemCommands]()
* [Custom Placeholders]()
* [Creating a Custom Book]()
* [Creating a Custom Firework]()
* [Creating a Custom Map (Images)]()
* [Creating a Custom Skull (Player Heads)]()
* [Creating a Custom Skull (Skull Textures)]()
* [Creating a Custom Arrow]()
* [Creating a Custom Firework Charge]()
* [Creating a Custom Golden Apple (Effects)]()
* [Creating a Custom Banner (Patterns)]()
* [Creating Custom Dyed Armor]()
* [Dynamic Item Explanation]()
* [Animated Item Explanation]()

---

## Creating an Item

<p align="center">
An Item is fairly simple to create, to create an item you must first list the world identifier. This is the name of the world that you want to receive these items in. The next identifier you must add is the item's identifier, to signify the creation of the items. Now you can simply list the name of the items you wish to create.
</p>
<p align="center">
The items must have an ID and SLOT to receive the item while in-game. You can also list the enabled-worlds you want each item in, or if you don't list the enabled worlds it will be given to all worlds by default. All of the features are optional and simply for greater configuration. Shown below is an example of creating three items.
</p>
<p align="center">
Also, note; Material (ID)'s are able to be animated (change material types upon a given interval) see the Animation Section at the bottom of this page.
</p>

Here is an example of some items:

```
items:
  any-text:
    id: 284
    slot: 0
    enabled-worlds: world_name_here, another_world_name
  another-item:
    id: SEEDS
    slot: 2
  wheat-item:
    id: WHEAT
    slot: 4
    enabled-worlds: world, world_nether, world_the_end
```
Now I as I said you can add more options to your items to make them so much more custom.
You can set a custom name, add lines of lore, enchantments, define custom permission nodes to receive the items, as well as the count/amount of each item you get. There is also an option to use the data-value of an item, this is useful to get items such as wool.

If you are wanting to include the data-value to the item which is specific to certain items such as coloring wool, you will want to include this in the id of the item. The id and data-value should be included in either quotations or apostrophes because this is a limitation of YAML files. It should look like such `'160:15'` or `"160:15"`. The id of the item supports numerical as well as a string version along with the data-value so it can also look like this; `'STAINED_GLASS_PANE:15'`.

We also have durability, you set this to the amount of durability you want the item to have taken, such as if the item has 32 durability and you set the durability to 5 it will have 27 durability when you receive the item.

If the item is a consumable item or a type of interactable such as an eye of ender, you can put an item use-cooldown on it. In the example, the player has to wait 10 seconds each time they want to use an eye of ender. This prevents any and all special uses of the specified item while the item is on cooldown, this option is not limited to any certain items.

Example:

```
items:
  special-item:
    id: 381
    slot: 0
    use-cooldown: 10
    enabled-worlds: world_name_here
```

Lastly, you can also define certain items with a probability to be put into a lottery, then the item that won will be given to the player. Items that do not have probabilities defined will be automatically given to the player and If the item has a probability, only one of those items can be given. Items probability are based on weight rather than a percentage, so you can use any number as long as it is a positive integer. If you define any item(s) without a probability, the item(s) will be given along with the item that wins the probability roll. This also works for adding additional slots, so if the item that was chosen has multiple slots those multiple slots will be given if its a multi-slot item.

Example of random items to be given (as shown in the example image);

```
items:
  sword-of-a-god:
    id: DIAMOND_SWORD
    slot: 0
    name: '&eYou have been chosen..'
    probability: 15
    triggers: join, world-change
    enabled-worlds: world, world_nether, world_the_end
  herobrine-apple:
    id: GOLDEN_APPLE
    slot: 0
    name: '&cHerobrine Apple'
    probability: 55
    enabled-worlds: world, world_nether, world_the_end
  filler-pane-item-four:
    id: DIAMOND_PICKAXE
    slot: 0
    name: '&fUseless Pickaxe'
    probability: 110
    triggers: join, world-change
    enabled-worlds: world, world_nether, world_the_end
```