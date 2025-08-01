# org.dreambot.api.methods.map.Tile

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/map/Tile.html)

Gets the distance between the current Tile and your player.


## Methods

- ` Tile clone()` — 
- ` double distance()` — Gets the distance between the current Tile and your player.
- ` double distance ​( Tile tile)()` — Gets the distance between the current Tile and specified Tile
- ` double distance ​( Entity entity)()` — Gets the distance of the current Tile to the Entity
- ` boolean equals ​(java.lang.Object obj)()` — 
- ` Area getArea ​(int radius)()` — Creates a square area from this tile with a given radius.
- ` int getGridX()` — Gets grid (local) X coordinate of the given object.
- ` int getGridY()` — Gets grid (local) Y coordinate of the given object.
- ` java.awt.Polygon getPolygon()` — Gets the onscreen polygon for this tile
- ` Tile getRandomized()` — Gets a new instance of a random tile with a deviation of a guassian random with a mean of 2 and a sigma of 1
- ` Tile getRandomized ​(int deviation)()` — Gets a new instance of a random tile within a given deviation.
- ` Tile getRandomizedTile()` — Deprecated. see getRandomized()
- ` Tile getRandomizedTile ​(int deviation)()` — Deprecated. see getRandomized(int)
- ` Tile getTile()` — Gets tile of the object.
- ` TileReference getTileReference()` — Gets tile reference of the given object.
- ` int getX()` — Gets the X coordinate of the Tile
- ` int getY()` — Gets the Y coordinate of the Tile
- ` int getZ()` — Gets the Z coordinate of the tile
- ` int hashCode()` — 
- ` void setX ​(int x)()` — Sets the X coordinate for a Tile
- ` void setY ​(int y)()` — Sets the Y coordinate of the Tile
- ` void setZ ​(int z)()` — Sets the Z coordinate of the tile
- ` java.lang.String toString()` — 
- ` Tile translate ​(int x,
         int y)()` — Translates this Tile reference's location by the specified amount and returns itself
- ` Tile translate ​( Tile tile)()` — Translates this Tile's location by the specified amount and returns
 then this Tile with the updated location.
- ` double walkingDistance ​( Tile tile)()` — Walking distance based on pathfinding to the given tile.
