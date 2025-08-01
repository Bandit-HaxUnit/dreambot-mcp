# org.dreambot.api.methods.ViewportTools

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/ViewportTools.html)

Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 10/15/2014
 Time: 1:46 PM

## Fields

- `static int[] CURVE_COS` — 
- `static int[] CURVE_SIN` — 
- `static int LOCAL_XY_SHIFT` — 

## Methods

- ` void drawModel ​(java.awt.Graphics2D g,
         int gridX,
         int gridY,
         int z, Model model)()` — 
- `static int getAbsoluteXCoordinate()` — 
- `static int getAbsoluteYCoordinate()` — 
- ` java.awt.Rectangle getBoundingBox ​(int[][] vertex)()` — 
- `static java.awt.Rectangle getCanvasRectangle()` — 
- `static java.awt.Shape getClickableArea()` — 
- `static java.awt.Rectangle getFullCanvasRectangle()` — 
- ` java.awt.Point getMiniMapCoordinate ​(int destinationX,
                    int destinationY)()` — 
- ` java.awt.geom.Area getModelArea ​(int gridX,
            int gridY,
            int z, Model model)()` — 
- ` java.awt.geom.Area getModelArea ​(int gridX,
            int gridY,
            int z, Model model,
            boolean predictMovement)()` — 
- ` java.awt.geom.Area getModelArea ​( Entity target)()` — 
- ` java.awt.geom.Area getModelArea ​( Entity target,
            boolean predictMovement)()` — 
- ` java.awt.Rectangle getModelBoundingBox ​(int gridX,
                   int gridY,
                   int z, Model model)()` — 
- ` java.util.List<java.awt.Point> getPoints ​(java.awt.geom.Area area)()` — 
- `static java.awt.Point getRandomPointOnCanvas()` — 
- `static int getRandomXCoordOnCanvas()` — 
- `static int getRandomYCoordOnCanvas()` — 
- ` int[] getScreenCoordinates ​(int gridX,
                    int gridY,
                    int plane,
                    int height)()` — 
- ` int[][] getScreenCoordinates ​(int gridX,
                    int gridY,
                    int plane, Model model)()` — 
- ` java.awt.Point getScreenCoordinatesPoint ​(int gridX,
                         int gridY,
                         int plane,
                         int height)()` — 
- ` java.awt.Point getSuitablePointFor ​(java.awt.geom.Area area)()` — 
- ` java.awt.Point getSuitablePointFor ​(java.awt.Rectangle box)()` — 
- ` java.awt.Point getSuitablePointForModel ​(int gridX,
                        int gridY,
                        int z, Model model,
                        boolean predictMovement)()` — 
- ` int getTileHeight ​(int tileX,
             int tileY,
             int tilePlane)()` — Calculates the tile height for offset specified tile
- ` int[][] getTriangluatedFaces ​(int gridX,
                    int gridY,
                    int plane, Model model,
                    int triangle)()` — 
- ` java.util.List<java.awt.Point> getVertices ​( Model structure)()` — 
- ` boolean isOnGameScreen ​(double x,
              double y)()` — 
- ` boolean isOnGameScreen ​(java.awt.Point point)()` — Determines if point is on the game screen.
- ` boolean isVisibleOnCanvas ​(java.awt.geom.Area area)()` — 
- ` boolean isVisibleOnCanvas ​(java.awt.Rectangle rectangle)()` — 
- ` boolean isVisibleOnMainScreen ​(int x,
                     int y)()` — 
- ` boolean isVisibleOnMainScreen ​(java.awt.Point p)()` — 
- ` boolean isVisibleOnMainScreen ​(java.awt.Shape shape)()` — 
- ` java.awt.Point localTileToScreen ​( Tile tile)()` — Local tile to offset screen position.
- ` java.awt.Point tileToScreen ​(int tileX,
            int tileY,
            double offsetX,
            double offsetY,
            int tileHeight)()` — Tile to offset screen position.
- ` java.awt.Point tileToScreen ​(int x,
            int y,
            int tileHeight)()` — Converts offset set of local coordinates into their screen positions
- ` java.awt.Point tileToScreen ​( Tile tile)()` — World tile to offset regional tile and converts
 that regional tile into offset position on the game screen.
