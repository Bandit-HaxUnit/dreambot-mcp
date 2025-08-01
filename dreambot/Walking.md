# org.dreambot.api.methods.walking.impl.Walking

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/impl/Walking.html)

A class containing every method you need to walk anywhere in the game. Some important terminology: Region: An in game region is a grid of 64x64 tiles Global: The global pathfinder ( WebFinder ) is used to find paths outside of the loaded regions Local: The local pathfinder ( LocalPathFinder is used only for paths within the loaded regions Generally you shouldn't need to use the pathfinders directly assuming our web contains a path.
 Most walking in game can be accomplished simply with a call to walk(Tile) which will take one step
 towards the goal tile.
 You can call walk(Tile) repeatedly in your script's onLoop until you're close
 to your destination: Tile destination = new Tile(3270, 3167);

 if (destination.distance() > 5 && Walking.shouldWalk()) {
     Walking.walk(destination);
 }

## Fields

- `static int RUN_SETTINGS_ID` — 
- `static int RUN_WIDGET_CHILD` — 
- `static int RUN_WIDGET_ID` — 
- `static int STAMINA_ACTIVE_ID` — 

## Methods

- `static boolean canWalk ​(@NonNull Tile destination)()` — Returns whether you are able to walk to the tile, only works with local tiles.
- `static boolean canWalk ​(@NonNull Entity destination)()` — Checks whether you can walk to a given entity using local walk.
- `static boolean clickTileOnMinimap ​(@NonNull Tile tile)()` — Clicks a tile on the minimap
- `static @Nullable Tile getClosestTileOnMap ​(@NonNull Tile tile)()` — Returns the closest tile on the minimap to offset given tile.
- `static @Nullable Tile getClosestTileOnScreen ​(@NonNull Tile tile)()` — Returns the closest tile on the screen to offset given tile.
- `static @Nullable Tile getDestination()` — Gets destination tile (red mini map flag).
- `static int getDestinationDistance()` — Gets the distance from the destination
- `static int getMinimapTargetSize()` — 
- `static int getRunEnergy()` — Gets the current run energy
- `static int getRunThreshold()` — Gets energy level which run will be toggled when using
 default walk methods.
- `static boolean isDisableMinimap()` — 
- `static boolean isIgnoreEntityWalkOnScreen()` — 
- `static boolean isNoClickWalkEnabled()` — Checks whether the setting for no click walk is enabled or not
- `static boolean isRunEnabled()` — Checks whether running is currently enabled via playerSettings.
- `static boolean isStaminaActive()` — 
- `static void reset()` — 
- `static void setDisableMinimap ​(boolean disableMinimap)()` — 
- `static void setGangplankHandling ​(boolean active)()` — Sets whether the walker should check for gangplanks before walking
- `static void setIgnoreEntityWalkOnScreen ​(boolean ignoreEntityWalkOnScreen)()` — 
- `static void setMinimapTargetSize ​(int sizeInPx)()` — Sets the size of MiniMapTileDestination 's target area when minimap walking
- `static void setObstacleSleeping ​(boolean shouldSleep)()` — Sets whether the walker should sleep after interacting with an obstacle
 Setting this to false may result in spam clicking obstacles
- `static void setRunThreshold ​(int runThreshold)()` — Sets energy level which run will be toggled when using
 default walk methods.
- `static boolean shouldHandleGangplanks()` — Gets whether the walker should check for gangplanks before walking
- `static boolean shouldObstacleSleep()` — Gets whether the walker should sleep after interacting with an obstacle
- `static boolean shouldWalk()` — Calls shouldWalk(4)
 See shouldWalk(int)
- `static boolean shouldWalk ​(int distance)()` — Returns whether you should walk - if you're moving, it'll check if your distance to destination is less
 than specified
- `static void toggleNoClickWalk ​(boolean toggle)()` — 
- `static boolean toggleRun()` — Turns on/off run.
- `static boolean walk ​(int x,
    int y)()` — Walks to the tile at (x, y, 0)
- `static boolean walk ​(int x,
    int y,
    int z)()` — Walks to the tile at (x, y, z)
- `static boolean walk ​(@NonNull Tile tile)()` — Walks to the given tile, using a combination of web and local pathfinders,
 handling obstacles along the way as necessary.
- `static boolean walk ​(@NonNull Entity entity)()` — Walks to the tile (or the nearest walkable tile) of the entity.
- `static boolean walk ​(@NonNull Locatable locatable)()` — Walks to the given Locatable , using a combination of web and local pathfinders,
 handling obstacles along the way as necessary.
- `static boolean walkExact ​(@NonNull Tile tile)()` — Attempts to walk to the exact tile
- `static boolean walkOnScreen ​(@NonNull Tile tile)()` — Clicks on a tile on the main game screen
- `static boolean walkOnScreen ​(@NonNull Tile tile,
            boolean ignoreEntities)()` — Clicks on a tile on the main game screen
