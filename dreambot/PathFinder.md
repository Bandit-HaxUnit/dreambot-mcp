# org.dreambot.api.methods.walking.pathfinding.impl.PathFinder

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/PathFinder.html)

A base PathFinder class for local pathfinders like our LocalPathFinder This class generally doesn't need to be used if you're just trying to walk, see Walking.walk(Tile) instead For global pathfinding across regions, see WebFinder instead


## Methods

- ` void addBlacklistedTile ​( Tile tile)()` — This will add a tile to not be allowed in the final LocalPath calculated.
- ` void addObstacle ​( PathObstacle obstacle)()` — Adds an obstacle to the available obstacle choices list
- ` void addTileCondition ​( Tile tile, Condition c)()` — 
- ` void addWebOnlyObstacleTile ​( Tile tile)()` — Adds a tile for the local walker to ignore obstacles
- `AbstractPath < T > calculate ​(int x1,
         int y1,
         int x2,
         int y2)()` — Calculate a walkable abstract path from the start tile location (sx, sy) to the
 destination tile location (dx, dy), using data provided by the tile map.
- `AbstractPath < T > calculate ​(int x1,
         int y1,
         int x2,
         int y2,
         int z)()` — Calculate a walkable abstract path from the start tile location (x1, y1,z) to the
 destination tile location (x2, y2,z), using data provided by the tile map.
- `abstract AbstractPath < T > calculate ​(int x1,
         int y1,
         int z1,
         int x2,
         int y2,
         int z2)()` — Calculates an AbstractPath from the start location (x1,y1,z1) to the
 destination tile location (x2,y2,z2)
- `AbstractPath < T > calculate ​( Tile start, Tile end)()` — Calculates a path from the start tile to the end tile
- ` boolean checkTileCondition ​( Tile tile)()` — 
- ` void clearBlacklist()` — 
- ` void clearTileConditions()` — 
- `java.util.Set< Tile > getBlacklistedTiles()` — 
- ` java.lang.String getDirection ​(int sx,
            int sy,
            int ex,
            int ey)()` — 
- ` float getMovementCost ​(int sx,
               int sy,
               int ex,
               int ey,
               int z)()` — 
- ` PathNode getNode ​(int x,
       int y,
       int z)()` — 
- ` PathObstacle getObstacle ​(int x,
           int y,
           int z,
           int dir)()` — 
- ` boolean hasObstacle ​(int x,
           int y,
           int z,
           int dir)()` — 
- ` boolean isBlacklisted ​( Tile t)()` — 
- ` boolean isDirWall ​(java.lang.String dir,
         int flag)()` — 
- ` boolean isInPossibleObstacles ​( GameObject object)()` — 
- ` boolean isTileWebOnly ​( Tile tile)()` — 
- ` void onWebNodeVersionUpdate()` — 
- ` void removeBlacklistedTile ​( Tile t)()` — 
- ` void removeObstacle ​( PathObstacle obstacle)()` — Removes the obstacle from the available obstacles
- ` void removeTileCondition ​( Tile tile)()` — 
- ` void removeWebOnlyObstacleTile ​( Tile tile)()` — Removes a tile from the web only obstacle tile list
- ` void reset()` — 
