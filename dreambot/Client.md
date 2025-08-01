# org.dreambot.api.Client

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/Client.html)

Calls a focus gained event if the client does not currently have focus
 This behaves as if you were to click the icon in your task bar, no separate events needed.


## Methods

- `static boolean fireScriptEvent ​(@NonNull RuneScriptEvent event)()` — 
- `static void gainFocus()` — Calls a focus gained event if the client does not currently have focus
 This behaves as if you were to click the icon in your task bar, no separate events needed.
- `static java.lang.String getAccountIdentifier()` — Gets a more broadly determined identifier for an account.
- `static int getAccountStatus()` — 
- `static @NonNull Tile getBase()` — Returns the region's base tile (Uses getBaseX() and getBaseY() )
 to position tile.
- `static int getBaseX()` — Returns the region's base x
- `static int getBaseY()` — Returns the region's base y
- `static @NonNull java.awt.Canvas getCanvas()` — Gets the RS canvas
- `static @NonNull java.awt.image.BufferedImage getCanvasImage()` — 
- `static @NonNull CollisionMap [] getCollisionMaps()` — Gets all collision maps
- `static int getCurrentWorld()` — Deprecated. see Worlds.getCurrentWorld()
- `static @Nullable Tile getDestination()` — Gets the tile of your destination
- `static int getDestX()` — Gets the destination X
- `static int getDestY()` — Gets the destination Y
- `static @NonNull java.util.List< Entity > getEntities()` — Gets all NPC s, Player s, and GameObject
- `static int getForcedFPS()` — 
- `static @Nullable ForumUser getForumUser()` — 
- `static int getFPS()` — Gets the FPS limit set by the client, or 50 FPS if it's not active
- `static @NonNull FriendHandler getFriendHandler()` — Deprecated. see Friends instead
- `static int getGameCycle()` — Gets the game cycle
- `static @Nullable java.net.Socket getGameSocket()` — Deprecated.
- `static @NonNull GameState getGameState()` — Gets the current game state
- `static int getGameStateId()` — Gets the current game state Id.
- `static int getGameStateID()` — Deprecated. see getGameStateId()
- `static int getGameTick()` — Gets the current game tick, which increases roughly every 600ms
- `static @NonNull java.util.List< GraphicsObject > getGraphicsObjects()` — Deprecated. see GraphicsObjects.all()
- `static @NonNull java.lang.String getHost()` — 
- `static int getIdleTime()` — Gets idle time
- `static @NonNull Instance getInstance()` — Gets the bot instance
- `static int getLoginIndex()` — Gets the login index
- `static @NonNull RSLoginResponse getLoginResponse()` — 
- `static int getMapAngle()` — Gets map rotation
- `static int getMembershipLeft()` — 
- `static @Nullable java.lang.String getMessage0()` — 
- `static @Nullable java.lang.String getMessage1()` — 
- `static @Nullable java.lang.String getMessage2()` — 
- `static @NonNull java.util.List<org.dreambot.api.wrappers.cache.MessageContainer> getMessageContainers()` — Returns all message containers
- `static int getMyPlayerIndex()` — Gets your local player's index
- `static @Nullable java.lang.String getPassword()` — Returns the player's password
- `static int getPlane()` — Gets your current plane
- `static @NonNull java.util.List< Projectile > getProjectiles()` — Deprecated. see Projectiles.all()
- `static int getRunescapeFps()` — 
- `static @NonNull SocialHandler getSocialHandler()` — Deprecated.
- `static int[][][] getTileHeights()` — Gets tile heights
- `static byte[][][] getTileSettings()` — Gets tile settings
- `static @Nullable java.lang.String getUsername()` — Gets the username or email that was entered at the login screen
- `static @NonNull Viewport getViewport()` — Returns the current viewport
- `static int getViewportHeight()` — 
- `static @NonNull ViewportTools getViewportTools()` — Returns viewport tool.
- `static int getViewportWidth()` — 
- `static boolean hasFocus()` — Returns if the RS client currently has focus
- `static boolean hasMembersAccess()` — Checks if you currently have access to members features in OSRS
- `static void ignoreScriptId ​(int id)()` — 
- `static boolean isCameraInMotion()` — Checks if the camera is in motion
- `static boolean isCpuSaver()` — 
- `static boolean isDynamicRegion()` — Shows if you are in a dynamic/instanced region
- `static boolean isGroupIronman()` — Checks if the current character is a group ironman
- `static boolean isInCutscene()` — Checks if an in game cutscene is active
- `static boolean isIronman()` — Checks if the current character is any non-group ironman
- `static boolean isLoggedIn()` — Checks if you're logged in
- `static boolean isMembers()` — 
- `static boolean isRenderingDisabled()` — 
- `static boolean isUltimateIronman()` — Checks if the current character is an ultimate ironman
- `static boolean isWorldSelectorOpen()` — Checks if the world selector is open
- `static boolean logout()` — 
- `static void loseFocus()` — Sends a focus lost event if the client currently has focus
 This sends no other events, losing focus by mouse would suggest moving mouse off canvas and then losing focus
 Losing focus by keyboard would expect the alt key to be pressed at least (for alt+tab)
- `static boolean readyToLoad()` — 
- `static void removeIgnoreScriptId ​(int id)()` — 
- `static double seededRandom()` — Returns a random number seeded by account name between .9 and 1.1
- `static void setCameraInMotion ​(boolean cameraInMotion)()` — Sets the camera in motion
- `static void setForcedFPS ​(int fps)()` — 
- `static void setIdleTime ​(int idleTime)()` — 
- `static void setMapAngleDirect ​(int angle)()` — 
- `static void setRenderingDisabled ​(boolean disabled)()` — 
- `static void setViewport ​(@NonNull Viewport viewport)()` — Sets the viewport
