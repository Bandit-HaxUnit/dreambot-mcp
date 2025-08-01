# org.dreambot.api.wrappers.widgets.GameMenu

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/widgets/GameMenu.html)

Clicks the menu action given.


## Methods

- ` boolean clickAction ​(java.lang.String action)()` — Clicks the menu action given.
- ` boolean clickAction ​(java.lang.String action,
           java.lang.String name)()` — Click action.
- ` boolean clickAction ​(java.lang.String action,
           java.lang.String name,
           int id)()` — Click action.
- ` boolean clickAction ​(java.lang.String action, Entity entity)()` — Click action.
- ` boolean clickIndex ​(int index)()` — Click index.
- ` boolean close()` — Removes the current menu from the game interface.
- ` boolean contains ​(java.lang.String action)()` — Determines if menu contains action (NOT THE ENTITY/OBJECT NAME) in one of the menu rows.
- ` boolean contains ​(java.lang.String action, Entity entity)()` — Determines if menu contains action (NOT THE ENTITY/OBJECT NAME) in one of the menu rows.
- ` boolean containsEntity ​( Entity entity)()` — 
- ` boolean containsObject ​(java.lang.String name)()` — Determines if menu contains object name (NOT THE ACTION) in one of the menu rows.
- ` java.awt.Rectangle getBounds()` — Gets bounds.
- ` int getCount()` — 
- ` java.lang.String getDefaultAction()` — Gets default action.
- ` MenuRow getFirstMenuRow()` — 
- ` int getHeight()` — 
- ` int getIndex ​(java.lang.String action)()` — Gets the index of offset menu item in the list of menu items
- ` int getIndex ​(java.lang.String action,
        java.lang.String object)()` — Gets index.
- ` int getIndex ​(java.lang.String action,
        java.lang.String object,
        int id)()` — Gets the index of offset menu item in the list of menu items using
 the given action, object, and entity index if provided.
- ` int getIndex ​(java.lang.String action, Entity entity)()` — Gets index.
- ` java.awt.Rectangle getIndexRectangle ​(int index)()` — Gets index rectangle.
- ` int getLastHovered()` — 
- `java.util.List< MenuRow > getMenuRows()` — Gets each row of the menu as a MenuRow object
- ` GameMenu getMenuWithAction ​(java.lang.String action)()` — 
- ` java.lang.String[] getOptions()` — 
- ` int getSubIndex()` — 
- `java.util.List< GameMenu > getSubMenu()` — 
- ` int getWidth()` — 
- ` int getX()` — 
- ` int getY()` — 
- ` boolean hover ​(int index)()` — 
- ` boolean isMouseOnAction ​(int index)()` — Is mouse on action.
- ` boolean isMouseOnAction ​(java.lang.String action)()` — Is mouse on action.
- ` boolean isVisible()` — 
- ` boolean mouseOverAction ​(int index)()` — Mouse over action.
- ` boolean mouseOverAction ​(java.lang.String action)()` — Mouse over action.
- ` boolean open()` — 
