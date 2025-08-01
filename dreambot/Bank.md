# org.dreambot.api.methods.container.impl.bank.Bank

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/impl/bank/Bank.html)

This allows you to add an item to the bank history cache, it should only be necessary if you're doing things
 outside our API.


## Methods

- `static boolean addToBankHistoryCache ​(@NonNull Item item)()` — This allows you to add an item to the bank history cache, it should only be necessary if you're doing things
 outside our API.
- `static @NonNull java.util.List<@Nullable Item > all()` — Gets the items in your bank
- `static @NonNull java.util.List< Item > all ​(@NonNull Filter < Item > filter)()` — A list of all the non-null items that match the given filter
 Filters out null before checking against the filter
- `static int availableTabs()` — Gets the number of tabs currently available
- `static @NonNull java.awt.Rectangle calculateSlotPosition ​(int slot)()` — Gets the virtual position for the specified slot.
- `static int capacity()` — Gets the bank's max capacity
- `static boolean close()` — Exits the bank with the close button.
- `static boolean contains ​(int id)()` — Checks if the bank contains the given ID
 Placeholders are ignored
- `static boolean contains ​(int[] ids)()` — See contains(Integer...)
- `static boolean contains ​(@NonNull java.lang.Integer... ids)()` — Checks if your collection contains at least one item which meets one of the specified ids.
- `static boolean contains ​(@NonNull java.lang.Object o)()` — Checks to see if the bank contains an item matching the given Object
 Placeholders are ignored
- `static boolean contains ​(@NonNull java.lang.String string)()` — Determines if bank contains an item that matches the given name.
- `static boolean contains ​(@NonNull java.lang.String... names)()` — Checks if your collection contains at least one item which meets one of the specified names.
- `static boolean contains ​(@NonNull Filter < Item > filter)()` — Checks if your collection contains at least one item which meets the specified filter.
- `static boolean containsAll ​(int[] ids)()` — see containsAll(Integer...)
- `static boolean containsAll ​(@NonNull java.lang.Integer... ids)()` — Checks if your Bank contains all of the items with specified IDs
 Placeholders are ignored
- `static boolean containsAll ​(@NonNull java.lang.String... names)()` — Checks if your Bank contains all of the items with names specified
 Placeholders are ignored
- `static boolean containsAll ​(@NonNull java.util.Collection<?> collection)()` — Checks if your bank contains all of the items in the collection
- `static int count ​(int id)()` — Count of all the items that match the search.
- `static int count ​(int[] ids)()` — See count(Integer...)
- `static int count ​(@NonNull java.lang.Integer... ids)()` — Count of all the items that match the search.
- `static int count ​(@NonNull java.lang.String name)()` — Count of all the items that match the search.
- `static int count ​(@NonNull java.lang.String... names)()` — Count of all the items that match the search.
- `static int count ​(@NonNull BankTab tab)()` — Gets the Item count for the BankTab
- `static int count ​(@NonNull Filter < Item > filter)()` — Count of all the items that match the search.
- `static boolean deposit ​(int id)()` — 
- `static boolean deposit ​(int id,
       int amount)()` — 
- `static boolean deposit ​(@NonNull java.lang.String name)()` — 
- `static boolean deposit ​(@NonNull java.lang.String name,
       int amount)()` — 
- `static boolean deposit ​(@NonNull Filter < Item > filter)()` — 
- `static boolean deposit ​(@NonNull Filter < Item > filter,
       int amount)()` — Deposits the first item that matches the given Filter for the given amount
- `static boolean deposit ​(@NonNull Item item)()` — 
- `static boolean deposit ​(@NonNull Item item,
       int amount)()` — 
- `static boolean depositAll ​(int id)()` — 
- `static boolean depositAll ​(@NonNull java.lang.String name)()` — 
- `static boolean depositAll ​(@NonNull Filter < Item > filter)()` — 
- `static boolean depositAll ​(@NonNull Item item)()` — 
- `static boolean depositAllEquipment()` — Deposits all worn equipment with the deposit all equipment button.
- `static boolean depositAllExcept ​(int[] ids)()` — 
- `static boolean depositAllExcept ​(@NonNull java.lang.Integer... ids)()` — 
- `static boolean depositAllExcept ​(@NonNull java.lang.String... names)()` — 
- `static boolean depositAllExcept ​(@NonNull Filter < Item > filter)()` — Deposits all items that do not match the given Filter Will call depositAllItems() if your inventory does not contain any of the given filter (nothing to exclude)
- `static boolean depositAllItems()` — Deposits all items in your inventory with the deposit all button.
- `static boolean drag ​(int fromSlot,
    int toSlot)()` — Drags the item from one slot to another, either of which can be empty to simply move an item from one slot to the
 other
- `static int emptySlotCount()` — Number of slots that do not contain an item or placeholder
- `static @NonNull java.util.List< Item > except ​(@NonNull Filter < Item > filter)()` — Get all items which do not fit the given criteria.
- `static int fullSlotCount()` — Number of slots that contain non-null items
 Includes placeholders as a full slot
- `static @Nullable Item get ​(int id)()` — Gets the first item with the given id
- `static @Nullable Item get ​(int[] ids)()` — See get(Integer...)
- `static @Nullable Item get ​(@NonNull java.lang.Integer... ids)()` — Gets the first Item that matches one of the given ids
- `static @Nullable Item get ​(@NonNull java.lang.String name)()` — Get the item for specified name.
- `static @Nullable Item get ​(@NonNull java.lang.String... names)()` — Gets the first item that matches one of the given names
- `static @Nullable Item get ​( Filter < Item > filter)()` — Gets the first Item that matches the given Filter
- `static @NonNull java.util.List<@Nullable Item > getBankHistoryCache()` — Gets the bank item history cache.
- `static @Nullable WidgetChild getChild ​(int id)()` — Gets the WidgetChild of the Item with the given ID
- `static @Nullable WidgetChild getChild ​(@NonNull java.lang.String name)()` — Gets the WidgetChild of the Item with the given name
- `static @Nullable WidgetChild getChild ​(@NonNull Filter < Item > filter)()` — Gets the WidgetChild of the Item that matches the given Filter
- `static @Nullable WidgetChild getChild ​(@NonNull Item item)()` — Gets the WidgetChild of the Item based on the item's slot value
- `static @Nullable WidgetChild getChildForSlot ​(int slot)()` — Gets the WidgetChild for the given slot
- `static @Nullable Entity getClosestBank ​(@NonNull BankType type)()` — Gets the nearest bank interactable based on BankType
- `static @Nullable BankLocation getClosestBankLocation()` — Get the closest bank location.
- `static @Nullable BankLocation getClosestBankLocation ​(boolean includeTeleports)()` — Gets the nearest bank location
 see BankLocation.getNearest(Tile, boolean)
- `static @Nullable BankTab getCurrentBankTab()` — Gets the current BankTab
- `static int getCurrentTab()` — Gets the current tab that is open
- `static int getCustomWithdrawAmount()` — 
- `static @NonNull BankQuantitySelection getDefaultQuantity()` — Gets the currently selected default quantity for withdraw or deposit actions
- `static int getFirstEmptySlot()` — Gets the first empty slot in the bank.
- `static int getFirstFullSlot()` — Gets the next full slot in your bank
- `static int getIdForSlot ​(int slot)()` — Gets the ID of the Item in the slot.
- `static @Nullable Item getItemInSlot ​(int slot)()` — Gets item in specified slot.
- `static long getLastBankHistoryCacheTick()` — Returns the last game tick (using Client.getGameTick() ) of a cache update
- `static long getLastBankHistoryCacheTime()` — Returns the last timestamp (using System#currentTimeMillis) of a cache update
- `static java.lang.String getNameForSlot ​(int slot)()` — Gets the Name for the Item in the slot.
- `static @NonNull BankMode getRearrangeMode()` — Gets the current rearrange mode type;
- `static int getRow ​(@NonNull Item item)()` — Gets the row of the Item
- `static int getScrollHeight()` — Determines the current scroll position height of the bank's scroll container.
- `static int getSlot ​(int id)()` — Gets the slot for the item with specified ID.
- `static int getSlot ​(@NonNull java.lang.String name)()` — Gets the slot for the item with specified name.
- `static int getSlot ​(@NonNull Filter < Item > filter)()` — Gets the slot for the first item that matches the given filter
- `static int getTab ​(int slot)()` — 
- `static int getTab ​(@NonNull Item item)()` — Gets the tab for the Item
- `static @NonNull BankMode getWithdrawMode()` — Gets the current withdraw BankMode
- `static boolean isAlwaysOpenTab()` — 
- `static boolean isCached()` — Checks if the bank has been cached.
- `static boolean isEmpty()` — Checks if the bank is empty (including placeholders)
- `static boolean isFull()` — Determines if bank is full.
- `static boolean isLoaded()` — Checks to see if the Bank container has been loaded successfully at least once
 Check is done during all() call
- `static boolean isOpen()` — Checks if the bank is currently open or not.
- `static boolean isSlotEmpty ​(int slot)()` — Checks if the given slot contains an item
- `static boolean isSlotFull ​(int slot)()` — Checks if the slot has an Item in it
- `static boolean isSlotVisible ​(@NonNull Item item)()` — Determines if the given Item 's slot is visible
- `static boolean needToScroll ​(@NonNull Item item)()` — Determines if the bot needs to scroll to find the Item
- `static boolean needToScrollDown ​(@NonNull Item item)()` — Determines if it needs to scroll down for the Item to be visible
- `static boolean needToScrollUp ​(@NonNull Item item)()` — Determines if it needs to scroll up in order to see the given Item
- `static boolean onlyContains ​(int[] ids)()` — See onlyContains(Integer...)
- `static boolean onlyContains ​(@NonNull java.lang.Integer... ids)()` — Checks if your Bank only contains items with the specified IDs
- `static boolean onlyContains ​(@NonNull java.lang.String... names)()` — Checks if your Bank only contains items with specified names
- `static boolean onlyContains ​(@NonNull Filter < Item > f)()` — Checks if your Bank only contains items that match the Filter
- `static boolean open()` — Finds the nearest BankType and attempts to open it.
- `static boolean open ​(@Nullable BankLocation bank)()` — Opens a specific bank location, if you're not in the area it will call walk(Tile) and return false
 If given a null bank location, it will verify the nearest bank type's location (if we have it)
 If that verification fails, it will recalculate to find the nearest valid bank location.
- `static boolean openTab ​(int tab)()` — Opens the bank tab specified
- `static boolean openTab ​(@NonNull BankTab tab)()` — Opens the BankTab specified.
- `static boolean placeHoldersEnabled()` — Checks whether placeholders are currently enabled
- `static void resetCache()` — This will reset the bank history cache to it's initial state
- `static boolean scroll ​(int id)()` — Scrolls to the item with the given ID
 see scroll(int, BankScroll) with a random choice of scroll types
- `static boolean scroll ​(int id,
      @NonNull BankScroll type)()` — Scrolls to the item with the given ID using the BankScroll scroll type
- `static boolean scroll ​(@NonNull java.lang.String name)()` — Scrolls to the item with the given name
 see scroll(String, BankScroll) with a random BankScroll type
- `static boolean scroll ​(@NonNull java.lang.String name,
      @NonNull BankScroll type)()` — Scrolls to the item with the given name using the given BankScroll type
- `static boolean scroll ​(@NonNull Filter < Item > filter)()` — Scrolls to the item which matches the given filter.
- `static boolean scroll ​(@NonNull Filter < Item > filter,
      @NonNull BankScroll type)()` — Scrolls to the item which matches the given filter using the given BankScroll type
- `static @Nullable Item set ​(int index,
   @Nullable Item element)()` — Sets an Item to the given slot
 Used internally, shouldn't really be touched by API users
- `static void setAlwaysOpenTab ​(boolean alwaysOpenTab)()` — 
- `static boolean setDefaultQuantity ​(@NonNull BankQuantitySelection selection)()` — Sets the BankQuantitySelection for bank actions
- `static boolean setRearrangeMode ​(@NonNull BankMode mode)()` — Sets the Rearrange mode for the bank either BankMode.SWAP or BankMode.INSERT
- `static void setUseBankHistoryCache ​(boolean useCache)()` — Set whether our methods use the Bank cache if you call a method while not in the bank
- `static boolean setWithdrawMode ​(@NonNull BankMode mode)()` — Sets the withdraw mode, either BankMode.ITEM or BankMode.NOTE
- `static int size()` — Deprecated. see fullSlotCount()
- `static int slot ​(int id)()` — Deprecated. see getSlot(int)
- `static int slot ​(@NonNull java.lang.String name)()` — Deprecated. see getSlot(String)
- `static int slot ​(@NonNull Filter < Item > filter)()` — Deprecated. see getSlot(Filter)
- `static @Nullable java.awt.Rectangle slotBounds ​(int slot)()` — Gets the bounds of a slot
- `static @Nullable java.awt.Rectangle slotBounds ​(@NonNull Item item)()` — Calls slotBounds(int) with Item.getSlot() If Item is null returns null Rectangle
- `static boolean slotContains ​(int slot,
            int[] ids)()` — See slotContains(int, Integer...)
- `static boolean slotContains ​(int slot,
            @NonNull java.lang.Integer... ids)()` — Checks if the slot contains an item with an ID matching one of the given ids
- `static boolean slotContains ​(int slot,
            @NonNull java.lang.String... names)()` — Checks if the slot contains items that matches the given names.
- `static boolean slotContains ​(int slot,
            @NonNull Filter < Item > filter)()` — Checks if the slot contains an item that matches the filter.
- `static boolean slotContains ​(int slot,
            @NonNull Item t)()` — Checks if the slot contains given Item
- `static boolean slotNameContains ​(int slot,
                @NonNull java.lang.String sub)()` — Checks if the slot has an item whose name contains the given sub string
- `static int tabContainerWidgetId()` — Gets the ID of the WidgetChild for the tab container
- `static boolean togglePlaceholders ​(boolean enabled)()` — Toggles whether placeholders are enabled or not
- `static void updateCache()` — Used for updating the bank cache, generally reserved for internal use but can be called in a script during custom banking
 This will clear the bank cache and update it with all bank items
- `static void updateCache ​(@NonNull java.util.Collection< Item > items)()` — Clears the bank history cache and fills it with the given collection of items, only works if bank is open
- `static int widgetChildId()` — Gets the ID of the WidgetChild for the bank interface
- `static int widgetParentId()` — Gets the ID of the Widget for the bank
- `static boolean withdraw ​(int id)()` — Withdraws one of the given item id
- `static boolean withdraw ​(int id,
        int amount)()` — Withdraws an item for the id and amount given.
- `static boolean withdraw ​(@NonNull Filter < Item > filter)()` — Withdraws one item that matches the given Filter
- `static boolean withdraw ​(@NonNull Filter < Item > filter,
        int amount)()` — Withdraws an item that matches the given Filter for the given amount
 For withdraw All-but-one pass in value: -9411
- `static boolean withdraw ​(java.lang.String name)()` — Withdraws one of an item with the given name
- `static boolean withdraw ​(java.lang.String name,
        int amount)()` — Withdraws an item for the name and amount given.
- `static boolean withdrawAll ​(int id)()` — Withdraws all of an item for a given ID
- `static boolean withdrawAll ​(@NonNull Filter < Item > filter)()` — Withdraws all of an item that matches the given Filter
- `static boolean withdrawAll ​(java.lang.String name)()` — Withdraws all of an item for the given name
