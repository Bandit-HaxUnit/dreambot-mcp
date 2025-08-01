# org.dreambot.api.methods.grandexchange.GrandExchange

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/grandexchange/GrandExchange.html)

Created by Nezz on 12/10/2014.

## Fields

- `static int ALL` — 
- `static int GUIDE_PRICE_AMOUNT` — 

## Methods

- `static boolean addBuyItem ​(java.lang.String itemName)()` — Adds an item to the buy offer
 Now checks if there's already an item selected, if it's the wrong item it will attempt to click the back button instead.
- `static boolean addBuyItem ​( Item item)()` — Adds an item to the buy offer
 Now checks if there's already an item selected, if it's the wrong item it will attempt to click the back button instead.
- `static boolean addSellItem ​(java.lang.String itemName)()` — Adds an item to the sell offer
- `static boolean addSellItem ​( Item item)()` — Adds an item to the sell offer
- `static boolean buyItem ​(int itemId,
       int amount,
       int price)()` — Puts in a buy order in the Grand Exchange
- `static boolean buyItem ​(java.lang.String itemName,
       int amount,
       int price)()` — Puts in a buy order in the Grand Exchange
- `static boolean cancelAll()` — Cancels all available offers
 If inside an offer, will cancel inside the offer, otherwise it will cancel from main screen
- `static boolean cancelOffer ​(int slot)()` — Aborts the current offer in the slot specified in the Grand Exchange
 Works with buy/sell open or from main ge screen
- `static boolean close()` — Closes the GrandExchange screen
 If close interface with ESC is enabled, will use esc key to close interface
- `static boolean collect()` — Presses the collect button on the main interface, collects to inventory
- `static boolean collectToBank()` — Uses the collect button to collect everything directly to the bank
- `static boolean confirm()` — Confirms the offer in the Grand Exchange
- `static boolean contains ​(int[] ids)()` — see contains(Integer...)
- `static boolean contains ​(java.lang.Integer... ids)()` — Checks if your collection contains one item which meets one of the specified ids.
- `static boolean contains ​(java.lang.String... names)()` — Checks if your collection contains one item which meets one of the specified names.
- `static boolean contains ​( Filter < Item > filter)()` — Checks if your collection contains one item which meets the specified filter.
- `static WidgetChild getCloseButton()` — 
- `static int getCurrentAmount()` — Gets the current quantity set based on the player setting for current amount
- `static Item getCurrentChosenItem()` — Gets the Item based on the ID returned from getCurrentChosenItemId()
- `static int getCurrentChosenItemId()` — Gets the current chosen Item Id from the Set Up Buy/Sell Offer menu in the GE
- `static int getCurrentChosenItemID()` — Deprecated. see getCurrentChosenItemId()
- `static int getCurrentPrice()` — Gets the currently set price of the offer based on the player settings
- `static WidgetChild getDecreasePriceFivePercentButton()` — Gets the -5% price WidgetChild in the offer screen
- `static WidgetChild getDecreasePriceXPercentButton()` — Gets the -X% price WidgetChild in the offer screen
- `static WidgetChild getEnterAllButton()` — Gets the Enter All button in the offer screen
- `static WidgetChild getEnterPriceButton()` — Gets the Enter Price WidgetChild in the offer screen
- `static WidgetChild getEnterQuantityButton()` — Gets the WidgetChild of the "Enter Quantity" button
- `static int getFirstOpenSlot()` — Gets the number of the first open slot
- `static WidgetChild getGuidePriceButton()` — Gets the Guide Price WidgetChild in the offer screen
- `static WidgetChild getIncreasePriceFivePercentButton()` — Gets the +5% price WidgetChild in the offer screen
- `static WidgetChild getIncreasePriceXPercentButton()` — Gets the +X% price WidgetChild in the offer screen
- `static GrandExchangeItem getItem ​(int[] ids)()` — See getItem(Integer...)
- `static GrandExchangeItem getItem ​(java.lang.Integer... ids)()` — Gets a GrandExchangeItem that matches one of the given ID's
- `static GrandExchangeItem getItem ​(java.lang.String... names)()` — Gets a GrandExchangeItem that matches one of the given names
- `static GrandExchangeItem getItem ​( Filter < Item > filter)()` — Gets a GrandExchangeItem that matches one of the given filter
- `static WidgetChild getItemChildInSearch ​(java.lang.String itemName)()` — Gets the widget child of the item you searched for
- `static WidgetChild getItemChildInSearch ​(java.lang.String name,
                    int id)()` — Gets the WidgetChild of the item you searched for
- `static GrandExchangeItem [] getItems()` — Gets an array of the GrandExchangeItems
- `static Item getLastChosenItem()` — Gets the last chosen buy Item based on the ID returned from getLastChosenItemId()
- `static int getLastChosenItemId()` — Gets the Item ID of the last chosen buy item
- `static int getLastChosenItemID()` — Deprecated. see getLastChosenItemId()
- `static WidgetChild getOfferFirstItemWidget()` — Gets the WidgetChild of the first item slot of the open offer
- `static WidgetChild getOfferSecondItemWidget()` — Gets the WidgetChild of the second item slot of the open offer
- `static java.lang.String getOfferText()` — Returns the text in the offer screen for whether it says Buy offer or Sell offer
- `static int getOpenSlot()` — Returns the index of the open slot / offer
- `static int getOpenSlots()` — Gets the number of slots that do not have an item and are enabled
- `static java.lang.String getSearchedItem()` — Gets the currently typed item in the search bar of the GE
 If no item is typed, widget is not visible, or buy screen is not open it will return "" NOT NULL
- `static int getUsedSlots()` — Gets the number of slots that contain an item
 See slotContainsItem(int)
- `static boolean goBack()` — Clicks the back button in the offer screen
- `static boolean isBuyOpen()` — Checks if the buying screen of the Grand Exchange is open.
- `static boolean isGeneralOpen()` — Checks if the general Grand Exchange is open
- `static boolean isOpen()` — Returns if the Grand Exchange is open or not
- `static boolean isReadyToCollect()` — Checks if any slot is done selling/buying and is ready to collect
- `static boolean isReadyToCollect ​(int slot)()` — Checks if the slot is done selling/buying and is ready to collect.
- `static boolean isSearchOpen()` — Checks to see if the search item name widget is visible
- `static boolean isSellOpen()` — Checks if the selling screen of the Grand Exchange is open
- `static boolean isSlotEnabled ​(int slot)()` — Checks if the specified slot is enabled.
- `static boolean itemVisible ​( WidgetChild item)()` — Checks to see if the searched item widget is visible in the item container under the search item text
- `static boolean open()` — Opens nearest Grand Exchange booth
- `static boolean open ​(java.lang.String action)()` — Opens the nearest Grand Exchange booth using the specified action.
- `static boolean openBuyScreen ​(int slot)()` — Opens the buy screen in the Grand Exchange of the specified slot.
- `static boolean openSellScreen ​(int slot)()` — Opens the sell screen in the Grand Exchange of the specified slot.
- `static boolean openSlotInterface ​(int slot)()` — Opens the general slot interface when a slot has an item in it
- `static boolean readyToEnterAmount()` — Checks to see if the Dialogue can enter input with text "How many do you wish to"
 see Dialogues.canEnterInput(String) "How many do you wish to"
- `static boolean readyToEnterPrice()` — Checks to see if the Dialogue can enter input with text "Set a price for each item:"
 see Dialogues.canEnterInput(String) "Set a price for each item:"
- `static boolean scrollToItem ​( WidgetChild item)()` — Scrolls to the provided widget in the item search container
- `static boolean searchItem ​(java.lang.String itemName)()` — Searches for an item in the buy screen
- `static boolean sellItem ​(int itemId,
        int amount,
        int price)()` — Puts an item up for sale in the Grand Exchange
- `static boolean sellItem ​(java.lang.String itemName,
        int amount,
        int price)()` — Puts an item up for sale in the Grand Exchange
- `static boolean setPrice ​(int amount)()` — Sets the price of the current buy/sell offer.
- `static boolean setQuantity ​(int amount)()` — Sets the quantity of a buy/sell offer
- `static boolean slotContainsItem ​(int slot)()` — Checks if there's an item in the slot specified
