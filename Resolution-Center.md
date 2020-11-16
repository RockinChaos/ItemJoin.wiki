![](https://i.imgur.com/7rOdaq5.png)
---

<p align="center">
Bugs or issues left in a review will not be answered.<br>
If you <a href="https://github.com/RockinChaos/ItemJoin/issues">open a bug report</a> I will work to resolve it and get back to you ASAP.<br>

![](https://i.imgur.com/GiyZu8u.png)<br>

---
</p>



## > Item Permissions
<b>Scenario 1:</b> I installed the plugin but I am not receiving any of the items.

Example; De-oped players or players with the default permissions plugin group rank, do not get the items when they join but oped players do.

This is happening because you didn't set up the permissions correctly. If you have a permissions-node defined under the items you must use that permission in the permissions group. Otherwise, you have to use one of the two default permissions;

```
itemjoin.WorldName.Name:
description: Replace Name with the name of the specified item and WorldName with the name of the world to receive that item.
default: false

itemjoin.WorldName.*:
description: Gives permission to get all the items from the specified world.
default: false
```

(I recommend `itemjoin.worldname.*` as it would be easier)

or you can set your own custom permission nodes for each item. See; https://github.com/RockinChaos/ItemJoin/wiki/Commands
just add `permission-node: 'itemjoin.ultra'` to your item. You can change the permission node to whatever you want just add the permissions to a permissions plugin afterward.

Remember permissions are also case sensitive, even the world name!
This is because of java restrictions and hopefully will change in the future. Sometimes certain permissions plugins fix this but in reality, it depends on the permissions plugin you use.

---

## > Item Permissions
<b>Scenario 2:</b> I installed the plugin but all players are getting items regardless of permissions.

Example; De-oped players or players with the default permissions plugin group rank, keep getting the items.

This is happening because you have permissions disabled in your config.yml.
Simply set `Permissions.Obtain-Item` to true for non-OP players to require permissions for the items and set `Permissions.Obtain-Item-OP` for OP players to require permissions for the items.

## > Config File(s) Resetting, Not Saving
<b>Scenario:</b> I modified one of my config files, but it keeps resetting itself.

Example; I have added new items to my items.yml or removed some of the default items from the items.yml and it is causing my items to not save. It resets itself back to the default items.yml and a new one is generated with numbers.

This is because, when you modified the config file, you lost some spacing; "Correct Structure". YAML files are very, very specific and if there is a single missed space it won't be happy and it will throw a lot of error codes.

An easy fix for this is to copy your modified YAML file, it should have been saved (with numbers) such as; `items231233.yml`.

Paste the copied config file this into the following link; https://codebeautify.org/yaml-validator
You can also use this generic YAML parser but it's not as pretty as code beautify.
It is possible that code beautify will miss certain errors so follow this link; http://yaml-online-parser.appspot.com/
Then click Validate and it will tell you exactly where the issue exists.



## > Placeholder Issues
<b>Scenario:</b> I am having issues with PlaceholderAPI and placeholders not formatting correctly.

Example; I have a problem with placeholders, My PlaceholderAPI is up to date, as well as ItemJoin and this is what I see;

![](http://i.imgur.com/J67cD2y.png)

You are seeing this issue because you need to download vault-extension from the cloud, you can do this by typing `/papi ecloud download Vault`. PlaceholderAPI will then download this extension and you will need to restart your server for this to take effect, now any vault placeholders will work!

If you need other extensions just look through the list `/papi ecloud list all`.



## > Chest Commands GUI Issues
<b>Scenario:</b> I am having issues with [Chest Commands GUI](https://dev.bukkit.org/projects/chest-commands).

Example; I have a custom command bound to a menu but when I execute the command using an ItemJoin item it says `unknown command!`

The best way I can explain it is the custom commands that are registered from his plugin are not real. They are ghost commands that are registered after ALL of your plugins are done being enabled. Therefore we cannot grab the command or communicate with it in any way.

The easy solution though is to use ChestCommands RAW commands.
You would want to use /cc open [file] and [file] is the name of the file in the ChestCommandsGUI folder, such as I named this menu options.
So as shown below I would replace [file] with my options menu;

```
      commands:
        - 'player: cc open options'
```


or

```
      commands:
        - 'cc open options'
```


As long as its not a custom command you created within ChestCommands, it will work.
If you still don't understand or need more help on this issue? See this completed ticket; here



## > MyCommand Issues
<b>Scenario:</b> I am having issues with [MyCommand](https://www.spigotmc.org/resources/mycommand.22272/).

Example; I have created a custom command but when I execute the command using an ItemJoin item it says unknown command!

MyCommand has implemented a way for other plugins to use their commands via raw commands.

Use this;
```
      commands:
        - 'console: mycmd-runas player %player% /putcommandhere'
```
replace putcommandhere with the name of the command in the MyCommand file, not the header but the actual command such as;

```
gamemode_alias:
command: /gm
type: ALIAS
alias: /gamemode
permission-required: true
```

I created this in the MyCommands.yml. I need the /gm part.

So I would put it in my ItemJoin items.yml like this;
```
      commands:
        - 'console: mycmd-runas player %player% /gm %player% 1'
```
This will set the user who ran the item command to creative.
%player% gets the user who ran the item command.
Make sure you include a / when you type the command from MyCommands.
console: mycmd-runas player %player% / is required as it is the basics to start at.
So basically console: mycmd-runas player %player% /putcommandhere



## > I Need Help
If your issue is not listed please send me a direct message or open a bug report on [ItemJoin's Github Repository](https://github.com/RockinChaos/ItemJoin/issues) and I will get back to you ASAP. If you need to get a hold of me quickly, feel free to join the [Discord Server](https://discord.gg/D5FnJ7C)!