# org.dreambot.core.Instance

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/core/Instance.html)

Returns the current DreamBot client version

## Fields

- `static Instance instance` — 

## Methods

- ` void addEventListener ​(@NonNull java.util.EventListener listener)()` — 
- ` void destroy()` — 
- `static void dispatchCanvasEvent ​(@NonNull java.awt.AWTEvent event)()` — 
- ` boolean drawMouse()` — 
- ` void enableInputs()` — 
- ` boolean failedToLoad()` — 
- ` java.applet.Applet getApplet()` — 
- `static java.awt.Canvas getCanvas()` — 
- `static @NonNull java.lang.String getClientVersion()` — Returns the current DreamBot client version
- `@Nullable java.lang.String getDiscordWebhook()` — Gets the user's Discord webhook URL
- ` org.dreambot.internal.fields.FieldLoader getFieldLoader()` — 
- `static @NonNull Instance getInstance()` — 
- ` org.dreambot.internal.loader.InstanceLoader getLoader()` — 
- `@NonNull MouseMovementAlgorithm getMouseMovementAlgorithm()` — Deprecated. see Mouse.getMouseMovementAlgorithm()
- `static @Nullable java.lang.String getProxyName()` — Gets the client's proxy nickname, null if no proxy selected
- `@Nullable RandomManager getRandomManager()` — Gets the current script's random manager, or null if script manager/current script are null.
- `static @Nullable java.lang.Thread getRandomManagerThread()` — 
- ` ScriptManager getScriptManager()` — 
- ` org.dreambot.internal.InstanceGUI getUI()` — 
- `@Nullable java.lang.String getUserAgent()` — 
- ` org.dreambot.internal.loader.InstanceWrapper getWrapper()` — 
- `static boolean isCacheLoaded()` — Deprecated.
- `static boolean isClientOutdated()` — Checks if the currently running client is outdated.
- `static boolean isCovertEnabled()` — 
- `static boolean isDeveloperModeActive()` — Checks to see if the client's Developer Mode is active
- `static boolean isDisableDebugging()` — 
- `static boolean isDisableGameExplorer()` — 
- `static boolean isForceDisableMouseInput()` — 
- `static boolean isForcePaint()` — 
- `static boolean isHidingUsernames()` — 
- ` boolean isKeyboardInputEnabled()` — 
- `static boolean isMouseInputEnabled()` — 
- ` boolean isWorldSet()` — 
- `static void minimize()` — This method minimizes (dock) the whole DreamBot program
- `static void onInterrupted ​(java.lang.Throwable e)()` — 
- ` void removeEventListener ​(@NonNull java.util.EventListener listener)()` — 
- ` void run()` — 
- ` void setCanvas ​(@NonNull java.awt.Canvas canvas)()` — 
- `static void setDisableDebugging ​(boolean disabled)()` — Disables debugging tools and logs.
- `static void setDisableGameExplorer ​(boolean disabled)()` — Sets whether the Game Explorer window can be opened and used or not.
- ` void setDrawMouse ​(boolean drawMouse)()` — 
- `static void setDrawScriptPaint ​(boolean shouldDraw)()` — 
- `static void setForceDisableMouseInput ​(boolean disabled)()` — Forces no human mouse input allowed
- `static void setForcePaint ​(boolean disabled)()` — Forces showing the script paint, ignores user settings.
- ` void setKeyboardInputEnabled ​(boolean keyboardInputEnabled)()` — 
- ` void setMouseInputEnabled ​(boolean mouseInputEnabled)()` — 
- ` void setMouseMovementAlgorithm ​(@NonNull MouseMovementAlgorithm algorithm)()` — Deprecated. see Mouse.setMouseMovementAlgorithm(MouseMovementAlgorithm)
- `static void setShouldStart ​(boolean shouldStart)()` — 
- `static boolean shouldDrawScriptPaint()` — 
- `static void show()` — This method will un-minimize and bring the whole DreamBot program to the front of your desktop
- ` void update()` — 
