# org.dreambot.api.wrappers.interactive.Locatable

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/Locatable.html)

Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 7/29/2014
 Time: 12:31 PM


## Methods

- `default boolean canReach()` — Checks if this location is reachable by the local player without obstacles
- `default boolean canReach ​( Tile tile)()` — Checks if this location is reachable by the provided tile without obstacles
- `default double distance ​( Tile tile)()` — Distance (as the crow flies) away from the given tile.
- `default int getGridX()` — Gets grid (local) X coordinate of the given object.
- `default int getGridY()` — Gets grid (local) Y coordinate of the given object.
- `default int getRegionId()` — Gets the region id of the given object.
- ` Tile getTile()` — Gets tile of the object.
- `default TileReference getTileReference()` — Gets tile reference of the given object.
- `default int getX()` — Gets X coordinate of the given object.
- `default int getY()` — Gets Y coordinate of the given object.
- `default int getZ()` — Gets Z coordinate of the given object.
- `default int tileDistance ​( Tile tile)()` — Distance (Chebyshev/Tchebychev) away from the given tile.
- `default double walkingDistance ​( Tile tile)()` — Walking distance based on pathfinding to the given tile.
