# org.dreambot.api.wrappers.widgets.Menu

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/widgets/Menu.html)

Static class to interact with the top level Menu


## Methods

- `static boolean clickAction ​(java.lang.String action)()` — Clicks the menu action given.
- `static boolean clickAction ​(java.lang.String action,
           java.lang.String name)()` — Click action.
- `static boolean clickAction ​(java.lang.String action,
           java.lang.String name,
           int id)()` — Click action.
- `static boolean clickAction ​(java.lang.String action,
           java.lang.String name, Entity entity)()` — Deprecated. see clickAction(String, Entity)
- `static boolean clickAction ​(java.lang.String action, Entity entity)()` — Click action.
- `static boolean clickIndex ​(int index)()` — Click index.
- `static boolean close()` — Removes the current top level menu from the game interface.
- `static boolean contains ​(java.lang.String action)()` — Determines if menu contains action (NOT THE ENTITY/OBJECT NAME) in one of the menu rows.
- `static boolean contains ​(java.lang.String action,
        java.lang.String object, Entity entity)()` — Deprecated. see contains(String, Entity)
- `static boolean contains ​(java.lang.String action, Entity entity)()` — Determines if menu contains action (NOT THE ENTITY/OBJECT NAME) in one of the menu rows.
- `static boolean containsEntity ​( Entity entity)()` — 
- `static boolean containsObject ​(java.lang.String name)()` — Determines if menu contains object name (NOT THE ACTION) in one of the menu rows.
- `static java.awt.Rectangle getBounds()` — Gets bounds.
- `static int getCount()` — 
- `static java.lang.String getDefaultAction()` — Gets default action.
- `static MenuRow getFirstMenuRow()` — 
- `static int getHeight()` — 
- `static int getIndex ​(java.lang.String action)()` — Gets the index of offset menu item in the list of menu items
- `static int getIndex ​(java.lang.String action,
        java.lang.String object)()` — Gets index.
- `static int getIndex ​(java.lang.String action,
        java.lang.String object,
        int id)()` — Gets the index of offset menu item in the list of menu items using
 the given action, object, and entity index if provided.
- `static int getIndex ​(java.lang.String action,
        java.lang.String object, Entity entity)()` — Deprecated. see getIndex(String, Entity)
- `static int getIndex ​(java.lang.String action, Entity entity)()` — Gets index.
- `static java.awt.Rectangle getIndexRectangle ​(int index)()` — Gets index rectangle.
- `static GameMenu getMenu()` — 
- `static java.util.List< MenuRow > getMenuRows()` — Gets each row of the menu as a MenuRow object
- `static java.util.List< MenuRow > getMenuRows ​(org.dreambot.internal.injector.interfaces.RSMenu menu)()` — 
- `static java.lang.String[] getOptions()` — Deprecated. use getMenuRows for row data
- `static java.util.List< GameMenu > getSubMenus()` — 
- `static int getWidth()` — 
- `static int getX()` — 
- `static int getY()` — 
- `static boolean hover ​(int index)()` — 
- `static boolean inject ​( MenuRow row)()` — 
- `static boolean inject ​( MenuRow row,
      java.awt.Point p)()` — 
- `static boolean isMenuManipulationActive()` — 
- `static boolean isMouseOnAction ​(int index)()` — Is mouse on action.
- `static boolean isMouseOnAction ​(java.lang.String action)()` — Is mouse on action.
- `static boolean isVisible()` — 
- `static boolean mouseOverAction ​(int index)()` — Mouse over action.
- `static boolean mouseOverAction ​(java.lang.String action)()` — Mouse over action.
- `static boolean open()` — 
- `static void toggleMenuManipulation ​(boolean toggle)()` — 
