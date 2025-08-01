# org.dreambot.api.input.Mouse

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/Mouse.html)

Please note: In general you do not have to concern yourself with these methods. The methods here will be called from interact methods by the API (such as the interact method in RectangleDestination )


## Methods

- `static void addModifierFromClick ​( MouseButton mode)()` — Adds to the current modifier based on the MouseButton.getMask() called before a MouseEvent.MOUSE_PRESSED event
- `static boolean click()` — Triggers a left click
- `static boolean click ​(boolean right)()` — Triggers a left click
- `static boolean click ​(java.awt.Point destination)()` — Moves mouse to point, and preforms left click.
- `static boolean click ​(java.awt.Point destination,
     boolean right)()` — Moves mouse to point, and preforms desired type of click,
 as determines by arguments.
- `static boolean click ​(java.awt.Rectangle destination)()` — Moves mouse to rectangle, and preforms left click.
- `static boolean click ​(java.awt.Rectangle destination,
     boolean right)()` — Moves mouse to rectangle, and preforms desired type of click,
 as determines by arguments.
- `static boolean click ​( ClickMode mode)()` — Deprecated. see click(MouseButton)
- `static boolean click ​( MouseButton mode)()` — Triggers a click as determined by the MouseButton
- `static boolean click ​( AbstractMouseDestination destination)()` — Moves mouse to destination, and preforms left click.
- `static boolean click ​( AbstractMouseDestination <?> destination, MouseButton type)()` — Triggers a click based from MouseButton at desired AbstractMouseDestination .
- `static boolean click ​( AbstractMouseDestination destination,
     boolean right)()` — Moves mouse to destination, and preforms desired type of click,
 as determines by arguments.
- `static boolean click ​( AbstractMouseDestination destination, ClickMode type)()` — Deprecated. see click(AbstractMouseDestination, MouseButton)
- `static boolean click ​( Entity destination)()` — Moves mouse to entity, and preforms left click.
- `static boolean click ​( Entity destination,
     boolean right)()` — Moves mouse to entity, and preforms desired type of click,
 as determines by arguments.
- `static boolean drag ​(java.awt.Point point)()` — Drags the mouse from current point to the given point
- `static boolean drag ​(java.awt.Rectangle rectangle)()` — Drags the mouse from current position to the given Rectangle
- `static boolean drag ​( AbstractMouseDestination <?> destination)()` — Drags the mouse to the given AbstractMouseDestination
 Automatically temporarily disables mouse hop if enabled
- `static boolean drag ​( Tile tile)()` — Drags the mouse from the current point to the given Tile
- `static boolean drag ​( Entity entity)()` — Drags the mouse from the current position to the given Entity
- `static int getCrosshairColorId()` — Gets the current crosshair color of the mouse.
- `static int getCrosshairColorID()` — Deprecated. see getCrosshairColorId()
- `static CrosshairState getCrosshairState()` — Gets the current crosshair color of the mouse.
- `static int getCurrentModifiers()` — Gets the current event modifiers from holding mouse buttons
- `static MouseAlgorithm getDefaultMouseAlgorithm()` — Returns DreamBot's default StandardMouseAlgorithm mouse algorithm implementation
 Primarily used for backwards compatibility for MouseMovementAlgorithm default click implementations
- `static java.util.List< Entity > getEntitiesOnCursor()` — Gets a list of the entities that the cursor is hovering over
- `static int getIdleTime()` — Gets the idle time.
- `static java.awt.Point getLastClicked()` — Gets last clicked position by the client
- `static long getLastClickedTime()` — Returns the last click time in milliseconds.
- `static int getLastClickedX()` — Gets last clicked x position by the client
- `static int getLastClickedY()` — Gets last clicked y position by the client
- `static int getLastCrosshairColorId()` — Gets the crosshair color from the last click.
- `static int getLastCrosshairColorID()` — Deprecated. see getLastCrosshairColorId()
- `static double getLastMouseDirection()` — 
- `static double getLastMouseMagnitude()` — 
- `static long getLastMouseMoveTime()` — 
- `static MouseAlgorithm getMouseAlgorithm()` — Returns the currently set
- `static MouseMovementAlgorithm getMouseMovementAlgorithm()` — Deprecated. see getMouseAlgorithm()
- `static long getMouseMoveResetTimeMillis()` — 
- `static MouseSettings getMouseSettings()` — Grabs the MouseSettings
- `static long[] getOnCursorUIDs()` — 
- `static java.awt.Point getPointOutsideScreen()` — Returns a random point slightly off of the game canvas
- `static java.awt.Point getPosition()` — Gets the current mouse position
- `static long[] getRawOnCursorUIDs()` — 
- `static int getRSLastClickedX()` — 
- `static int getRSLastClickedY()` — 
- `static Tile getTileOnCursor()` — Gets the closest tile that it on the mouse's cursor
- `static int getUIDCount()` — 
- `static int getX()` — Gets the current mouse X coordinate of the mouse
- `static int getY()` — Gets the current mouse Y coordinate of the mouse
- `static boolean hop ​(int x,
   int y)()` — Method to 'hop' the mouse position, instantly.
- `static boolean hop ​(java.awt.Point destination)()` — Method to 'hop' the mouse position, instantly.
- `static boolean isAlwaysHop()` — 
- `static boolean isButtonPressed ​( MouseButton button)()` — 
- `static boolean isForceDrag()` — 
- `static boolean isMouseDragging()` — 
- `static boolean isMouseHeldDown()` — 
- `static boolean isMouseInScreen()` — Method to determine if the mouse cursor is in the screen.
- `static boolean loseFocus ​(int sleepBeforeLoseFocus)()` — Moves mouse outside of screen, sleeps for the given amount in ms, then calls a focus lost event
 Does not run if client already doesn't have focus
 If Mouse is already outside of screen, it will not re-move it outside of screen
- `static void mouseDownUntil ​(int timeout, Condition c)()` — Hold mouse down until condition is true, with specified timeout
 Does not create its own thread!
- `static boolean move()` — Moves the mouse to random gaussian distributed destination near the location of your current
 position if the mouse is on screen, otherwise will base position from center of canvas.
- `static boolean move ​(java.awt.Point point)()` — Moves the mouse to a specified point
- `static boolean move ​(java.awt.Rectangle rectangle)()` — Moves the mouse to a specified rectangle
- `static boolean move ​( AbstractMouseDestination <?> destination)()` — Moves the mouse to a destination
 Does not click"
 If isAlwaysHop() is true, automatically adjust to call hop(Point) using AbstractMouseDestination.getSuitablePoint()
- `static boolean move ​( Tile tile)()` — 
- `static boolean move ​( Entity entity)()` — Moves the mouse to a destination
- `static boolean moveMouseOutsideScreen()` — Deprecated. see moveOutsideScreen()
- `static boolean moveOutsideScreen()` — Moves the mouse outside the screen and sends a focus lost event to the canvas
 See moveOutsideScreen(boolean) with param true
- `static boolean moveOutsideScreen ​(boolean loseFocus)()` — Moves mouse outside the screen, losing focus based on loseFocus parameter
 Does not run if mouse is not in screen
 If loseFocus is true see loseFocus(int) with a default time of random(100,3000)
- `static void removeModifierFromClick ​( MouseButton mode)()` — Removes the mask given by MouseButton.getMask() , called after a MouseEvent.MOUSE_CLICKED event
- `static void reset()` — 
- `static void resetButtons()` — 
- `static boolean scroll ​(boolean up,
      int timeout, Condition c)()` — Scrolls mouse until the condition is true, with specified timeout
- `static boolean scrollDown ​(int timeout, Condition c)()` — Scrolls mouse wheel down until Condition is true or timeout is met
- `static void scrollDownUntil ​(int timeout, Condition c)()` — Deprecated. see scrollDown(int, Condition)
- `static void scrollUntil ​(boolean up,
           int timeout, Condition c)()` — Scrolls mouse until the condition is true, with specified timeout
- `static boolean scrollUp ​(int timeout, Condition c)()` — Scrolls mouse wheel up until Condition is true or timeout is met
- `static void scrollUpUntil ​(int timeout, Condition c)()` — Deprecated. see scrollUp(int, Condition)
- `static void setAlwaysHop ​(boolean alwaysHop)()` — 
- `static void setForceDrag ​(boolean forceDrag)()` — 
- `static void setLastClickPosition ​(java.awt.Point lastClickPosition2)()` — 
- `static void setLastCrosshairColorID ​(int last)()` — Set internally during mouse click operations
- `static void setLastMouseDirection ​(double lastMouseDirection2)()` — 
- `static void setLastMouseMagnitude ​(double lastMouseMagnitude2)()` — 
- `static void setLastMouseMoveTime ​(long lastMouseMoveTime2)()` — 
- `static void setMouseAlgorithm ​( MouseAlgorithm algorithm)()` — Sets the mouse algorithm implementation the client uses for mouse movement and clicks
- `static void setMouseDragging ​(boolean dragging)()` — 
- `static void setMouseMovementAlgorithm ​( MouseMovementAlgorithm algorithm)()` — Deprecated. see setMouseAlgorithm(MouseAlgorithm)
- `static void setPosition ​(int x,
           int y)()` — 
- `static void toggleButtonPressed ​( MouseButton button,
                   boolean pressed)()` — 
