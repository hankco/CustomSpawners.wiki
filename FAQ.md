These are some frequently asked questions about CustomSpawners.

***

## Q: How do I give my mobs armor?

**A:** You can give mobs armor and other equipment using the following commands:

1. "/cse sethand [id] < item ID >[:damage value][%drop chance]" - This will set the item in a mob's hand. For example, to give an entity with ID 0 a birch log in their hand with a drop chance of 50%, you would type "/cse sethand t:0 17:2%50" or "/cse sethand t:0 log:2%50". This is because log (Item ID 17) with damage value 2 is birch log. The "%50" is the percentage of the time the item will drop. It can be decimal values like 0.00001. You also do not need the "t:0" if you have that mob selected. See the select command for more info on selection.

2. "/cse sethelmet [id] < item ID >[:damage value][%drop chance]" - This will set the item that the mob wears on its head. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

3. "/cse setchest [id] < item ID >[:damage value][%drop chance]" - This sets the chestpiece a mob is wearing. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

4. "/cse setlegs [id] < item ID >[:damage value][%drop chance]" - This sets the pants that a mob is wearing. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

5. "/cse setboots [id] < item ID>[:damage value][%drop chance]" - This sets the boots a mob is wearing. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

6. "/cse addinventory [id] < item ID>[:damage value][%drop chance]" - Add an unequipped item to the mob's inventory. Items in the mob's unequipped inventory would be equivalent to the 27 slots of inventory you have on your player, except CustomSpawners mobs have unlimited inventories to be set on spawn! Note they do not pick up infinite amounts of items because of this though. By default, these will drop on death along with the armor and hand items. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

7. "/cse setinventory [id] < item ID >[:damage value][%drop chance]" - This makes the mob's unequipped inventory **ONLY** this item, no others. The arguments for item ID, damage value, and drop chance behave exactly the same as sethand.

8. "/cse clearinventory [id]" - This empties the mob's inventory. 

## Q: Alright, cool! But how do I give my mobs ENCHANTED items and items with other metadata?

**A:** Well I'm glad you asked! This is a FAQ after all... XD

Using items with metadata is very easy in CustomSpawners. 

All you have to do is hold the item you want to give them in your inventory. Then just run the item related command you want, but replace the normal "< item ID>[:damage value]" with "hand". For instance, to put a enchanted sword you have in your hand to the hand of the mob with ID 0: "/cse sethand t:0 hand". 

Note that the syntax of replacing the item ID and damage value with "hand" applies to **ALL THE ITEM COMMANDS IN CUSTOMSPAWNERS, whether it is item type, inventory, drops, etc.** Drop chance is only for inventories and drops though.

## Q: Awesome! How do I change the drop items?

**A:** You use the following drop related commands:

1. "/cse usedrops [id] < true or false >" - **START HERE!** This tells CustomSpawners to use the drops you specify here versus the inventory the mob has. If this is false, the mob drops its inventory on death. If there are no drops set, nothing is dropped by the mob.

2. "/cse adddrop [id] < item ID >[:damage value][%drop chance]" - Adds a drop item to the list of items to drop. Syntax is the same as other item commands.

3. "/cse setdrop [id] < item ID >[:damage value][%drop chance]" - Sets the **ONLY** drop item of the mob. Syntax is the same as other item commands.

4. "/cse cleardrops [id]" - Clears the drop list. If the mob is using the drop list instead of inventory drops, then this command is run, the mob will drop nothing.

## Q: Radical! You know those mobs riding other ones...

**A:** Way ahead of you, all you have to do for that is use the "rider" entity command. 

This is used like so: "/cse rider [id] < mob rider >". For this command you need to first create a spawnable entity for the mob you want to be the rider (think the skeleton in a spider jockey). Once you have that mob, you can enter its ID number/name for "< mob rider >". Here's an example for an entity named "Foo" to ride entity "Bar": "/cse rider t:Bar Foo".

## Q: Adjective! I saw in your video that you had a water spawner... HOW DO?!?!?!

**A:** Easy! First create a spawnable entity of the type "FallingBlock". Next, set its item type to "water" with "/cse itemtype [id] water". "Water" can be replaced with any block ID or damage value too, or even "hand" for the item in your hand. In the video, I also added a slight upward velocity with "/cse vector [id] 0,0.5,0", making the block move up on the Y-Axis (up/down) at a rate of half a block/tick. All you have to do now is make a spawner for the falling block entity!

## Q: One word: FIREWORKS!

**A:** Beautiful! To make fireworks, first acquire the firework type you want an hold it in your hand. For example, a large ball yellow firework. Then, create a spawnable entity of type "Firework". Finally, set the firework in your hand to be the item type of this entity with "/cse itemtype [id] hand". Now you can just create a spawner for it and have an amazing light show!

## Q: I would like to add some potion effects to my mobs please.

**A:** Alright, there are a few commands for this one. 

1. "/cse addeffect [id] < effect > < level > < duration >" - This add a potion effect to a mob. For instance, to add a speed 5 potion effect to the entity with ID 0 for 1 minute, simply run "/cse addeffect t:0 speed 5 1200". Why 1200 you ask though? This is because it is in server ticks, of which there are 20 per second. So, time for math everyone :D! 20 ticks/sec * 60 sec/min = 1200 ticks/min.

2. "/cse seteffect [id] < effect > < level > < duration >" - Sets the **ONLY** potion effect of a mob.

3. "/cse cleareffects [id]" - Clears the potion effects on a mob.

## Q: Oh! What about spawner minecarts and falling block mob spawners?

**A:** Ah, one of my favorite features. This is basically the same as the normal convert command, with one change.

To make a spawner mine cart, run the command "/css convert [id] minecart" where "[id]" is the ID of the CustomSpawners spawner you want to make into a spawner mine cart. After you run this command, you will see that a new spawnable entity has been created! This is the spawner mine cart entity and it will have the exact same properties as spawner you converted.

To make a falling block spawner, run the command "/cse convert [id] fallingblock". It behaves exactly the same as a mine cart, except it creates a falling block entity instead.

## Q: Alright, but my dungeons are too easy/hard/linear with fixed properties, can they change real time?

**A:** Absolutely! You will have to use the spawner and entity [Modifiers](https://github.com/thebiologist13/CustomSpawners/wiki/Modifiers). They allow you to use variables and equations to change spawn rates, mob HP, etc.

## Oh! Oh! Oh! How do I add spaces in my entity/spawner/group names?

**A:** Easy! As of v0.4, all you have to do is substitute two underscores ("__") in place of a space. For example, to name an entity "Skeleton Boss", you would run "/cse name Skeleton__Boss".  