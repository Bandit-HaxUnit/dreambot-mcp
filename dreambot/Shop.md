# org.dreambot.api.methods.container.impl.Shop

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/impl/Shop.html)

A list of all the filtered items.

## Fields

- `static java.lang.String ACTION_TRADE` — 
- `static java.lang.String BUY_FIFTY` — 
- `static java.lang.String BUY_FIVE` — 
- `static java.lang.String BUY_ONE` — 
- `static java.lang.String BUY_TEN` — 
- `static int ID_NULL_SHOP_ITEM` — 
- `static java.lang.String SELL_FIFTY` — 
- `static java.lang.String SELL_FIVE` — 
- `static java.lang.String SELL_ONE` — 
- `static java.lang.String SELL_TEN` — 

## Methods

- `static void add ​(int index, Item t)()` — 
- `static boolean add ​( Item t)()` — 
- `static java.util.List< Item > all()` — 
- `static java.util.List< Item > all ​( Filter < Item > filter)()` — A list of all the filtered items.
- `static int capacity()` — 
- `static boolean close()` — Closes the shop interface.
- `static boolean contains ​(int id)()` — Checks if the Shop contains an Item with the given id
- `static boolean contains ​(int[] ids)()` — 
- `static boolean contains ​(java.lang.Integer... ids)()` — Checks if the Shop contains at least one item which meets one of the specified ids.
- `static boolean contains ​(java.lang.Object o)()` — Checks if the Shop contains an Item matching the given Object
 Object could be Integer, String, Filter, or a given Item
 Logs an error if object type is not supported.
- `static boolean contains ​(java.lang.String string)()` — Determines if the Shop contains item with specified name.
- `static boolean contains ​(java.lang.String... names)()` — Checks if the Shop contains at least one item which meets one of the specified names.
- `static boolean contains ​( Filter < Item > filter)()` — Checks if the SHop contains at least one item which meets the specified filter.
- `static boolean containsAll ​(int[] ids)()` — Checks if the Shop contains all the items with specified IDs
- `static boolean containsAll ​(java.lang.Integer... ids)()` — See containsAll(int[])
- `static boolean containsAll ​(java.lang.String... names)()` — Checks if the Shop contains all the items with names specified
- `static boolean containsAll ​(java.util.Collection<?> collection)()` — Checks if the Shop contains all the items that match everything in the given collection
 Uses contains(Object)
- `static int count ​(int id)()` — Count of the item that matches the given id.
- `static int count ​(int[] ids)()` — The total count of all the items that match the given ids
- `static int count ​(java.lang.Integer... ids)()` — See count(int[])
- `static int count ​(java.lang.String name)()` — Count of the item that matches the given name
- `static int count ​(java.lang.String... names)()` — Count of all the items that match the given names
- `static int count ​( Filter < Item > filter)()` — Count of all the items that match the filter.
- `static int emptySlotCount()` — Empty slot count.
- `static java.util.List< Item > except ​( Filter < Item > filter)()` — Get all items which do not fit the given criteria.
- `static int fullSlotCount()` — Full slot count.
- `static Item get ​(int id)()` — Gets the first Item matching the given ID
- `static Item get ​(int[] ids)()` — See get(Integer...)
- `static Item get ​(java.lang.Integer... ids)()` — Gets the first Item matching the given IDs
- `static Item get ​(java.lang.String name)()` — Get item for specified name.
- `static Item get ​(java.lang.String... names)()` — Get the first item that matches one of the given names
- `static Item get ​( Filter < Item > filter)()` — Gets the first item that matches the given filter
- `static int getFirstEmptySlot()` — Gets the first empty slot in the Shop.
- `static int getFirstFullSlot()` — Gets the next full slot in the Shop
- `static int getIdForSlot ​(int slot)()` — Gets the Id of the Item in the slot.
- `static Item getItemInSlot ​(int index)()` — Gets item in the specified slot.
- `static java.lang.String getNameForSlot ​(int slot)()` — Gets the Name for the Item in the slot.
- `static Widget getParent()` — Gets parent widget for current shop.
- `static java.awt.Rectangle getSlotBounds ​(int slot)()` — Gets a Rectangle of the Item's slot
- `static java.awt.Rectangle getSlotBounds ​( Item item)()` — Gets a Rectangle of the Item's slot
- `static java.lang.String getTitle()` — Gets the title of the current shop widget.
- `static boolean interact ​( Filter < Item > filter,
        java.lang.String action)()` — Interacts with an Item in the shop
- `static boolean isEmpty()` — 
- `static boolean isFull()` — Determines if Shop full.
- `static boolean isOpen()` — Determines if a shop widget is open.
- `static boolean isSlotEmpty ​(int slot)()` — 
- `static boolean isSlotFull ​(int slot)()` — Checks if the slot has an Item in it
- `static boolean onlyContains ​(int[] id)()` — 
- `static boolean onlyContains ​(java.lang.Integer... id)()` — Checks if the shop only contains items with specified ID
- `static boolean onlyContains ​(java.lang.String... names)()` — Checks if the shop only contains items with specified name
- `static boolean onlyContains ​( Filter < Item > f)()` — Checks if the shop only contains items that match the Filter
- `static boolean open()` — 
- `static boolean open ​(int shopId)()` — 
- `static boolean open ​(java.lang.String shopName)()` — 
- `static boolean purchase ​(int id,
        int amount)()` — Buys an item from the store with an adjustable amount.
- `static boolean purchase ​(java.lang.String name,
        int amount)()` — Buys an item from the shop with an adjustable amount.
- `static boolean purchase ​( Filter < Item > filter,
        int amount)()` — Buys an item from the shop with an adjustable amount.
- `static boolean purchase ​( Item item,
        int amount)()` — Buys an item from the shop with an adjustable amount.
- `static boolean purchaseFifty ​(int id)()` — Purchases fifty of the Item
- `static boolean purchaseFifty ​(java.lang.String name)()` — Purchases fifty of the Item
- `static boolean purchaseFifty ​( Filter < Item > filter)()` — Purchases fifty of the Item
- `static boolean purchaseFifty ​( Item item)()` — Purchases fifty of the Item
- `static boolean purchaseFive ​(int id)()` — Purchases five of the Item
- `static boolean purchaseFive ​(java.lang.String name)()` — Purchases five of the Item
- `static boolean purchaseFive ​( Filter < Item > filter)()` — Purchases five of the Item
- `static boolean purchaseFive ​( Item item)()` — Purchases five of the Item
- `static boolean purchaseOne ​(int id)()` — Purchases one of the Item
- `static boolean purchaseOne ​(java.lang.String name)()` — Purchases one of the Item
- `static boolean purchaseOne ​( Filter < Item > filter)()` — Purchases one of the Item
- `static boolean purchaseOne ​( Item item)()` — Purchases one of the Item
- `static boolean purchaseTen ​(int id)()` — Purchases ten of the Item
- `static boolean purchaseTen ​(java.lang.String name)()` — Purchases ten of the Item
- `static boolean purchaseTen ​( Filter < Item > filter)()` — Purchases ten of the Item
- `static boolean purchaseTen ​( Item item)()` — Purchases ten of the Item
- `static boolean sell ​(int id,
    int amount)()` — Sells an item from your inventory with an adjustable amount.
- `static boolean sell ​(java.lang.String name,
    int amount)()` — Sells an item from your inventory with an adjustable amount.
- `static boolean sell ​( Filter < Item > filter,
    int amount)()` — Sells an item from your inventory with an adjustable amount.
- `static boolean sell ​( Item item,
    int amount)()` — Sells an item from your inventory with an adjustable amount.
- `static boolean sellFifty ​(int id)()` — Sells fifty of the Item
- `static boolean sellFifty ​(java.lang.String name)()` — Sells fifty of the Item
- `static boolean sellFifty ​( Filter < Item > filter)()` — Sells fifty of the Item
- `static boolean sellFifty ​( Item item)()` — Sells fifty of the item.
- `static boolean sellFive ​(int id)()` — Sells five of the Item
- `static boolean sellFive ​(java.lang.String name)()` — Sells five of the Item
- `static boolean sellFive ​( Filter < Item > filter)()` — Sells five of the Item
- `static boolean sellFive ​( Item item)()` — Sells five of the item.
- `static boolean sellOne ​(int id)()` — Sells one of the Item
- `static boolean sellOne ​(java.lang.String name)()` — Sells one of the Item
- `static boolean sellOne ​( Filter < Item > filter)()` — Sells one of the Item
- `static boolean sellOne ​( Item item)()` — Sells one of the Item
- `static boolean sellTen ​(int id)()` — Sells ten of the Item
- `static boolean sellTen ​(java.lang.String name)()` — Sells ten of the Item
- `static boolean sellTen ​( Filter < Item > filter)()` — Sells ten of the Item
- `static boolean sellTen ​( Item item)()` — Sells ten of the item.
- `static Item set ​(int index, Item element)()` — 
- `static int size()` — 
- `static int slot ​(int id)()` — Gets the slot for the item with the specified ID.
- `static int slot ​(java.lang.String name)()` — Gets the slot for the item with the specified name.
- `static int slot ​( Filter < Item > filter)()` — Gets the slot for the item that matches the given Filter
- `static boolean slotContains ​(int slot,
            int[] ids)()` — See slotContains(int, Integer...)
- `static boolean slotContains ​(int slot,
            java.lang.Integer... ids)()` — Checks if the slot contains an item that matches one of the given ids
- `static boolean slotContains ​(int slot,
            java.lang.String... names)()` — Checks if the slot contains an item that matches the given names.
- `static boolean slotContains ​(int slot, Filter < Item > filter)()` — Checks if the slot contains an item that matches the filter.
- `static boolean slotContains ​(int slot, Item t)()` — Checks if the slot contains the given Item
- `static boolean slotNameContains ​(int slot,
                java.lang.String sub)()` — Checks if the slot contains an item that matches the given name
- `static java.lang.Object[] toArray()` — 
