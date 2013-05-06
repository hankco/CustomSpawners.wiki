CustomSpawners has many commands, however all commands branch off of **/customspawners**, **/spawners**, and **/entities**. All commands have many aliases too, so if you are unsure what the exact syntax might be, try just typing in what you think the command is :)

Key for Usage Below:  
**< >** - Arguments between the less than and greater than signs are required. The default value will be used otherwise.  
**[ ]** - Arguments in brackets are optional. Usually they are a spawner or entity ID. If it is an ID but you have a object selected, the ID must be prefixed with " **t:** ".  
**Permissions** are in _italics_. For any of the spawner or entity permissions, you can append ".[id]" to the end to give a user or group permissions for the spawner with that ID. For instance, to give permission to set the spawn rate of spawner 1: "_customspawners.spawners.setrate.1_" 

Giving the permission without an ID number will apply to all spawners.

One more note: Almost all commands of CustomSpawners can be used from console. 

## Commands of /customspawners

/customspawners commands apply to the plugin itself or have help information. Aliases for this command are **/cs**, and **/csplugin**. The base permission for this command is _customspawners.customspawners_.  
  
**help [page]** - Displays the help message. _customspawners.help_

**reload** - Reloads spawners and entities. _customspawners.reload_

**import** - Loads CustomSpawners data from the world. Adventure maps made with CustomSpawners may have a "cs_data" folder in the world to load this data from. If not, nothing with be loaded. Use this to load the Spawners into the server after the map maker used an export command. _customspawners.io_

**export** - Exports all the created spawners to the world folder. This is useful if you are creating an adventure map and you want users to be able to load the spawners you made into the world. Note that this is CustomSpawners data! If the user tries to load up a world with this data on a single player world or a server without CustomSpawners, nothing will happen. Use the convert commands below to have vanilla mob spawners. _customspawners.io_

## Commands of /spawners

/spawners commands apply to spawners . Aliases for the command are **/css**, and **/csspawners**. The base permission for this command is _customspawners.spawners_.

**create < id of entity >** - Create a new spawner out of the block you are looking at. _customspawners.spawners.create_

**select < id of spawner >** - Select a spawner for easier modification. _customspawners.spawners.select_

**remove [id]** - Remove a spawner from the server. _customspawners.spawners.remove_

**info [id]** - See the info on a spawner. _customspawners.spawners.info_

**setname [id] < name >** - Set the name of a spawner for easier identification. _customspawners.spawners.setname_

**convert [id] [minecart or fallingblock]** - Convert a CustomSpawners spawner into a vanilla mob spawner. Add "minecart" after the ID to make the spawner into a spawner minecart or "fallingblock" to make a falling block with the spawner data. _customspawners.spawners.convert_

**setactive [id]** - Turn a spawner on. _customspawners.spawners.activation_

**setinactive [id]** - Turn a spawner off. _customspawners.spawners.activation_

**sethidden [id]** - Hide a spawner from those without permission. _customspawners.spawners.hidden_

**setunhidden [id]** - Unhide a spawner. _customspawners.spawners.hidden_

**listnear** - List spawners near to you. _customspawners.spawners.listnear_

**listall** - List all created spawners on the server. _customspawners.spawners.listall_

**setmaxlight [id] < value >** - Set the maximum light level that a spawner can create mobs at. _customspawners.spawners.setlightlevel_

**setminlight [id] < value >** - Set the minimum light level that a spawner can create mobs at. _customspawners.spawners.setlightlevel_

**setmaxmobs [id] < value >** - Set the maximum mobs a spawner can have. _customspawners.spawners.setmaxmobs_

**setmobsperspawn [id] < value >** - Set how many mobs are spawned each time. _customspawners.spawners.setmobsperspawn_

**setmaxdistance [id] < value >** - Set how far players can be from a spawner for it to spawn. _customspawners.spawners.setdistance_

**setmindistance [id] < value >** - Set how close players can be from a spawner for it to spawn. _customspawners.spawners.setdistance_

**setlocation [id]** - Move a spawner to the block you are looking at. _customspawners.spawners.setlocation_

**setradius [id] < value >** - Set the spawn radius of a spawner. _customspawners.spawners.setradius_

**setrate [id] < value >** - Set how fast a spawner will spawn in ticks. 20 ticks = 1 second. _customspawners.spawners.setrate_

**setredstone [id] < true or false >** - Whether the spawner needs to be powered to spawn. _customspawners.spawners.setredstone_

**spawnonpower [id] < true or false >** - Whether the spawner will spawn mobs as soon as redstone is pulsed to it. _customspawners.spawners.spawnonpower_

**settype [id] < entity ID >** - Set the type of mob for the spawner to spawn. _customspawners.spawners.settype_

**addtype [id] < entity ID >** - Add a type of mob to a spawner. _customspawners.spawners.addtype_

**forcespawn [id]** - Force the spawner to spawn a mob, regardless of conditions. _customspawners.spawners.forcespawn_

**activateall** - Turn on all spawners on the server. _customspawners.spawners.activateall_

**deactivateall** - Turn off all spawners on the server. _customspawners.spawners.deactivateall_

**removemobs [id]** - Remove all the mobs spawned by the specified or selected spawner. _customspawners.spawners.removemobs_

**removeallmobs** - Remove ALL mobs spawned by CustomSpawners. _customspawners.spawners.removeallmobs_

**setspawnarea [id] < true or false >** - Set whether a spawner will use a spawn area versus a spawn radius. Also sets the area's points to those you have selected. Position 1 will be the spawn location of mobs if you convert the spawner. _customspawners.spawners.setspawnarea_

**pos1** - Set spawn area selection point one to where you are standing. _customspawners.spawners.pos_

**pos2** - Set spawn area selection point two to where you are standing. _customspawners.spawners.pos_

**clone < id >** - Create a new spawner out of the block you are looking at with the same properties as the spawner you specify for < id >. _customspawners.spawners.clone_

**wand** - Toggle whether to use the spawn area selection wand or not. If enabled, blocks will not break when left-clicking with the selection tool. _customspawners.spawners.wand_

**setspawntimes [id] < time,time,time,... >** - Set specific spawn times of a spawner. Spawn times are exact times during a Minecraft day to spawn mobs at. For example, adding "0" as a spawn time will spawn mobs at dawn, regardless if the spawner is active or not. _customspawners.spawners.spawntime_

**addspawntimes [id] < time,time,time,... >** - Add a spawn time. _customspawners.spawners.spawntime_

**clearspawntimes [id]** - Clears the spawn times. _customspawners.spawners.spawntime_

**addmodifier [id] < property >=< expression >** - Add a modifier to the spawner. See [the modifiers page](https://github.com/thebiologist13/CustomSpawners/wiki/Modifiers) for more information on modifiers. _customspawners.spawners.modifiers_

**setmodifier [id] < property >=< expression >** - Set the modifier of a spawner. _customspawners.spawners.modifiers_

**clearmodifiers [id]** - Clear the modifiers on a spawner. _customspawners.spawners.modifiers_

**tracknearby [id] < true or false >** - Changes whether the spawner will only track nearby mobs. This means that if one of the spawned mobs gets farther away than the value for "max player distance", the spawner will untrack it, much like a vanilla mob spawner. _customspawners.spawners.tracknearby_

**spawnonenter [id] < true or false >** - Makes the spawner spawn mobs instantly when a player enters the area defined by "max player distance". After that, it resumes the normal spawn cycling. _customspawners.spawners.spawnonenter_

**capped [id] < true or false >** - When true, this makes it so after the spawner creates the amount of mobs from "max mobs", it will remove itself and no longer spawn. _customspawners.spawners.capped_

## Commands of /entities

/entities commands apply to spawnable entities. Aliases for the command are **/cse**, and **/csentities**. The base permission for this command is _customspawners.entities_.

**create < entity type >** - Create a new spawnable entity of the type you specify such as "pig" or "spiderjockey". _customspawners.entities.create_

**select < id of entity >** - Select an entity for easier modification. _customspawners.entities.select_

**remove [id]** - Remove an entity from the server. _customspawners.entities.remove_

**info [id]** - Show the info on an entity. _customspawners.entities.info_

**listall** - List all the created entities on the server. _customspawners.entities.listall_

**setname [id] < name >** - Set the name of an entity to what you specify. _customspawners.entities.setname_

**showname [id] < true or false >** - _Doesn't work in 1.4.7!_ When CustomSpawners is updated for Minecraft 1.5, this will show the entity's name above their head. _customspawners.entities.setname_

**setfireticks [id] < fire ticks >** - Set how long an entity will be on fire for after being spawned. _customspawners.entities.setfireticks_

**seteffect [id] < potion effect type > < level > < duration in ticks >** - Set the potion effect applied to an entity. _customspawners.entities.effects_

**addeffect [id] < potion effect type > < level > < duration in ticks >** - Add a potion effect to an entity. _customspawners.entities.effects_

**cleareffects [id]** - Clears the potion effects applied to an entity. _customspawners.entities.effects_

**setvelocity [id] < x,y,z >** - Set the velocity (direction and speed of travel) of an entity. Put commas in between the x and y value, and between the y and z value. Keep in mind even low values are extremely fast: a value of 10 or more in any direction will be almost out of render distance before you see it! _customspawners.entities.setvelocity_ 

**setenderblock [id] < block ID:block damage >** - Set the block endermen are holding. _customspawners.entities.setenderblock_

**settype [id] < entity type >** - Set the base entity type of this spawnable entity. _customspawners.entities.settype_

**setage [id] < age >** - Set the age of the mob. You can use numbers, "adult", or "baby". Values below 0 are also babies and the value will count up every tick until it reaches 0, when they become an adult. _customspawners.entities.setage_ 

**sethealth [id] < health points >** - Sets the health of an entity. Two points is equal to one heart, so one point is a half heart. You can also use "maximum" or "minimum". _customspawners.entities.sethealth_ 

**setair [id] < air ticks >** - Set how many ticks of air the entity has left. You can also use "maximum" or "minimum". _customspawners.entities.setair_ 

**setprofession [id] < villager profession >** - Set the type of villager to spawn such as "Farmer" or "Priest". _customspawners.entities.setprofession_ 

**setsaddled [id] < true or false >** - Set whether a pig will have a saddle. _customspawners.entities.setsaddled_

**setcharged [id] < true or false >** - Set whether a creeper will have the charged effect. _customspawners.entities.setcharged_ 

**setjockey [id] < true or false >** - Set whether a spider will have a skeleton rider on it. _customspawners.entities.setjockey_

**settamed [id] < true or false >** - Set whether a wolf or ocelot will be tamed. _customspawners.entities.settamed_

**setangry [id] < true or false >** - Set whether zombie pigmen, iron golems, or wolves will be angry. _customspawners.entities.setangry_ 

**setsitting [id] < true or false >** - Set whether dogs and cats will be siiting. _customspawners.entities.setsitting_ 

**setcattype [id] < cat type >** - Set the breed of cat to spawn such as "red", "black", "siamese", or "none". _customspawners.entities.setcattype_

**setslimesize [id] < slime size >** - Set the size of slimes to spawn (1-256). Note they get REALLY BIG, REALLY QUICK! _customspawners.entities.setslimesize_

**setcolor [id] < color >** - Set the color of sheep. _customspawners.entities.setcolor_

**setpassive [id] < true or false >** - Set whether hostile spawned mobs will not attack unless provoked. _customspawners.entities.setpassive_

**setusingblacklist [id] < true or false >** - Whether or not to use damage blacklisting (list of things to not take damage from). _customspawners.entities.blacklist_

**setblacklist [id] < damage cause >** - Set the blacklist to contain the item you specify. Can be any damage cause like "fire", "contact", "entity_attack", "item", or "spawner_fire_ticks". _customspawners.entities.blacklist_

**addblacklist [id] < damage cause >** - Add a cause to the damage blacklist. _customspawners.entities.blacklist_

**clearblacklist [id]** - Clear the damage blacklist. _customspawners.entities.blacklist_ 

**setusingwhitelist [id] < true or false >** - Whether or not to use damage whitelisting (list of things to take damage from). _customspawners.entities.whitelist_

**setwhitelist [id] < damage cause >** - Set the whitelist to contain the item you specify. Can be any damage cause like "fire", "contact", "entity_attack", "item", or "spawner_fire_ticks". _customspawners.entities.whitelist_

**addwhitelist [id] < damage cause >** - Add a cause to the damage whitelist. _customspawners.entities.whitelist_

**clearwhitelist [id]** - Clear the damage whitelist. _customspawners.entities.whitelist_ 

**setitemlist [id] < item ID:item damage >** - Set the item list. The item list is the items that can/cannot inflict damage to an entity depending if "item" is added to the blacklist or whitelist. _customspawners.entities.itemlist_

**additemlist [id] < item ID:item damage >** - Add an item to the item list. _customspawners.entities.itemlist_

**clearitemlist [id]** - Clear the item list. _customspawners.entities.itemlist_

**usecustomdamage [id] < true or false >** - Whether or not to use custom damage values. _customspawners.entities.damage_

**setdamage [id] < amount >** - Set how much damage an entity will do. Each point in < amount > is one-half heart. _customspawners.entities.damage_

**setusingdrops [id] < true or false >** - Set whether or not to use custom drops. _customspawners.entities.drops_

**setdrops [id] < item ID >[:item damage][%drop chance] [amount]** - Set the item to drop on death. "hand" or "holding" can also be used to set them to drop the item you are holding when you enter the command. _customspawners.entities.drops_

**adddrop [id] < item ID >[:item damage][%drop chance] [amount]** - Add an item to drop on death. "hand" or "holding" can also be used to set them to drop the item you are holding when you enter the command. _customspawners.entities.drops_

**cleardrops [id]** - Clear the drops. _customspawners.entities.drops_

**setfuselength [id] < fuse ticks >** - Set the length of the fuse in ticks on TNT entities. _customspawners.entities.setfuseticks_

**setincendiary [id] < true or false >** - Set whether explosives will set the ground on fire too (like ghast fireballs would). _customspawners.entities.setincendiary_

**setyield [id] < yield >** - Set how powerful explosions will be. The yield in the explosive radius. _customspawners.entities.setyield_

**setitemtype [id] < item ID:item damage >** - Set the type of item "dropped_item" entities will be. _customspawners.entities.setitemtype_

**setpotiontype [id] < potion effect type > < level > < duration >** - Set the type of potion "splash_potion" entities will be. _customspawners.entities.setpotiontype_

**setexp [id] < value >** - Set how much experience points entities will drop on death. _customspawners.entities.setexp_

**setinvulnerable [id] < true or false >** - Set whether the entity will be completely immune to damage. Note that if you make a vanilla spawner spawn invulnerable entities, they cannot be removed with CustomSpawners. _customspawners.entities.setinvulnerable_

**setinventory [id] < item ID:item damage >** - Set the inventory of an entity. All inventory commands can also use "hand" or "holding" in place of the item ID. Items in the mob's inventory drop by default on death unless drops are specified. _customspawners.entities.inventory_

**addinventory [id] < item ID:item damage >** - Add an item to the inventory of an entity. _customspawners.entities.inventory_

**clearinventory [id]** - Clear a entity's inventory. _customspawners.entities.inventory_

**sethand [id] < item ID:item damage >** - Set the item a mob will have in hand. _customspawners.entities.inventory_

**sethelmet [id] < item ID:item damage >** - Set the item a mob will have on its head. _customspawners.entities.inventory_

**setchest [id] < item ID:item damage >** - Set the item a mob will have as a chest piece. _customspawners.entities.inventory_

**setpants [id] < item ID:item damage >** - Set the item a mob will have as pants. _customspawners.entities.inventory_

**setboots [id] < item ID:item damage >** - Set the item a mob will have as boots. _customspawners.entities.inventory_

**setwither [id] < true or false >** - Set whether a skeleton will be a wither skeleton or not. _customspawners.entities.setwither_

**setvillager [id] < true or false >** - Set whether a zombie will be a zombie villager or not. _customspawners.entities.setvillager_

**addmodifier [id] < property >=< expression >** - Add a modifier to the entity. See [the modifiers page](https://github.com/thebiologist13/CustomSpawners/wiki/Modifiers) for more information on modifiers. _customspawners.entities.modifiers_

**setmodifier [id] < property >=< expression >** - Set the modifier of an entity. _customspawners.entities.modifiers_

**clearmodifiers [id]** - Clear the modifiers on an entity. _customspawners.entities.modifiers_

**setrider [id] < riding entity >** - Set the SpawnableEntity to be riding this entity. _customspawners.entities.rider_

**setminecartspeed [id] < value >** - Set the max speed of a minecart. Default is 0.4. _customspawners.entities.minecartspeed_

## Additional Permissions

_customspawners.*_ - Grants a user or group **ALL** CustomSpawners permissions.

_customspawners.spawners.limitoverride_ - Allows a user or group to override the spawner limits in config.

_customspawners.spawners.listnear.hidden_ - Allows a user or group to see hidden spawners when listing nearby ones.

_customspawners.spawners.listall.hidden_ - Allows a user or group to see hidden spawners when listing all spawners.

_customspawners.spawners.info.hidden_ - Allows a user or group to see info on hidden spawners.