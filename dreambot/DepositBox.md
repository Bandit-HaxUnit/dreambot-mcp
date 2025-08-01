# org.dreambot.api.methods.depositbox.DepositBox

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/depositbox/DepositBox.html)

A list of all the filtered items.


## Methods

- `static void add ​(int index, Item t)()` — 
- `static boolean add ​( Item t)()` — 
- `static java.util.List< Item > all()` — 
- `static java.util.List< Item > all ​( Filter < Item > filter)()` — A list of all the filtered items.
- `static int capacity()` — 
- `static boolean close()` — Attempts to close an opened deposit box, if open
- `static boolean contains ​(int id)()` — Checks if deposit box contains an Item with given ID
- `static boolean contains ​(java.lang.Integer... ids)()` — Checks if your collection contains at least one item which meets any of the specified ids.
- `static boolean contains ​(java.lang.Object o)()` — 
- `static boolean contains ​(java.lang.String string)()` — Determines if deposit box contains item with specified name.
- `static boolean contains ​(java.lang.String... names)()` — Checks if your collection contains at least one item which meets any of the specified names.
- `static boolean contains ​( Filter < Item > filter)()` — Checks if your collection contains at least one item which meets the specified filter.
- `static boolean containsAll ​(int... ids)()` — Checks if the deposit box contains all of the items with specified IDs
- `static boolean containsAll ​(java.lang.String... names)()` — Checks if the deposit box contains all of the items with names specified
- `static boolean containsAll ​(java.util.Collection<?> collection)()` — Checks if the deposit box contains all of the checks in the given Collection
- `static int count ​(int id)()` — Count of all the items that match the search.
- `static int count ​(java.lang.String name)()` — Count of all the items that match the search.
- `static int count ​( Filter < Item > filter)()` — Count of all the items that match the search.
- `static boolean deposit ​(int id)()` — 
- `static boolean deposit ​(int id,
       int amount)()` — 
- `static boolean deposit ​(java.lang.String name)()` — 
- `static boolean deposit ​(java.lang.String name,
       int amount)()` — 
- `static boolean deposit ​( Filter < Item > filter)()` — 
- `static boolean deposit ​( Filter < Item > filter,
       int amount)()` — 
- `static boolean deposit ​( Item item)()` — 
- `static boolean deposit ​( Item item,
       int amount)()` — 
- `static boolean depositAll ​(int id)()` — 
- `static boolean depositAll ​(java.lang.String name)()` — 
- `static boolean depositAll ​( Filter < Item > filter)()` — 
- `static boolean depositAll ​( Item item)()` — 
- `static boolean depositAllEquipment()` — 
- `static boolean depositAllExcept ​(java.lang.Integer... ids)()` — 
- `static boolean depositAllExcept ​(java.lang.String... names)()` — 
- `static boolean depositAllExcept ​( Filter < Item > filter)()` — 
- `static boolean depositAllItems()` — 
- `static boolean depositAllLoot()` — 
- `static int emptySlotCount()` — Empty slot count.
- `static java.util.List< Item > except ​( Filter < Item > filter)()` — Get all items which do not fit the given criteria.
- `static int fullSlotCount()` — Full slot count.
- `static Item get ​(int id)()` — Gets the first item with the given ID
- `static Item get ​(int[] ids)()` — see get(Integer...)
- `static Item get ​(java.lang.Integer... ids)()` — Gets the first item with the given IDs
- `static Item get ​(java.lang.String name)()` — Get item for specified name.
- `static Item get ​(java.lang.String... names)()` — Gets the first item that matches one of the given names
- `static Item get ​( Filter < Item > filter)()` — Gets the first item that matches the given filter
- `static int getFirstEmptySlot()` — Gets the first empty slot in the deposit box.
- `static int getFirstFullSlot()` — Gets the next full slot in the deposit box
- `static int getIdForSlot ​(int slot)()` — Gets the Id of the Item in the slot.
- `static Item getItemInSlot ​(int slot)()` — Gets item in specified slot.
- `static java.lang.String getNameForSlot ​(int slot)()` — Gets the Name for the Item in the slot.
- `static WidgetChild getSlotWidget ​(int slot)()` — 
- `static boolean isEmpty()` — 
- `static boolean isFull()` — Determines if container full.
- `static boolean isOpen()` — Checks whether you have a deposit box open
- `static boolean isSlotEmpty ​(int slot)()` — 
- `static boolean isSlotFull ​(int slot)()` — Checks if the slot has an Item in it
- `static boolean onlyContains ​(java.lang.Integer... id)()` — Checks if the deposit box only contains items with specified ID
- `static boolean onlyContains ​(java.lang.String... names)()` — Checks if your Inventory only contains items with specified name
- `static boolean onlyContains ​( Filter < Item > f)()` — Checks if the deposit box only contains items that match the Filter
- `static boolean open()` — Attempts to open the nearest loaded Bank Deposit Box
- `static boolean openClosest()` — see open()
- `static Item set ​(int index, Item element)()` — 
- `static int size()` — 
- `static int slot ​(int id)()` — Gets the slot for the item with specified ID.
- `static int slot ​(java.lang.String name)()` — Gets the slot for the item with specified name.
- `static int slot ​( Filter < Item > filter)()` — Gets the slot for the item with specified filter.
- `static java.awt.Rectangle slotBounds ​(int slot)()` — Gets the Rectangle of the slot
- `static boolean slotContains ​(int slot,
            int[] ids)()` — See slotContains(int, Integer...)
- `static boolean slotContains ​(int slot,
            java.lang.Integer... ids)()` — Checks if the slot contains items that matches the given ids.
- `static boolean slotContains ​(int slot,
            java.lang.String name)()` — Checks if the slot contains an item with the name containing the given name
- `static boolean slotContains ​(int slot,
            java.lang.String... names)()` — Checks if the slot contains items that matches the given names.
- `static boolean slotContains ​(int slot, Filter < Item > filter)()` — Checks if the slot contains an item that matches the filter.
- `static boolean slotContains ​(int slot, Item t)()` — Checks if the slot contains the given Item
- `static boolean slotNameContains ​(int slot,
                java.lang.String sub)()` — Deprecated.
- `static java.lang.Object[] toArray()` — 
- `static int widgetChildId()` — 
- `static int widgetParentId()` — 
