# org.dreambot.api.wrappers.interactive.Model

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/Model.html)

Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 10/31/2014
 Time: 11:54 AM


## Methods

- ` java.awt.Point calculateCenterPoint()` — Calculates the true center point of the model using its vertices.
- ` java.awt.geom.Area calculateModelArea()` — Calculates the model area using its vertices.
- ` void drawWireFrame ​(java.awt.Graphics graphics)()` — Draws wire frame of this object.
- ` boolean exists()` — Used to determine if this model exists and is valid.
- ` Entity getEntity()` — Gets the entity object
- ` int getGridX()` — Gets grid X of this model.
- ` int getGridY()` — /**
 Gets grid Y of this model.
- ` java.awt.Shape getHullBounds()` — Gets hull bounds of this object with a default scale of 1.0F.
- ` java.awt.Shape getHullBounds ​(float scale)()` — Gets hull bounds of this object with a specified scale.
- ` int getIndicesCount()` — Get indices count.
- ` int[] getIndicesX()` — Get indices x.
- ` int[] getIndicesY()` — Get indices y.
- ` int[] getIndicesZ()` — Get indices z.
- ` int[] getOriginalX()` — Get original x.
- ` int[] getOriginalY()` — Get original y.
- ` int[] getOriginalZ()` — Get original z.
- ` byte getOverrideAmount()` — 
- ` byte getOverrideHue()` — 
- ` byte getOverrideLuminance()` — 
- ` byte getOverrideSaturation()` — 
- ` int getTileHeight()` — Calculates the tile height for offset specified tile.
- ` int[][] getVectorSkin()` — Get vector skin.
- ` int getVertexCount()` — Get vertex count.
- ` int[][] getVertexMap()` — Get vertex locations stored in a
 2D array (flat map) at the current grid location.
- ` int[][] getVertexMap ​(int gridX,
            int gridY)()` — Get vertex locations stored in a
 2D array (flat map) at the specified grid location.
- ` int[][] getVertexMap ​(int gridX,
            int gridY,
            boolean predictMovement)()` — Get vertex locations stored in a
 2D array (flat map) at the specified grid location.
- ` java.util.List<java.awt.Point> getVertexPoints()` — Gets model vertex points at the current set grid location.
- ` java.util.List<java.awt.Point> getVertexPoints ​(int gridX,
               int gridY)()` — Gets model vertex points at the specified grid location.
- ` int[] getVerticesX()` — Get vertices x.
- ` int[] getVerticesY()` — Get vertices y.
- ` int[] getVerticesZ()` — Get vertices z.
- `java.util.Optional< Entity > getWrappedEntity()` — Deprecated.
- ` void setEntity ​( Entity entity)()` — Set entity object
- ` void setGridLocation ​(int gridX,
               int gridY)()` — Sets grid location (x/y) of this model.
- ` void setGridX ​(int gridX)()` — Sets grid X.
- ` void setGridY ​(int gridY)()` — Sets grid Y.
- ` void setIndicesCount ​(int indicesCount)()` — Sets indices count.
- ` void setIndicesX ​(int[] indicesX)()` — Sets indices x.
- ` void setIndicesY ​(int[] indicesY)()` — Sets indices y.
- ` void setIndicesZ ​(int[] indicesZ)()` — Sets indices z.
- ` void setOriginalX ​(int[] originalX)()` — Sets original x.
- ` void setOriginalY ​(int[] originalY)()` — Sets original y.
- ` void setOriginalZ ​(int[] originalZ)()` — Sets original z.
- ` void setOverrideAmount ​(byte overrideAmount)()` — 
- ` void setOverrideHue ​(byte overrideHue)()` — 
- ` void setOverrideLuminance ​(byte overrideLuminance)()` — 
- ` void setOverrideSaturation ​(byte overrideSaturation)()` — 
- ` void setVectorSkin ​(int[][] vectorSkin)()` — Sets vector skin.
- ` void setVertexCount ​(int verticesCount)()` — Sets vertex count.
- ` void setVerticesX ​(int[] verticesX)()` — Sets vertices x.
- ` void setVerticesY ​(int[] verticesY)()` — Sets vertices y.
- ` void setVerticesZ ​(int[] verticesZ)()` — Sets vertices z.
- ` Model update ​( Model model)()` — Deprecated. unused
