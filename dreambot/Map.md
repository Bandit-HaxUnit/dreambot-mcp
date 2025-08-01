# org.dreambot.api.methods.map.Map

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/map/Map.html)

A class which houses methods related to Region and Map.


## Methods

- `static void addObstacleActions ​(java.lang.String... actions)()` — Deprecated. no longer used, please use PathFinder.addObstacle(PathObstacle) instead
- `static boolean canReach ​( Tile destination)()` — Determines if the given destination tile is reachable from your current local players position,
 and not blocked by any objects/obstacles.
- `static boolean canReach ​( Tile destination,
        boolean offsetDestination)()` — Determines if the given destination tile reachable from your current local players position,
 and not blocked by any objects/obstacles.
- `static boolean canReach ​( Tile start, Tile destination)()` — Determines if the given destination tile reachable from the given start tile,
 and not blocked by any objects/obstacles.
- `static boolean canReach ​( Tile start, Tile destination,
        boolean offsetDestination)()` — Determines if the given destination tile reachable from the given start tile,
 and not blocked by any objects/obstacles.
- `static boolean canReach ​( Entity destination)()` — Determines if the given destination Entity is reachable from your current local players position,
 and not blocked by any objects/obstacles.
- `static void clearGameObjectCache()` — 
- `static int costToTile ​(int startX,
          int startY,
          int destinationX,
          int destinationY,
          boolean offsetDestination)()` — 
- `static int costToTile ​(int startX,
          int startY,
          int destinationX,
          int destinationY,
          int z,
          boolean offsetDestination)()` — 
- `static int exactDistance ​( Tile destination)()` — Calculates the exact distance (number of tiles) your current player is away from
 destination.
- `static int exactDistance ​( Tile destination,
             boolean offsetDestination)()` — Determines if the given destination tile reachable from your current local players position,
 and not blocked by any objects/obstacles.
- `static int exactDistance ​( Tile start, Tile destination)()` — Determines if the given destination tile reachable from the given start tile,
 and not blocked by any objects/obstacles.
- `static int exactDistance ​( Tile start, Tile destination,
             boolean offsetDestination)()` — Determines if the given destination tile reachable from the given start tile,
 and not blocked by any objects/obstacles.
- `static int exactDistance ​( Entity destination)()` — Calculates the exact distance (number of tiles) your current player is away from
 destination.
- `static java.awt.Rectangle getBounds ​( Tile tile)()` — Gets the on-screen rectangle bounds of the given tile.
- `static int getFlag ​( Tile tile)()` — Gets collision flag for the given tile.
- `static Tile getGridLocation ​( Tile tile)()` — Gets the grid location of the tile.
- `static int getGridX ​( Tile tile)()` — Gets the x location of a tile on the region grid.
- `static int getGridY ​( Tile tile)()` — Gets the grid y value of a tile
- `static MiniMapTileDestination getMiniMapDestination ​( Tile tile)()` — Gets the mini map Destination for the given tile.
- `static java.awt.Shape getMinimapShape()` — Gets a generated shape reference for the minimap widget.
- `static java.awt.Shape getMinimapShape ​(int diameterIncrease)()` — 
- `static @Nullable GameObject [] getObjectsAtTile ​( Tile tile)()` — Gets the GameObject s at the given tile.
- `static GameObject [] getObjectsAtTile ​( Tile tile,
                boolean cachedResults)()` — Gets the GameObject s at the given tile.
- `static java.util.List<java.lang.String> getObstacleActions()` — Deprecated. no longer used, see LocalPathFinder instead
- `static java.util.HashMap< Tile ,​ TileObstacle > getObstacleLocations()` — Deprecated. no longer used, see LocalPathFinder instead
- `static java.awt.Polygon getPolygon ​( Tile tile)()` — Gets the on-screen polygon of the given tile.
- `static TileReference [][] getTileGrid ​(int plane)()` — Get the reference of the given tile object.
- `static int getTileHeight ​( Tile tile)()` — Gets the height of a tile.
- `static TileReference getTileReference ​(int localX,
                int localY,
                int z)()` — 
- `static TileReference getTileReference ​( Tile tile)()` — Get the reference of the given tile object.
- `static java.awt.Point[] getVertices ​( Tile tile)()` — Gets an array of points which represent the bounds of a tile.
- `static Tile getWalkable ​( Tile tile)()` — Gets a walkable tile which is closest the given tile.
- `static boolean hoveringMinimap()` — 
- `static boolean interact ​( Tile tile)()` — Interacts with the given tile on the map by left-clicking.
- `static boolean interact ​( Tile tile,
        java.lang.String action)()` — Interacts with the given tile on the map using the given action.
- `static boolean isClickable ​( Tile tile)()` — Checks if you can click this tile either on screen or on minimap.
- `static boolean isLocal ​( Tile tile)()` — Determines if given tile is local.
- `static boolean isTileOnMap ​( Tile tile)()` — Determines if the given tile is current visible on the mini map.
- `static boolean isTileOnScreen ​( Tile tile)()` — Is tile on screen.
- `static boolean isVisible ​( Tile tile)()` — Checks if the Tile is visible on the main screen.
- `static void removeObstacleActions ​(java.lang.String... actions)()` — Deprecated. no longer used, please use PathFinder.removeObstacle(PathObstacle) instead
- `static void reset()` — 
- `static java.awt.Point tileToMiniMap ​( Tile tile)()` — Gets the given tile location on the mini map.
- `static java.awt.Point tileToScreen ​( Tile tile)()` — Gets the current screen position of the given tile.
