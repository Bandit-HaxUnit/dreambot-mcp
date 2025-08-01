# org.dreambot.api.methods.walking.pathfinding.impl.obstacle.PathObstacle

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/obstacle/PathObstacle.html)

Created with IntelliJ IDEA.


## Methods

- `abstract PathObstacle duplicate ​( Tile obsTile)()` — Creates a new PathObstacle setting the obstacles tile
 Note: This MUST return a new PathObstacle with the correct obstacle tile
- ` boolean equals ​(java.lang.Object obj)()` — 
- ` boolean exists()` — Checks whether the obstacles name, action, end tile, start tile, existing tile, and object itself exist
- ` java.lang.String getAction()` — Gets action.
- ` Condition getCondition()` — 
- ` Tile getEndTile()` — Gets the ending tile of the obstacle
- ` java.lang.String getName()` — Gets name.
- ` GameObject getObstacle()` — Get obstacle.
- ` Tile getObstacleTile()` — Gets the Tile the obstacle is on
- ` int getPriority()` — Gets the priority of the obstacle, a higher integer means a higher priority,
 the highest priority obstacle found on a tile will be executed.
- ` Tile getStartTile()` — Gets the start tile for the obstacle
- ` int hashCode()` — 
- `abstract boolean isCompleted()` — Checks if the obstacle has been completed
- ` boolean isValid()` — Checks to see if the obstacle exists
- ` void setAction ​(java.lang.String action)()` — Sets action.
- ` void setCondition ​( Condition condition)()` — 
- ` void setEndTile ​( Tile endTile)()` — Sets the ending tile of the obstacle
- ` void setName ​(java.lang.String name)()` — Sets name.
- ` void setObstacleTile ​( Tile obstacleTile)()` — Sets the Tile the obstacle is on
- ` void setStartTile ​( Tile start)()` — Sets the start tile of the obstacle
- ` boolean traverse()` — Traverses the obstacle
 **NOTE** this is not abstract to preserve current compilation of existing overrides
 At some point when deprecated methods start to be removed, this *will* become abstract
