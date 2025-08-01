# org.dreambot.api.wrappers.widgets.WidgetChild

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/widgets/WidgetChild.html)

Note: This shouldn't be used by API users, it's an internal constructor.


## Methods

- ` boolean containsMouse()` — Deprecated. not used
- ` boolean equals ​(java.lang.Object o)()` — 
- `@Nullable java.lang.String[] getActions()` — Gets the Actions of a WidgetChild
- ` int getActionType()` — Gets the action type of a WidgetChild
- ` int getBorderThickness()` — Deprecated. not useful
- ` int getBoundsIndex()` — Gets the bounds index of a WidgetChild
- `@Nullable WidgetChild getChild ​(int id)()` — Gets a specific WidgetChild of the WidgetChild
- ` int getChildId()` — Gets the second level (child) ID of this WidgetChild
- `@NonNull java.util.List< Item > getChildItems()` — Gets a List of Items from the WidgetChild's children
- `@Nullable WidgetChild @NonNull [] getChildren()` — Gets the Children of aWidgetChild
- ` int getChildrenCount()` — 
- ` int getChildSequenceId()` — Deprecated. not useful
- ` int getChildTextureID()` — Deprecated. not useful
- ` int[] getContentIds()` — Gets the Content IDs of a WidgetChild
- ` int[] getContentIDs()` — Deprecated. see getContentIds()
- ` int[] getContentStackSizes()` — gets the Content stack sizes of a WidgetChild
- ` int getContentType()` — 
- ` int getDisabledMediaID()` — Gets the Disabled Media ID of the WidgetChild
- ` int getDisabledMediaType()` — Gets the Disabled Media Type of the WidgetChild
- ` int getDragDeadTime()` — 
- ` int getEnabledMediaID()` — Gets the Enabled Media ID of the WidgetChild
- ` int getEnabledMediaType()` — Gets the Enabled Media Type of the WidgetChild
- ` int getGrandChildId()` — Gets the 3rd level (grandchild) ID of the WidgetChild
- ` int getHeight()` — Gets the height of a WidgetChild
- ` int getID()` — Deprecated. see getChildId()
- ` int getIndex()` — Deprecated. see getGrandChildId()
- `@NonNull Item getItem()` — Gets the Item held in the WidgetChild
- ` int getItemId()` — Gets the Item ID of the WidgetChild
- `@NonNull java.util.List< Item > getItems()` — Get a List of Items held in the WidgetChild
- ` int getItemStack()` — Gets the item stack size of the WidgetChild
- `@Nullable java.lang.String getLeftClickAction()` — 
- ` int getLoopCycle()` — Gets the Loop Cycle of the WidgetChild
- ` int getModelRotationX()` — 
- ` int getModelRotationY()` — 
- ` int getModelRotationZ()` — 
- ` java.lang.String getName()` — 
- ` int getParentID()` — Deprecated. see getWidgetId()
- ` int getRawId()` — Gets the Raw ID of the WidgetChild
 Used with bitwise conversions to find parent ID and child ID
- ` int getRealID()` — Deprecated. see getRawId()
- ` int getRealParentID()` — Gets the Real Parent ID of the WidgetChild
- `@NonNull java.awt.Rectangle getRectangle()` — Gets the Rectangle of the WidgetChild
- ` org.dreambot.internal.injector.interfaces.RSWidget getReference()` — 
- ` int getRelativeX()` — Gets the Relative X location of the WidgetChild
- ` int getRelativeY()` — Gets the Relative Y location of a WidgetChild
- ` int getScrollMax()` — Gets the scroll max value of the WidgetChild
- ` int getScrollX()` — Gets the scrolled X position of the WidgetChild
- ` int getScrollY()` — Gets the scrolled Y position of theWidgetChild
- `@Nullable java.lang.String getSelectedAction()` — Gets the selected action of the widget.
- ` int getSequenceId()` — Gets the Sprite ID of the WidgetChild
- ` int getSequenceIndex()` — Gets the Sprite ID of the WidgetChild
- ` int getShadowColor()` — Deprecated. not useful
- `@Nullable WidgetChild getSibling ​(int offset)()` — This returns the sibling, another WidgetChild with the same parent and grand parent if applicable, offset by the
 provided offset
- `@Nullable java.lang.String getSpell()` — Gets the Spell of the WidgetChild.
- ` int getSpriteAngle()` — 
- ` int getSubActionIndex ​(java.lang.String action)()` — 
- ` java.lang.String[][] getSubActions()` — 
- `@NonNull java.lang.String getText()` — Gets the Text of a WidgetChild
- ` int getTextColor()` — Gets the text color of the WidgetChild
- ` int getTextureId()` — Gets the Texture ID of the WidgetChild
- `@Nullable java.lang.String getTooltip()` — Gets the tooltip of the WidgetChild
- ` int getType()` — gets the type value of the WidgetChild
- ` int getWidgetId()` — Gets the top level ID of the widget
- ` int getWidth()` — Gets the Width of the WidgetChild
- ` int getX()` — Gets the X value of the location of the WidgetChild
- ` int getY()` — Gets the Y value of the location of the WidgetChild
- ` boolean hasAction ​(@NonNull java.lang.String action)()` — Checks to see if any of this widget's actions contains (case-insensitive) the given action
- ` boolean hasActionExact ​(@NonNull java.lang.String action)()` — Checks to see if this widget has the full given action
- ` int hashCode()` — 
- ` boolean hasListener()` — 
- ` boolean hasScript()` — 
- ` boolean hasSubAction ​(java.lang.String action)()` — 
- ` boolean interact()` — Clicks the WidgetChild
- ` boolean interact ​(@NonNull Filter <java.lang.String> filter)()` — Interacts with a WidgetChild with the first matching action
- ` boolean interact ​(@Nullable java.lang.String action)()` — Interacts with a WidgetChild with a specified action
- ` boolean isGrandChild()` — Checks if the WidgetChild is a grandchild
- ` boolean isHidden()` — Checks if the WidgetChild is hidden
- ` boolean isVisible()` — Checks if the WidgetChild is visible
- ` void setContainsMouse ​(boolean contains)()` — Deprecated. not used
- ` void setContentIds ​(int[] ids)()` — 
- ` void setContentIDs ​(int[] ids)()` — Deprecated. see setContentIds(int[])
- ` void setContentStackSizes ​(int[] sizes)()` — 
- ` void setDragDeadTime ​(int time)()` — 
- ` void setHasListener ​(boolean has)()` — 
- ` void setHasScript ​(boolean has)()` — Deprecated. not useful
- ` void setIndex ​(int index)()` — 
- ` void setItemId ​(int id)()` — 
- ` void setItemStack ​(int stack)()` — 
- ` void setText ​(java.lang.String text)()` — 
- ` java.lang.String toString()` — 
- ` void updateReference ​(java.lang.Object reference)()` — This shouldn't be used by API users, it's an internal method.
