# org.dreambot.api.wrappers.interactive.Entity

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/Entity.html)

The wrapper for all interactable game objects.
 Ex. Players, NPCs, GameObjects.


## Methods

- ` boolean canReach()` — Checks if this location is reachable by the local player without obstacles
- ` double distance()` — 
- ` double distance ​( Tile tile)()` — Distance (as the crow flies) away from the given tile.
- ` double distance ​( Entity entity)()` — Distance away from the given entity.
- ` boolean equals ​(java.lang.Object obj)()` — 
- ` boolean exists()` — Determines where or not this object exists in game.
- `abstract java.lang.String[] getActions()` — 
- ` java.awt.Rectangle getBoundingBox()` — Gets the bounding box for the entity's model
- ` java.awt.Point getCenterPoint()` — Gets center point of the object, which is used as a base location.
- ` java.awt.Point getClickablePoint()` — Gets a clickable point within the object, used for interaction.
- ` java.lang.String getLeftClickAction()` — 
- ` Model getModel()` — Gets the model of the entity
- `abstract java.lang.String getName()` — Gets the name of the entity
- ` java.lang.Object getReference()` — Gets the object used as the reference.
- `abstract int getRenderableHeight()` — 
- ` Area getSurroundingArea ​(int radius)()` — 
- ` Tile getTile()` — Gets tile of the object.
- ` TileReference getTileReference()` — Gets tile reference of the given object.
- `abstract boolean hasAction ​(java.lang.String... actions)()` — Checks whether given actions are in the list of menu actions for an entity
- ` int hashCode()` — 
- ` boolean interact()` — Interacts with the given object using a default left click.
- ` boolean interact ​(java.lang.String action)()` — Interacts with the given object using an action.
- ` boolean interact ​(java.lang.String action,
        boolean rightClick,
        boolean forceRightClick)()` — 
- ` boolean interact ​(java.lang.String action,
        boolean rightClick,
        boolean forceRightClick, Condition interrupt)()` — 
- ` boolean interact ​( Filter <java.lang.String> filter)()` — Interacts with the given object using the first matching action.
- ` boolean interactForceLeft ​(java.lang.String action)()` — Interacts with current object by forcing a left click.
- ` boolean interactForceRight ​(java.lang.String action)()` — Interacts with current object by forcing a right click and interacting with menu
 (Interact using Menus)
- ` boolean isOnScreen()` — Checks whether the entity is visible on the game screen
- ` double walkingDistance ​( Tile tile)()` — Walking distance based on pathfinding to the given tile.
