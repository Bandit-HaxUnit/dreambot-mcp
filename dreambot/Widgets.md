# org.dreambot.api.methods.widget.Widgets

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/widget/Widgets.html)

API class revolving around Widget and WidgetChild It should be noted that Widget is essentially just a container of WidgetChild Logic in general should not be applied to Widget and should instead be focused on WidgetChild


## Methods

- `static boolean closeAll()` — This will attempt to close out of any interfaces that might be opened that are on the game screen
- `static @Nullable WidgetChild get ​(int @NonNull ... ids)()` — Gets WidgetChild based on the given ids
 Null checks each layer
- `static @Nullable WidgetChild get ​(int parent,
   @NonNull Filter < WidgetChild > filter)()` — Returns the first widget matching the filter for the given parent ID, terminating as soon as one is found.
- `static @Nullable WidgetChild get ​(@NonNull Filter < WidgetChild > filter)()` — Returns the first widget matching the filter, terminating as soon as one is found.
- `static @NonNull java.util.List< WidgetChild > getAll ​(@NonNull Filter < WidgetChild > filter)()` — Gets a List of widget children that match the filter provided
- `static @NonNull java.util.List< WidgetChild > getAllContainingText ​(java.lang.String text)()` — Gets a list of the WidgetChild containing a particular search string
 Try to avoid using this method if you can (ie.
- `static @NonNull java.util.List< Widget > getAllWidgets()` — Gets all the Widget s
- `static @Nullable WidgetChild getChildWidget ​(int parent,
              int child)()` — Deprecated. see get(int...)
- `static @Nullable WidgetChild getMatchingWidget ​(@NonNull Filter < WidgetChild > filter)()` — Deprecated.
- `static @Nullable WidgetChild getSelected()` — Gets the currently selected WidgetChild based on getSelectedWidgetId() and getSelectedWidgetIndex()
- `static @Nullable WidgetChild getSelectedWidget()` — Deprecated. see getSelected()
- `static int getSelectedWidgetId()` — Gets the currently selected widget ID (child ID)
 -1 if none selected
- `static int getSelectedWidgetIndex()` — Gets the currently selected widget index (grandchild ID)
 -1 if selected widget is not a grandchild or if none selected
- `static @Nullable Widget getWidget ​(int id)()` — Gets top level parent Widget based on the id
- `static @Nullable WidgetChild getWidgetChild ​(int @NonNull ... ids)()` — Deprecated.
- `static @NonNull java.util.List< WidgetChild > getWidgetChildrenContainingText ​(java.lang.String text)()` — Deprecated. see getAllContainingText(String)
- `static @NonNull java.util.List< WidgetChild > getWidgets ​(@NonNull Filter < WidgetChild > filter)()` — Deprecated. see getAll(Filter)
- `static int[] getWidgetXArray()` — Gets the widget x array
- `static int[] getWidgetYArray()` — Gets the widget y array
- `static boolean isOpen()` — This checks if any non-default interfaces are open that block the game screen (even partially)
- `static boolean isVisible ​(int @NonNull ... ids)()` — Checks if a WidgetChild is visible
- `static boolean isWidgetSelected()` — Checks to see if you have a widget selected
- `static void setSelectedWidgetId ​(int id)()` — 
- `static void setSelectedWidgetIndex ​(int index)()` — 
