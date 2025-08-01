# org.dreambot.api.methods.walking.pathfinding.impl.obstacle.impl.SOSDoor

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/obstacle/impl/SOSDoor.html)

Creates a new PathObstacle setting the obstacles tile
 Note: This MUST return a new PathObstacle with the correct obstacle tile


## Methods

- ` SOSDoor duplicate ​( Tile obsTile)()` — Creates a new PathObstacle setting the obstacles tile
 Note: This MUST return a new PathObstacle with the correct obstacle tile
- ` java.util.List<java.lang.String> getDialogueOptions()` — 
- ` java.lang.String toString()` — 
- ` boolean traverse()` — Traverses the obstacle
 **NOTE** this is not abstract to preserve current compilation of existing overrides
 At some point when deprecated methods start to be removed, this *will* become abstract
