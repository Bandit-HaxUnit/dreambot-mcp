# org.dreambot.api.methods.trade.Trade

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/trade/Trade.html)

Accepts the trade based on which screen is currently open


## Methods

- `static boolean acceptTrade()` — Accepts the trade based on which screen is currently open
- `static boolean acceptTrade ​(int tradeScreen)()` — Accepts trade based on which screen you're in
- `static boolean addItem ​(int itemId,
       int amount)()` — Adds an item from your inventory to trade screen.
- `static boolean addItem ​(@NonNull java.lang.String itemName,
       int amount)()` — Adds an item from your inventory to trade screen.
- `static boolean addItem ​(@NonNull Item i,
       int amount)()` — Adds an item from your inventory to trade screen.
- `static boolean canAccept()` — Checks if the Accept button is available to click
- `static boolean close()` — Closes screen based on which screen is currently open
- `static boolean close ​(int tradeScreen)()` — Closes trade screen depending on which screen you input
- `static boolean contains ​(boolean myScreen,
        int @NonNull ... itemIds)()` — Checks if your or their trade screen contains all the specified item IDs
- `static boolean contains ​(boolean myScreen,
        int amount,
        int itemId)()` — Checks if your or their trade screen contains at least specified amount of specified item ID.
- `static boolean contains ​(boolean myScreen,
        int amount,
        @NonNull java.lang.String itemName)()` — Checks if your or their trade screen contains at least specified amount of specified item name.
- `static boolean contains ​(boolean myScreen,
        @NonNull java.lang.String... itemNames)()` — Checks if your or their trade screen contains all items specified
- `static boolean declineTrade()` — Declines the trade based on which screen is currently open
- `static boolean declineTrade ​(int tradeScreen)()` — Declines trade for screen specified
- `static @Nullable java.lang.String getFirstTitle()` — Gets the Title of the first trade screen - contains Trading With name
- `static @Nullable Item getItem ​(boolean myScreen,
       int itemId)()` — Returns the item from the specified screen with specified ID
- `static @Nullable Item getItem ​(boolean myScreen,
       @NonNull java.lang.String itemName)()` — Returns item specified from the screen with name specified.
- `static @NonNull Item @Nullable [] getItems ​(boolean mine)()` — Returns an array of items from the trade screen
- `static @NonNull Item @Nullable [] getMyItems()` — Gets the items in your trade screen
- `static @NonNull Item @Nullable [] getTheirItems()` — Gets the items in the other player's trade screen
- `static java.lang.String getTradingWith()` — Gets the name of the player you're trading with.
- `static int getValue ​(boolean myOffer)()` — Returns the value of the trade offer
- `static boolean hasAcceptedTrade ​(@NonNull TradeUser tradeUser)()` — Checks if the user specified has accepted the trade
- `static boolean isOpen()` — Checks if trade is open at all
- `static boolean isOpen ​(int tradeScreen)()` — Checks if specified trade screen is open
- `static boolean removeItem ​(int itemId,
          int amount)()` — Removes an item from the trade screen.
- `static boolean removeItem ​(@NonNull java.lang.String itemName,
          int amount)()` — Removes an item from the trade screen.
- `static boolean removeItem ​(@NonNull Item i,
          int amount)()` — Removes an item from the trade screen.
- `static @Nullable java.awt.Rectangle slotBounds ​(int slot)()` — 
- `static boolean tradeWithPlayer ​(@NonNull java.lang.String playerName)()` — Trades with player specified
- `static boolean tradeWithPlayer ​(@NonNull Player player)()` — Trades with player specified
- `static boolean verifyTrade ​(boolean myScreen,
           @NonNull Item [] expected)()` — Simply checks the given array of Items against the array of items in the screen - must be on the second trade screen
