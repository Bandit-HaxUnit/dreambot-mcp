# org.dreambot.api.methods.walking.pathfinding.impl.obstacle.impl.PassableObstacle

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/obstacle/impl/PassableObstacle.html)

Created with IntelliJ IDEA.


## Methods

- ` void addDialogueOptions ​(java.lang.String... options)()` — 
- ` PassableObstacle duplicate ​( Tile obsTile)()` — Creates a new PathObstacle setting the obstacles tile
 Note: This MUST return a new PathObstacle with the correct obstacle tile
- ` java.util.List<java.lang.String> getDialogueOptions()` — 
- ` boolean isCompleted()` — Checks if the obstacle has been completed
- ` boolean traverse()` — Traverses the obstacle
 **NOTE** this is not abstract to preserve current compilation of existing overrides
 At some point when deprecated methods start to be removed, this *will* become abstract
