CustomSpawners provides a wide range of options in the config file. Here you will find what each property does.

***

# Properties Under Spawners

## Default Properties
The values of these properties dictate what properties a spawner should have when created.

**radius** - Default spawn radius assigned to spawners.

**redstoneTriggered** - Default true/false for whether a spawner needs to be powered.

**maxPlayerDistance** - Default value for max distance players can be from the spawner.

**minPlayerDistance** - Default value for min distance players can be from the spawner.

**active** - Default value for whether the spawner is on or not.

**maxLightLevel** - Default value for the maximum light level to spawn at.

**minLightLevel** - Default value for the minimum light level to spawn at.

**hidden** - Default value for whether spawners will be hidden from those without permission on creation.

**rate** - Default ticks between spawns.

**mobsPerSpawn** - Default amount of mobs to spawn each time.

**maxMobs** - Default maximum mobs a spawner can have.

**capped** - Default value for spawner capping. Set to true and give users permission for CustomSpawners commands so they can only make spawners with a limit.

## Spawner Limits
These values are the limits on properties for those without the override permission.

**radiusLimit** - The limit on spawn radius.

**playerDistanceLimit** - The limit on max player distance.

**rateLimit** - The minimum ticks between spawns limit.

**mobsPerSpawnLimit** - The limit on how many mobs can be spawned each time.

**maxMobsLimit** - The limit on how many mobs a single spawner can have.

## Other Options

**killOnReload** - If set to true, CustomSpawners will remove all mobs when the server is reloaded to prevent entities from being unloaded.

**deactivateOnBreak** - If set to true, spawners will be automatically deactivated when their block is broken, similar to a normal mob spawner.

**killOnRemove** - If set to true, mobs created by a spawner will be automatically removed when the spawner is removed.

**removeOnBreak** - If set to true, this spawner will be removed from the server when its block is broken.

**ignoreWorldGuard** - When true, CustomSpawners will not use WorldGuard, regardless if the server has it or not.

**ignoreHeroes** - When true, CustomSpawners will not use Heroes, regardless if the server has it or not.

***

# Properties Under Mobs
These properties are related to mobs themselves.

**blacklist** - This is a list of mobs that cannot be used on the server. This is useful if you don't want users tearing stuff up with Withers and EnderDragons! **NOTE: By default, some mobs are disabled, such as giants, ender_dragons, ender_crystals, withers, ghasts, and blazes. If you want you users to have access to them, remove them from the list.**

***

# Properties Under Players
These properties are related to players.

**maxDistance** - Maximum distance a player can be from a block to make it a spawner. 

**maxNear** - Maximum distance a player can be from a spawner to be listed when "/css listnear" is entered as a command.

**selectionId** - The item to use as a wand for selecting spawn areas. The default is 269, a wooden shovel.

**warnLag** - Should players be given a warning message and the command wait for confirmation if there is a potential to cause extreme lag? If a player has the customspawners.spawners.limitoverride permission, this is ignored for them.

**timeout** - This is how many seconds to wait for a command to be re-entered if CustomSpawners warned the player about possible lag from executing a command.

***

# Properties Under Data
These properties are related to CustomSpawners' saving and loading.

## Autosaving Properties
CustomSpawners has several autosave features.

**autosave** - Master autosave on/off. "true" is on.

**saveOnCreate** - Whether or not to save when a spawner is created.

**saveOnCommand** - Whether or not to save when a CustomSpawners command is entered.

**saveOnClock** - Whether or not to save on a timer.

**interval** - How many minutes between saves if "saveOnClock" is true.

**broadcastAutosave** - Whether to tell people when CustomSpawners is saving.

**broadcastMessage** - The message to send everyone when starting to autosave.

**broadcastMessageEnd** - The message to send everyone when autosaving is finished.

## Other Data Properties

**logLevel** - How much info to send to the console during saving and loading. "0" is no info, "1" is minimal info, and "2" is all saving and loading info.

**debug** - Whether to print debug info or not. Best to keep false because you might get a bunch of random messages to console otherwise.
