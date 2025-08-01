# org.dreambot.api.methods.input.Camera

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/input/Camera.html)

Created by Nezz


## Methods

- `static void firePitchAndYawEvent ​(int pitch,
                    int yaw)()` — Fires the RuneScriptEvent to change camera pitch/yaw
 Does not verify your inputs
- `static void fireZoomEvent ​(int zoom)()` — Fires the RuneScriptEvent to change camera zoom
 Does not verify your inputs
- `static CameraMode getCameraMode()` — Returns the current camera mode, showing how the client will move the camera by default
- `static int getLowestPitch()` — Gets the lowest availble pitch
 Recently updated to just be a flat 128
- `static int getMaxZoom()` — Gets the maximum zoom value, this is the value representing being zoomed all the way out
- `static int getMinZoom()` — Gets the minimum zoom value, this is the value representing being zoomed all the way in.
- `static int getPitch()` — Gets the pitch of the camera
- `static int getPitchForEntity ​( Entity entity)()` — Gets the pitch required to look at the given entity
 See getPitchForTile(Tile) where the tile is Entity.getTile()
- `static int getPitchForTile ​( Tile tile)()` — Gets the pitch required to look at the given Tile
- `static int getX()` — Gets the X of the camera
- `static int getY()` — Gets the Y of the camera
- `static int getYaw()` — Gets the yaw of the camera
- `static int getYawForEntity ​( Entity entity)()` — Gets the yaw required to look at the given entity
 See getYawForTile(Tile) where the tile is Entity.getTile()
- `static int getYawForTile ​( Tile tile)()` — Gets the yaw required to view the given tile
- `static int getZ()` — Gets the Z of the camera
- `static int getZoom()` — Gets the camera's current zoom level
- `static boolean keyboardRotateTo ​(int yaw,
                int pitch)()` — Rotates camera to a particular yaw and pitch using the keyboard
- `static boolean keyboardRotateToEntity ​( Entity entity)()` — Rotates camera to face an entity by using the keyboard
- `static boolean keyboardRotateToPitch ​(int pitch)()` — Rotates camera pitch to specified angle using the keyboard
- `static boolean keyboardRotateToTile ​( Tile tile)()` — Rotates camera to face a tile by using the keyboard
- `static boolean keyboardRotateToYaw ​(int yaw)()` — Rotates camera yaw to specified angle using the keyboard
- `static boolean mouseRotateTo ​(int yaw,
             int pitch)()` — Rotates camera to a particular yaw and pitch using the mouse scroll wheel
- `static boolean mouseRotateToEntity ​( Entity entity)()` — Rotates camera to face an entity by using the mouse scroll wheel
- `static boolean mouseRotateToPitch ​(int pitch)()` — Rotates camera pitch to specified angle using the mouse scroll wheel
- `static boolean mouseRotateToTile ​( Tile tile)()` — Rotates camera to face a tile by using the mouse scroll wheel
- `static boolean mouseRotateToYaw ​(int yaw)()` — Rotates camera yaw to specified angle using the mouse scroll wheel
- `static boolean rotateTo ​(int yaw,
        int pitch)()` — Rotates camera to a particular yaw and pitch
- `static boolean rotateToEntity ​( Entity entity)()` — Rotates the camera to face an entity
- `static boolean rotateToEntity ​( Entity entity, Condition interrupt)()` — Rotates the camera to face an entity
- `static CameraEvent rotateToEntityEvent ​( Entity entity)()` — Generates and runs a CameraEvent to rotate camera to specified entity
- `static CameraEvent rotateToEvent ​(int yaw,
             int pitch)()` — Generates and runs a CameraEvent to rotate camera to specified yaw and pitch
- `static boolean rotateToPitch ​(int pitch)()` — Rotates camera pitch to specified angle
- `static CameraEvent rotateToPitchEvent ​(int pitch)()` — Generates and runs a CameraEvent to rotate camera to specified pitch
- `static boolean rotateToTile ​( Tile tile)()` — Rotates the camera to face a tile
- `static boolean rotateToTile ​( Tile tile, Condition interrupt)()` — Rotates camera to face a tile
- `static CameraEvent rotateToTileEvent ​( Tile tile)()` — Generates and runs a CameraEvent to rotate camera to specified tile
- `static boolean rotateToYaw ​(int yaw)()` — Rotates camera yaw to specified angle
- `static CameraEvent rotateToYawEvent ​(int yaw)()` — Generates and runs a CameraEvent to rotate camera to specified yaw
- `static void setCameraMode ​( CameraMode mode)()` — 
- `static boolean setZoom ​(int zoomLevel)()` — Sets the camera's zoom level using the scroll wheel
 If the scrolling overshoots the target zoom level, the method will not re-adjust but the method may still return false if it overshoots by too far.
