# org.dreambot.api.wrappers.map.impl.CollisionMap

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/map/impl/CollisionMap.html)

Collision map wrapper class.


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
- ` int[][] getFlags()` — Get the tile flags for this collision map.
- ` int getHeight()` — Gets height.
- ` Tile getOffset()` — Returns the collision map offset tile (Uses getOffsetX() and getOffsetY() )
- ` int getOffsetX()` — Gets offset x.
- ` int getOffsetY()` — Gets offset y.
- ` int getWidth()` — Gets width of the collision map.
- `static boolean isBlocked ​(int flag)()` — Determines if given tile flag represents a blocked/non-walkable tile.
- ` boolean isBlocked ​(int x,
         int y,
         int direction)()` — Is blocked.
- `static boolean isCardinalDirectionBlocked ​(int cardinal,
                          int flag,
                          int neighbor)()` — Determines if the cardinal direction of your choice is blocked.
- `static boolean isOrdinalDirectionBlocked ​(int ordinal,
                         int ne,
                         int nw,
                         int se,
                         int sw)()` — Is ordinal direction blocked.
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
