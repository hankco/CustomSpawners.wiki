Modifiers, a new feature in v0.2.1, allow you to dynamically change the properties of a spawner or entity. For example, you can make the maximum mobs a spawner has dependent on the amount of players nearby. Or, you can make damage dealt by mobs rely on the mob's health!

**Usage:** 
* /css setmod [id] < property >=< expression >
* /cse setmod [id] < property >=< expression >

**Example:**
The following command will make spawner "Foo" have a modifier that changes the max mobs based on light level plus two.

**/css setmod t:Foo maxmobs=@light+2**

All modifiers use mathematical expressions to evaluate a property and use order of operations. You can also use Java math functions such as abs(), round(), floor(), etc. This is built around the Javaluator library found here [http://javaluator.sourceforge.net/en/home/](http://javaluator.sourceforge.net/en/home/).

You must set these expressions equal to a property. These properties are listed below. Whatever value the expression evaluates to will be what the property is set to.

## Spawner Properties

**maxmobs** - The max mobs property.

**mps** - The mobs per spawn property.

**maxdistance** - The maximum player distance.

**mindistance** - The minimum player distance.

**maxlight** - The maximum light level.

**minlight** - The minimum light level.

**radius** - The spawn radius.

**rate** - The spawn rate in ticks.

## Entity Properties

**hp** - The mob health when spawned.

**health** - Same as hp.

**age** - The age of the mob.

**air** - The amount of air the mob has.

**damage** - The amount of damage the entity should inflict.

**x** - The x velocity.

**y** - The y velocity.

**z** - The z velocity.

**fireTicks** - The amount of ticks the mob is on fire for.

**fuse** - Length of the fuse on a mob in ticks.

**yield** - The explosive yield of a mob.

***

CustomSpawners also has some variables you can use in expressions, listed below.

## Spawner Variables

These variables can be used in Spawner modifiers.

**@mobs** - The amount of mobs a spawner currently has spawned.

**@mps** - The amount of mobs spawned per cycle.

**@maxdis** - The maximum player distance.

**@mindis** - The minimum player distance.

**@maxlight** - The maximum light level for a spawner.

**@minlight** - The minimum light level for a spawner.

**@radius** - The spawn radius.

**@rate** - The spawn rate in ticks.

**@players** - The amount of players currently connected to the server.

**@nearplayers** - The amount of players within the max spawn distance of a spawner.

**@light** - The amount of light the spawner is receiving. This is a value between 0 and 15.

## Entity Variables

These variables can be used in Entity modifiers.

**@hp** - The health an entity has when spawned. When spawned means when they were first created, not the current amount.

**@health** - Same as @hp.

**@air** - The amount of air an entity has when spawned.

**@age** - The age of the entity when spawned. Babies have negative values.

**@damage** - The amount of damage an entity inflicts.

**@x** - The x velocity of a mob.

**@y** - The y velocity of a mob.

**@z** - The z velocity of a mob.

**@fire** - The fire ticks.

**@fuse** - The fuse ticks.

**@yield** - The yield of a mob.

**@players** - The amount of players currently connected to the server.

**@nearplayers** - The amount of players within sight range (16 blocks) of an entity.

### Notes
One last note, modifiers are very new and may have bugs. Please report them if you find one!