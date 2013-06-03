**THIS PAGE IS UNFINISHED!!**

Groups is a new feature in CustomSpawners v0.4. It allows you to put several entities or spawners together so you can modify them all at the same time. You can even put groups inside other groups for organization!

***

# Parent-Child Structure

Groups are organized in a parent child format. This means that one group can contain other groups, and changing the top level group changes all of the children too.

***

# Commands:

These are the commands for groups. They are also listed on the Commands and Permissions page. Note that ID numbers are always required for groups, as there is no group selection. You also must prefix the ID number or name with "s-" or "e-" for spawner groups and entity groups respectively. For example, using group "Dungeon1" made of spawners would have "s-Dungeon1" for the ID.

Aliases for **/groups** are **/csg** and **/csgroups**.

***

**/groups addobject <id> <entity, spawner, or group> <id of object>** - This adds an object to a group. You can even add other groups or ranges of spawners. Here are some examples:
* Adding a single entity ("Skeleton") to the group of entities "Dungeon1Entities":
    "/csg addobj e-Dungeon1Entities entity Skeleton"
* Adding a single spawner ("SkeletonSpawner") to the group of spawners "Dungeon1Spawners":
    "/csg addobj s-Dungeon1Spawners spawner SkeletonSpawner
* Adding a group to another group:
    "/csg addobj s-Dungeon1Spawners group Room1Spawners" - Note that only groups of the same type (spawner or entity) can be added.
* Adding a range of spawners to a group:
    "/csg addobj s-Dungeon1Spawners group 0-30" - This would add all the spawners with IDs 0 through 30 to the group "Dungeon1Spawners"

**/groups clear <id>** - Clears a group.

**/groups create <entity or spawner>** - Creates a new group of the type you specify.

**/groups find <entity, spawner, or group>** - Finds which groups an object is in.

**/groups list** - Lists all the parent groups on the server. Groups within another group are not listed.

**/groups name <id> <name>** - Names the group. Multiple groups can have the same name.

**/groups remove <id>** - Removes a group from the server.

**/groups removeobject <id> <entity, spawner, or group> <id of object>** - Removes an object from the server. 

**/groups type <id> <entity or spawner>** - Sets the type of objects this group will hold. Also will clear the group.