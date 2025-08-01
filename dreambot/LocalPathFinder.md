# org.dreambot.api.methods.walking.pathfinding.impl.local.LocalPathFinder

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/local/LocalPathFinder.html)

The local pathfinder used for navigating within the local region This class generally doesn't need to be used if you're just trying to walk, see Walking.walk(Tile) instead For global pathfinding across regions, see WebFinder instead

## Fields

- `static int sleepBetween` — 

## Methods

- `@NonNull LocalPath < Tile > calculate ​(int sx,
         int sy,
         int tx,
         int ty)()` — Calculate a walkable abstract path from the start tile location (sx, sy) to the
 destination tile location (dx, dy), using data provided by the tile map.
- `@NonNull LocalPath < Tile > calculate ​(int sx,
         int sy,
         int tx,
         int ty,
         int z)()` — Calculate a walkable abstract path from the start tile location (x1, y1,z) to the
 destination tile location (x2, y2,z), using data provided by the tile map.
- `@NonNull LocalPath < Tile > calculate ​(int sx,
         int sy,
         int sz,
         int ex,
         int ey,
         int ez)()` — Calculates an AbstractPath from the start location (x1,y1,z1) to the
 destination tile location (x2,y2,z2)
- `@Nullable LocalPath < Tile > calculate ​(@NonNull Tile start,
         @NonNull Tile end)()` — Calculates and returns a valid path from the start tile to the end tile.
- `static @NonNull java.util.List< PathNode > getClosed()` — Deprecated.
- ` int getCurrentDepth()` — 
- ` float getHeuristicCost ​(int x,
                int y,
                int tx,
                int ty)()` — Get the heuristic cost for the given location.
- ` float getHeuristicCost ​(int x,
                int y,
                int z,
                int tx,
                int ty,
                int tz)()` — 
- `static @NonNull LocalPathFinder getLocalPathFinder()` — 
- `static @NonNull java.util.List< PathNode > getOpen()` — Deprecated.
- ` double getWalkingDistance ​(@NonNull Tile startTile,
                  @NonNull Tile endTile)()` — Walking distance based on path finding between the provided tiles.
- ` void setCurrentDepth ​(int currentDepth)()` — 
