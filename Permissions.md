![](https://i.imgur.com/7rOdaq5.png)

Still being transferred from the SpigotMC wiki, see the page here; https://www.spigotmc.org/wiki/commands-and-permissions/

<p align="center">
Permissions are <b>case sensitive</b>, including the world names!​
</p>

---
#### `itemjoin.<world>.<item>`
**Description**:  
These are the permission(s) required for player(s) who are not a server administrator to receive the item(s).

**Argument(s)**:
* `<world>` - The world that the player(s) have permission to get the custom item in.
* `<item>` - The name of the item in the items.yml, this is the identifier, **NOT** the actual items custom name! By default defining this with a star will the player permission to get ALL items in that world.

**Information**:  
- [ ] `Given by default`

While this permission is NOT given by default, ALL items have their permission requirement disabled by default. In order for this permission to work (only if you intend on using item permissions), in the config.yml set Permissions.Obtain-Item to TRUE.

If you want to have a custom permission node for each item, you can set up individual ones which will supersede the default node shown above. All you have to do is add the permission-node to your item, in this case, we will call it `itemjoin.specialty` but it can technically be anything such as `chicken.fingers`. The permission you choose will need to be given to the player and added to the item in this format `permission-node: 'itemjoin.specialty'`. Lastly, custom permission nodes can be used interchangeably with the default permission nodes in the instance where you only want a few items to have custom permission nodes.

**Example(s)**:  
```
itemjoin.world_the_end.*
itemjoin.world_the_end.ultra-item
```
```
  example-item:
    id: DIAMOND_SWORD
    slot: 0
    permission-node: 'itemjoin.specialty'
```
---
#### `itemjoin.bypass.inventorymodify`
**Description**:  
Shows the plugin information, specific version, and author including a redirect to the help menu.

**Information**:  
- [x] `Given by default`

Any player with this permission will bypass the inventory-modify itemflags and item movement restrictions for all items, allowing them to be able to move any item in their inventory.