# org.dreambot.api.methods.container.impl.Inventory

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/impl/Inventory.html)

Adds an item manually to the inventory collection at the given index
 Not recommended unless you know what you're doing

## Fields

- `static int SLOT_HEIGHT` — 
- `static int SLOT_WIDTH` — 

## Methods

- `static void add ​(int index, Item t)()` — Adds an item manually to the inventory collection at the given index
 Not recommended unless you know what you're doing
- `static boolean add ​( Item t)()` — Adds an item manually to the Inventory collection
 Not recommended unless you know what you're doing.
- `static @NonNull java.util.List<@Nullable Item > all()` — Gets the items in your inventory
- `static @NonNull java.util.List< Item > all ​(@NonNull Filter < Item > filter)()` — A list of all the items.
- `static int capacity()` — Returns the capacity of your inventory (28)
- `static boolean combine ​(int primaryItemId,
       int secondaryItemId)()` — 
- `static boolean combine ​(@NonNull java.lang.String primaryItemName,
       @NonNull java.lang.String secondaryItemName)()` — 
- `static boolean combine ​(@NonNull Item primary,
       @NonNull Item secondary)()` — 
- `static boolean contains ​(int id)()` — Contains boolean.
- `static boolean contains ​(int[] ids)()` — 
- `static boolean contains ​(@NonNull java.lang.String string)()` — Determines if collection contains item with specified name.
- `static boolean contains ​(@NonNull java.lang.String... names)()` — Checks if your collection contains one item which meets one of the specified names.
- `static boolean contains ​(@NonNull Filter < Item > filter)()` — Checks if your collection contains one item which meets the specified filter.
- `static boolean contains ​(@Nullable java.lang.Object o)()` — 
- `static boolean contains ​(java.lang.Integer... ids)()` — Checks if your collection contains one item which meets one of the specified ids.
- `static boolean containsAll ​(int... ids)()` — Checks if your Inventory contains all of the items with specified IDs
- `static boolean containsAll ​(@NonNull java.lang.String... names)()` — Checks if your Inventory contains all of the items with names specified
- `static boolean containsAll ​(@NonNull java.util.Collection<?> collection)()` — Checks if your collection contains all of the items in the collections
- `static int count ​(int id)()` — Count of all the items that match the search.
- `static int count ​(@NonNull java.lang.String name)()` — Count of all the items that match the search.
- `static int count ​(@NonNull Filter < Item > filter)()` — Count of all the items that match the search.
- `static boolean deselect()` — Deselects any item if it is selected
- `static boolean drag ​(int itemId,
    int toSlot)()` — This will move the first matching item in the inventory to the provided slot.
- `static boolean drag ​(@NonNull java.lang.String itemName,
    int toSlot)()` — This will move the first matching item in the inventory to the provided slot.
- `static boolean drag ​(@NonNull Filter < Item > itemFilter,
    int toSlot)()` — This will move the first matching item in the inventory to the provided slot.
- `static boolean drag ​(@NonNull Item item,
    int toSlot)()` — This will move the first matching item in the inventory to the provided slot.
- `static boolean drop ​(int id)()` — Drops the item with specified ID from inventory
- `static boolean drop ​(@NonNull java.lang.String name)()` — Drops the item with specified name from Inventory
- `static boolean drop ​(@NonNull Filter < Item > filter)()` — Drops the item matching specified Filter from Inventory
- `static boolean dropAll()` — Drops all items in your inventory.
- `static boolean dropAll ​(int id)()` — Drops all items in your inventory matching specified ID
- `static boolean dropAll ​(int[] ids)()` — see dropAll(Integer...)
- `static boolean dropAll ​(@NonNull java.lang.String name)()` — Drops all items in your inventory matching specified name
- `static boolean dropAll ​(@NonNull java.lang.String... names)()` — Drops all items in your inventory matching specified names.
- `static boolean dropAll ​(@NonNull Filter < Item > filter)()` — Drops all items in your inventory matching the specified filter
- `static boolean dropAll ​(java.lang.Integer... ids)()` — Drops all items in your inventory matching specified id's
- `static boolean dropAllExcept ​(int[] ids)()` — see dropAllExcept(Integer...)
- `static boolean dropAllExcept ​(@NonNull java.lang.String... names)()` — Drops all items that don't match the given names
- `static boolean dropAllExcept ​(@NonNull Filter < Item > filter)()` — Drops all items that are not filtered.
- `static boolean dropAllExcept ​(java.lang.Integer... ids)()` — Drops all items that don't match the given ID's
- `static int emptySlotCount()` — Empty slot count.
- `static @NonNull java.util.List< Item > except ​(@NonNull Filter < Item > filter)()` — Get all items which do not fit the given criteria.
- `static int fullSlotCount()` — Full slot count.
- `static @Nullable Item get ​(int id)()` — Gets the first item that matches the given item ID
- `static @Nullable Item get ​(int[] ids)()` — 
- `static @Nullable Item get ​(@NonNull java.lang.String name)()` — Get item for specified name.
- `static @Nullable Item get ​(@NonNull java.lang.String... names)()` — 
- `static @Nullable Item get ​(java.lang.Integer... ids)()` — Gets the first item that matches one of the given IDs
- `static @Nullable Item get ​( Filter < Item > filter)()` — 
- `static @NonNull java.lang.String[] getActionsForSlot ​(int slot)()` — 
- `static @NonNull DropPattern getDropPattern()` — Gets the dropping pattern for dropAll(Filter) Defaults to StandardDropPattern.LEFT_TO_RIGHT_THEN_DOWN
- `static int getEmptySlots()` — Gets the count of empty slots in your inventory
- `static int getFirstEmptySlot()` — Gets the first empty slot in your inventory.
- `static int getFirstFullSlot()` — Gets the next full slot in your inventory
- `static int getIdForSlot ​(int slot)()` — Gets the Id of the Item in the slot.
- `static WidgetChild getInventoryWidget()` — Gets the basic inventory widget
 Basic meaning bank not open, ge not open, shop not open, etc
- `static @Nullable Item getItemInSlot ​(int index)()` — Gets item in specified slot.
- `static @Nullable java.lang.String getNameForSlot ​(int slot)()` — Gets the Name for the Item in the slot.
- `static @Nullable Item getRandom ​(int... itemIDs)()` — Gets a random item that matches the item id(s) in your inventory
- `static @Nullable Item getRandom ​(@NonNull java.lang.String... itemNames)()` — Gets a random item that matches the item name(s) in your inventory
- `static @Nullable Item getRandom ​(@NonNull Filter < Item > itemFilter)()` — Gets a random item that matches the item filter in your inventory
- `static int getSelectedItemId()` — Gets the ID of the currently selected item.
- `static int getSelectedItemIndex()` — Gets the index of the currently selected item.
- `static @Nullable java.lang.String getSelectedItemName()` — Gets the currently selected item name
- `static @Nullable WidgetChild getWidgetForSlot ​(int slot)()` — 
- `static @Nullable WidgetChild getWidgetForSlot ​(int slot,
                @Nullable java.lang.String action)()` — 
- `static boolean interact ​(int id)()` — Interact with an Item with specified ID in inventory using the first available action
- `static boolean interact ​(int id,
        @Nullable java.lang.String action)()` — Interact with an Item with specified ID in inventory
- `static boolean interact ​(@NonNull java.lang.String name)()` — Interact with the Item with specified name in Inventory using the first available action
- `static boolean interact ​(@NonNull java.lang.String name,
        @Nullable java.lang.String action)()` — Interact with the Item with specified name in Inventory
- `static boolean interact ​(@NonNull Filter < Item > filter)()` — Interact with an Item with specified ID in inventory using the first available action
- `static boolean interact ​(@NonNull Filter < Item > filter,
        @Nullable java.lang.String action)()` — Interact with an Item with specified ID in inventory
- `static boolean interact ​(@NonNull Item item)()` — Interacts with a given Item with a specified action using the first available action
 If Item has an invalid slot value, it will find slot based on item id
- `static boolean interact ​(@NonNull Item item,
        @Nullable java.lang.String action)()` — Interacts with a given Item with a specified action
 If Item has an invalid slot value, it will find slot based on item id
- `static boolean isEmpty()` — 
- `static boolean isForceNoShift()` — Forces the inventory to ignore whether shift interactions are enabled or not
- `static boolean isFull()` — Determines if container full.
- `static boolean isItemSelected()` — Checks whether an item is currently selected in your inventory
- `static boolean isLoaded()` — Checks if the Inventory Item Table has been successfully loaded within the client through our all() call
- `static boolean isOpen()` — 
- `static boolean isSlotEmpty ​(int slot)()` — Checks if the given slot has an item in it or not
- `static boolean isSlotFull ​(int slot)()` — Checks if the slot has an Item in it
- `static @NonNull java.awt.Rectangle itemBounds ​( Item item)()` — Gets the slot bounds of an item.
- `static boolean onlyContains ​(int[] id)()` — see onlyContains(Integer...)
- `static boolean onlyContains ​(@NonNull java.lang.String... names)()` — Checks if your Inventory only contains items with specified name
- `static boolean onlyContains ​(@NonNull Filter < Item > f)()` — Checks if your Inventory only contains items that match the Filter
- `static boolean onlyContains ​(java.lang.Integer... id)()` — Checks if your Inventory only contains items with specified ID
- `static boolean open()` — 
- `static @Nullable Item set ​(int index,
   @Nullable Item element)()` — 
- `static void setDropPattern ​(@NonNull DropPattern dropPattern)()` — Sets the dropping pattern for dropAll(Filter)
- `static void setForceNoShift ​(boolean forceNoShift)()` — Sets inventory to force no shift during dropping
- `static void setSelectedWidgetItemId ​(int id)()` — 
- `static boolean shouldShift()` — Checks whether shift needs to be pressed for shift interactions
 Only implemented for dropping purposes
- `static int size()` — 
- `static int slot ​(int id)()` — Gets the slot for the item with specified ID.
- `static int slot ​(@NonNull java.lang.String name)()` — Gets the slot for the item with specified name.
- `static int slot ​(@NonNull Filter < Item > filter)()` — Gets the slot for the item with specified name.
- `static @NonNull java.awt.Rectangle slotBounds ​(int slot)()` — Gets the bounds of a slot
- `static boolean slotContains ​(int slot,
            int[] ids)()` — see slotContains(int, Integer...)
- `static boolean slotContains ​(int slot,
            @NonNull java.lang.Integer... ids)()` — Checks if the slot contains items that matches the given ids.
- `static boolean slotContains ​(int slot,
            @NonNull java.lang.String... names)()` — Checks if the slot contains items that matches the given names.
- `static boolean slotContains ​(int slot,
            @NonNull Filter < Item > filter)()` — Checks if the slot contains items that matches the filter.
- `static boolean slotContains ​(int slot,
            @NonNull Item t)()` — Checks if the slot contains items that matches the given ids.
- `static boolean slotInteract ​(int slot)()` — Interacts with specified slot in inventory using the first available action
- `static boolean slotInteract ​(int slot,
            @Nullable java.lang.String action)()` — Interacts with specified slot in inventory
- `static boolean slotNameContains ​(int slot,
                @NonNull java.lang.String sub)()` — Checks if the slot contains items that matches the given ids.
- `static boolean swap ​(int fromSlot,
    int toSlot)()` — Swaps the contents of two inventory slots, either of which can be empty to simply move an item from one to the
 other
- `static boolean swap ​(@NonNull Item firstItem,
    @NonNull Item secondItem)()` — Swaps the first of each item given if found, if you want to swap specific slots use swap(int, int) instead
- `static @Nullable Item @NonNull [] toArray()` — Converts all() to an Item array
- `static boolean use ​(int id)()` — 
- `static boolean use ​(@NonNull java.lang.String name)()` — 
- `static boolean use ​(@NonNull Item item)()` — 
- `static int widgetChildId()` — Gets the basic inventory widget child ID
 Basic meaning bank not open, ge not open, shop not open, etc
- `static int widgetParentId()` — Gets the basic inventory widget parent ID
 Basic meaning bank not open, GE not open, shop not open, etc
