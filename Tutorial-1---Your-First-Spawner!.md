This tutorial will guide you through making your first CustomSpawners spawner!

***

## Steps
1. Before you can make a spawner, you must make a **SpawnableEntity**. A SpawnableEntity is a mob type that CustomSpawners can use. 

  1a. To create an entity, open chat and type "/cse create Pig". This will make a new Pig entity type. You should see a message like "Successfully created a new Pig entity with ID 0!" **Keep note of the ID number!**.

  1b. Next, we will select the entity. To do this, enter "/cse sel 0" into chat. This selects the Pig we just made. You can use the select command to select any SpawnableEntity ID.

  1c. Third, let's give this entity a name, shall we? Type in "/cse name Pig" to name the entity "Pig". Names in CustomSpawners allow you to more easily define which object you are talking about in chat.

  1d. Lastly, we should take a look at all the properties the new entity has. For this, type in "/cse info". You should get a massive list of properties, but don't get overwhelmed! Most of them can stay default. We just want a normal pig entity, so we don't need to change anything.

  _For more information on SpawnableEntities, see the entities section of [Commands and Permissions](https://github.com/thebiologist13/CustomSpawners/wiki/Commands-and-Permissions/)_.

2. Now that we have a SpawnableEntity to use, we can create a **Spawner**! A CustomSpawners' Spawner is a virtual mob spawner managed by the plugin.

  2a. To make the Spawner, look at the block you want to be a Spawner. _It can be ANY type of block_! Then, enter "/css create" into chat. This creates a new, **inactive** spawner of type of SpawnableEntity you have selected where you are looking. You should see a success message after this similar to the one for creation of an entity. **Keep note of this ID number too**!

  **NOTE:** If you don't still have the Pig entity we created a minute ago selected, you can enter   "/css create Pig" instead because "Pig" is the name of our entity.

  2b. Let's make it easy on ourselves and select the spawner we just made. Use "/css sel 0" for that.
  
  2c. We can also give the new Spawner a name! To do so, use "/css name PigSpawner". This names the Spawner "PigSpawner".
  
  2d. We need to change some properties of this spawner, so let's see the Spawner info. For that, type "/css info" into chat. Again, you should see a long list of properties.

  2e. Unless you are making your Spawner in a deep, dark, dank, cave, we need to make the Spawner able to spawn mobs in more well-lit conditions. For this, type "/css maxlight 15" in. If you did the spawner info command again, you should now see that the maximum light property is now 15!

  2f. Finally, we can make the Spawner active! If the Spawner is inactive, it will not spawn mobs in any circumstances. To set it active, use "/css on". After about 6 seconds, you should see 2 pigs spawn within 8 blocks of the Spawner!

  _For more information on Spawners, see the spawners section of [Commands and Permissions](https://github.com/thebiologist13/CustomSpawners/wiki/Commands-and-Permissions/)_.

***

**Congratulations!** You have created your first CustomSpawners Spawner block!
