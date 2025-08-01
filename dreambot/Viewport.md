# org.dreambot.api.wrappers.graphics.Viewport

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/graphics/Viewport.html)

Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 10/15/2014
 Time: 1:41 PM


## Methods

- ` boolean isOnGameScreen ​(java.awt.Point point)()` — Determines if point is on the game screen.
- ` java.awt.Point localTileToScreen ​( Tile tile)()` — Local tile to offset screen position.
- ` java.awt.Point tileToScreen ​(int tileX,
            int tileY,
            double offsetX,
            double offsetY,
            int tileHeight)()` — Tile to offset screen position.
- ` java.awt.Point tileToScreen ​(int tileX,
            int tileY,
            int tileHeight)()` — Converts offset set of local coordinates into their screen positions
- ` java.awt.Point tileToScreen ​( Tile tile)()` — World tile to offset regional tile and converts
 that regional tile into offset position on the game screen.
