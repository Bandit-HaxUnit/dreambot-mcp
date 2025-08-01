# org.dreambot.api.wrappers.map.Region

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/map/Region.html)

Converts a tile from a dynamic region to the instance's mapped area


## Methods

- `static Tile fromInstance ​( Tile t)()` — Converts a tile from a dynamic region to the instance's mapped area
- `static int getDrawDistance()` — Gets the current draw distance.
- `static int getForcedDrawDistance()` — 
- ` int getId()` — 
- `static int[][][] getInstanceTemplateChunks()` — Gets the raw instance template chunk values
- `static int[] getMapRegions()` — Gets an array of the current map region id's
- `static java.util.List< SceneObject > getObjects()` — 
- ` java.lang.Object getReference()` — 
- `static Region getRegion()` — Gets the current region
- `Tile [][][] getRegionTiles()` — 
- `TileReference [][][] getTileReferences()` — 
- ` org.dreambot.internal.injector.interfaces.RSTile[][][] getTiles()` — 
- `static void setForcedDrawDistance ​(int distance)()` — Sets a forced draw distance for the region.
- `static void setPendingDestination ​( Tile tile)()` — Set a pending tile as a target for the next walking call, if there is a discrepancy/misclick, it will automatically adjust your 'clicked' tile to this.
- `static java.util.List< Tile > toInstance ​( Tile tile)()` — Attempts to turn a Tile from an instanced map area to the current dynamic region
