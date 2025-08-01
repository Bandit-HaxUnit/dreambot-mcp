# org.dreambot.api.methods.walking.pathfinding.impl.obstacle.impl.TeleportObstacle

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/obstacle/impl/TeleportObstacle.html)

Teleport obstacle is one that on completion teleports you to an end tile
 EX: Abyss obstacles


## Methods

- ` void calculateEnd()` — 
- ` TeleportObstacle duplicate ​( Tile obsTile)()` — Creates a new PathObstacle setting the obstacles tile
 Note: This MUST return a new PathObstacle with the correct obstacle tile
- ` boolean isCompleted()` — Checks if the obstacle has been completed
- ` boolean isValid()` — Checks to see if the obstacle exists
- ` boolean traverse()` — Traverses the obstacle
 **NOTE** this is not abstract to preserve current compilation of existing overrides
 At some point when deprecated methods start to be removed, this *will* become abstract
