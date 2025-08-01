# org.dreambot.api.methods.map.Area

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/map/Area.html)

Creates a rectangular area using basic coordinates for plane 0.


## Methods

- ` boolean contains ​(int x,
        int y)()` — Checks if the Area contains the x and the y points
- ` boolean contains ​( Tile tile)()` — Checks if the Area contains the provided Tile
- ` boolean contains ​( Entity entity)()` — Checks if an Area contains the provided Entity
- `static Area generateArea ​(int radius, Tile center)()` — 
- `java.util.List< Tile > getBoundaryPoints()` — Gets the boundary Tiles, or a list of the area's defined points
- ` java.awt.Rectangle getBoundingBox()` — Gets the bounding box of the area
- ` Tile getCenter()` — Gets the center Tile of the Area
- ` Tile getNearestTile ​( Entity entity)()` — Gets the closest Tile in the Area to the provided entity
- ` java.awt.Polygon getPolygonArea()` — Gets the polygon shape of the Area
- ` Tile getRandomTile()` — Gets a random Tile inside the Area
- ` Tile getTile()` — Gets tile of the object.
- `Tile [] getTiles()` — Gets all of the tiles contained in the Area
- ` void setZ ​(int plane)()` — 
- ` Area withArea ​( Area area)()` — Creates a new Area containing the tiles from this area and the given area
