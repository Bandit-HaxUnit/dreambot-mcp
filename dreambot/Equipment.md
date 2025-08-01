# org.dreambot.api.methods.container.impl.equipment.Equipment

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/impl/equipment/Equipment.html)

A list of all the filtered items.


## Methods

- `static void add ​(int index, Item t)()` — 
- `static boolean add ​( Item t)()` — 
- `static @NonNull java.util.List<@Nullable Item > all()` — 
- `static @NonNull java.util.List<@NonNull Item > all ​(@NonNull Filter < Item > filter)()` — A list of all the filtered items.
- `static int capacity()` — Gets the capacity for the equipment interface
- `static boolean contains ​(int id)()` — Contains boolean.
- `static boolean contains ​(int[] ids)()` — 
- `static boolean contains ​(@NonNull java.lang.Object o)()` — 
- `static boolean contains ​(@NonNull Filter < Item > filter)()` — Checks if your equipment contains one item which meets the specified filter.
- `static boolean contains ​(java.lang.Integer... ids)()` — Checks if your equipment contains one item which meets one of the specified ids.
- `static boolean contains ​(java.lang.String string)()` — Determines if collection contains item with specified name.
- `static boolean contains ​(java.lang.String... names)()` — Checks if your equipment contains one item which meets one of the specified names.
- `static boolean containsAll ​(int... ids)()` — Checks if your equipment contains all of the items with specified IDs
- `static boolean containsAll ​(@NonNull java.util.Collection<?> collection)()` — Checks if your equipment contains all of the items in the collections
- `static boolean containsAll ​(java.lang.String... names)()` — Checks if your equipment contains all of the items with names specified
- `static int count ​(int id)()` — Count of all the items that match the search.
- `static int count ​(@NonNull Filter < Item > filter)()` — Count of all the items that match the search.
- `static int count ​(java.lang.String name)()` — Count of all the items that match the search.
- `static int emptySlotCount()` — Gets the number of slots that do not contain items
- `static boolean equip ​(@NonNull EquipmentSlot slot,
     int[] ids)()` — see equip(EquipmentSlot, Integer...)
- `static boolean equip ​(@NonNull EquipmentSlot slot,
     @NonNull Filter < Item > filter)()` — Equips the first item that matches the given filter in the slot provided
- `static boolean equip ​(@NonNull EquipmentSlot slot,
     java.lang.Integer... ids)()` — Equips the first item that matches one of the given IDs in the slot provided
- `static boolean equip ​(@NonNull EquipmentSlot slot,
     java.lang.String... names)()` — Equips the first item that matches one of the given names in the slot provided
- `static @NonNull java.util.List<@NonNull Item > except ​(@NonNull Filter < Item > filter)()` — Get all items which do not fit the given criteria.
- `static int fullSlotCount()` — Gets the number of slots that contains items
- `static @Nullable Item get ​(int id)()` — 
- `static @Nullable Item get ​(int[] ids)()` — 
- `static @Nullable Item get ​(@NonNull Filter < Item > filter)()` — 
- `static @Nullable Item get ​(java.lang.Integer... ids)()` — 
- `static @Nullable Item get ​(java.lang.String name)()` — Get item for specified name.
- `static @Nullable Item get ​(java.lang.String... names)()` — 
- `static int getFirstEmptySlot()` — Gets the first empty slot in your equipment.
- `static int getFirstFullSlot()` — Gets the next full slot in your equipment
- `static int getIdForSlot ​(int slot)()` — Gets the Id of the Item in the slot.
- `static int getIdForSlot ​(@NonNull EquipmentSlot slot)()` — Gets the ID of the Item in the EquipmentSlot
- `static @Nullable Item getItemInSlot ​(int slot)()` — Gets item in specified slot.
- `static @Nullable Item getItemInSlot ​(@NonNull EquipmentSlot equipmentSlot)()` — Gets item in specified slot.
- `static @NonNull java.lang.String getNameForSlot ​(int slot)()` — Gets the Name for the Item in the slot.
- `static @NonNull java.lang.String getNameForSlot ​(@NonNull EquipmentSlot slot)()` — Gets the Name for the Item in the EquipmentSlot .
- `static @Nullable java.awt.Rectangle getSlotBounds ​(@NonNull EquipmentSlot slot)()` — Gets the rectangular bounds of the WidgetChild for the given EquipmentSlot
- `static @Nullable EquipmentSlot getSlotForItem ​(@NonNull Filter < Item > filter)()` — Gets the EquipmentSlot for a given item filter
- `static @Nullable WidgetChild getWidgetForSlot ​(@NonNull EquipmentSlot slot)()` — Gets the WidgetChild for the EquipmentSlot given
- `static boolean interact ​(@NonNull EquipmentSlot slot,
        @Nullable java.lang.String action)()` — Interacts with the slot specified with the action specified
 Opens the Tab.EQUIPMENT tab if needed
- `static boolean isEmpty()` — 
- `static boolean isFull()` — Determines if equipment full.
- `static boolean isLoaded()` — Checks if the internal equipment tables have been loaded
 Used primarily for ItemEventManagers
- `static boolean isOpen()` — 
- `static boolean isSlotEmpty ​(int slot)()` — Checks if the given slot is empty
 Uses the values from EquipmentSlot.getSlot()
- `static boolean isSlotEmpty ​(@NonNull EquipmentSlot slot)()` — Checks if the given EquipmentSlot is empty
- `static boolean isSlotFull ​(int slot)()` — Checks if the slot has an Item in it
 slot is based on EquipmentSlot.getSlot()
- `static boolean isSlotFull ​(@NonNull EquipmentSlot slot)()` — Checks if the given EquipmentSlot is full
- `static boolean onlyContains ​(int[] ids)()` — See onlyContains(Integer...)
- `static boolean onlyContains ​(@NonNull Filter < Item > filter)()` — Checks if your Equipment only contains items that match the Filter
- `static boolean onlyContains ​(java.lang.Integer... ids)()` — Checks if your Equipment only contains items with specified IDs
- `static boolean onlyContains ​(java.lang.String... names)()` — Checks if your equipment only contains items with specified names
- `static boolean open()` — Opens the equipment tab
- `static @Nullable Item set ​(int index, Item element)()` — 
- `static int size()` — 
- `static int slot ​(int id)()` — Gets the slot for the item with specified ID.
- `static int slot ​(@NonNull java.lang.String name)()` — Gets the slot for the item with specified name.
- `static int slot ​(@NonNull Filter < Item > filter)()` — Gets the slot for the item with specified name.
- `static boolean slotContains ​(int slot,
            int[] ids)()` — see slotContains(int, Integer...)
- `static boolean slotContains ​(int slot,
            @NonNull Filter < Item > filter)()` — Checks if the slot contains items that matches the filter.
- `static boolean slotContains ​(int slot,
            @NonNull Item item)()` — Checks if the slot contains the given Item slot based on EquipmentSlot.getSlot()
- `static boolean slotContains ​(int slot,
            java.lang.Integer... ids)()` — Checks if the slot contains an item that matches any the given ids.
- `static boolean slotContains ​(int slot,
            java.lang.String name)()` — Checks if the slot contains an Item that matches the given name.
- `static boolean slotContains ​(int slot,
            java.lang.String... names)()` — Checks if the slot contains any items that match the given names.
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            int[] ids)()` — see slotContains(int, Integer...)
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            @NonNull Filter < Item > filter)()` — Checks if the EquipmentSlot contains items that matches the given filter.
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            @NonNull Item item)()` — Checks if the EquipmentSlot contains the given Item
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            java.lang.Integer... ids)()` — Checks if the EquipmentSlot contains an item that matches any the given ids.
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            java.lang.String name)()` — Checks if the EquipmentSlot contains an item that matches the given name.
- `static boolean slotContains ​(@NonNull EquipmentSlot slot,
            java.lang.String... names)()` — Checks if the EquipmentSlot contains any items that match the given names.
- `static boolean slotNameContains ​(int slot,
                @NonNull java.lang.String sub)()` — Deprecated.
- `static boolean slotNameContains ​(@NonNull EquipmentSlot slot,
                @NonNull java.lang.String sub)()` — Deprecated.
- `static @Nullable java.lang.Object @NonNull [] toArray()` — 
- `static boolean unequip ​(@NonNull EquipmentSlot slot)()` — Unequips the equipment from the equipment slot
- `static boolean unequip ​(@NonNull Filter < Item > filter)()` — Unequips an item that matches the given Filter
- `static int widgetChildId()` — Gets the child ID of the WidgetChild for the equipment interface
- `static int widgetParentId()` — Gets the ID of the parent Widget for the Equipment Interface
