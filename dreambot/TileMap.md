# org.dreambot.api.wrappers.map.TileMap

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/map/TileMap.html)

Created with IntelliJ IDEA.


## Methods

- ` int getBaseX()` — Returns the base X coordinate for this collision map.
- ` int getBaseY()` — Returns the base Y coordinate for this collision map.
- ` float getCost ​(int sx,
       int sy,
       int tx,
       int ty)()` — Get the cost of moving through the given tile.
- ` int getDirection ​(int x,
            int y)()` — Retrieves the direction of the given x-y coordinates as
 a CollisionMap Flag.
- ` int getFlag ​(int gridX,
       int gridY)()` — Gets collision flag for the given grid location.
- ` int getHeight()` — Get the height of the tile map.
- ` int getWidth()` — Get the width of the tile map.
- ` boolean isSolid ​(int x,
       int y)()` — Check if the given location is blocked, i.values.
- ` boolean isSolid ​(int x,
       int y,
       int flag)()` — Check if the given location is blocked, i.values.
- ` boolean isWalkable ​(int x1,
          int y1,
          int x2,
          int y2)()` — Check if the given location is walkable, i.values.
- ` boolean isWalkable ​(int x1,
          int y1,
          int x2,
          int y2,
          int flag)()` — Check if the given location is walkable, i.values.
- ` void visit ​(int x,
     int y)()` — Notification that the path finder visited a given tile.
