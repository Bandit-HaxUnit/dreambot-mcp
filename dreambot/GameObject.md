# org.dreambot.api.wrappers.interactive.GameObject

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/GameObject.html)

Checks if this location is reachable by the provided tile without obstacles


## Methods

- ` boolean canReach ​( Tile tile)()` — Checks if this location is reachable by the provided tile without obstacles
- ` double distance()` — 
- ` double distance ​( Tile tile)()` — Distance (as the crow flies) away from the given tile.
- ` double distance ​( Entity entity)()` — Distance away from the given entity.
- ` boolean exists()` — Determines where or not this object exists in game.
- ` java.lang.String[] getActions()` — 
- ` int getAdjustToTerrain()` — 
- ` int[] getAlternativeIDs()` — 
- ` int getAnimationID()` — 
- ` int getAnimationObjectId()` — 
- ` int getBlockingMask()` — Deprecated.
- ` int getBrightness()` — 
- ` org.dreambot.internal.cache.wrappers.def.ObjectDefinition getComposite()` — 
- ` int getContrast()` — 
- ` int getCurrentOrientation()` — Returns the current orientation of an object based on its set flags and original orientation.
- `abstract int getFlags()` — 
- ` int getHeight()` — Gets the Tile 2D height of the object (furnace is 2x3, 3 is height)
- ` int getId()` — Gets ID number of the given object.
- `abstract long getIndex()` — 
- `java.util.List< Tile > getInteractableFrom()` — Gets a list of valid tiles your player could be standing on to interact with the game object (not including diagonals)
- ` int getInteractType()` — 
- ` int getLocalX()` — 
- ` int getLocalY()` — 
- ` int getMapAreaId()` — 
- ` int getMapSceneID()` — 
- ` int getMiniMapIcon()` — 
- ` Model getModel()` — Gets the model of the entity
- ` short[] getModelColors()` — 
- ` int getModelSizeX()` — 
- ` int getModelSizeY()` — 
- ` int getModelSizeZ()` — 
- ` short[] getModifiedModelColors()` — 
- ` java.lang.String getName()` — Gets the name of the entity
- ` int[] getObjectModelTypes()` — 
- `java.util.List< Tile > getObjectTiles()` — 
- ` int getOffsetX()` — 
- ` int getOffsetY()` — 
- ` int getOffsetZ()` — 
- `abstract int getOrientation()` — 
- ` java.util.Map<java.lang.Integer,​java.lang.Object> getParams()` — 
- `abstract int getPlane()` — 
- ` int getRealID()` — 
- ` int getRenderableHeight()` — Gets the model's height
- ` short[] getReTextureToFind()` — 
- ` short[] getReTextureToReplace()` — 
- ` int getSupportsItems()` — 
- `java.util.List< Tile > getSurrounding()` — Gets the surrounding tiles (not including diagonals) around the GameObject
- ` Tile getTile()` — Gets tile of the object.
- ` TileReference getTileReference()` — Gets tile reference of the given object.
- ` int getVarbitID()` — 
- ` int getVarpID()` — 
- ` int getWallOrDoor()` — 
- ` int getWallThickness()` — 
- ` int getWidth()` — Gets the Tile 2D width of the object (furnace is 2x3, 2 is width)
- ` int getX()` — Gets X coordinate of the given object.
- ` int getY()` — Gets Y coordinate of the given object.
- ` int getZ()` — Gets Z coordinate of the given object.
- ` boolean hasAction ​(java.lang.String... actions)()` — Checks whether given actions are in the list of menu actions for an entity
- ` boolean hasChildDefinitions()` — 
- ` boolean isBlocksProjectiles()` — 
- ` boolean isCastsShadows()` — 
- ` boolean isImpenetrableSolid()` — 
- ` boolean isNonFlatShading()` — 
- ` boolean isObstructsGround()` — 
- ` boolean isOccludes()` — 
- ` boolean isRandomizeAnimationStart()` — 
- ` void setTile ​( Tile t)()` — 
- ` int tileDistance ​( Tile tile)()` — Distance (Chebyshev/Tchebychev) away from the given tile.
- ` java.lang.String toString()` — 
- ` double walkingDistance ​( Tile tile)()` — Walking distance based on pathfinding to the given tile.
