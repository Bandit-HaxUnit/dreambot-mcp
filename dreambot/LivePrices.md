# org.dreambot.api.methods.grandexchange.LivePrices

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/grandexchange/LivePrices.html)

This class can be used for getting a current Grand Exchange price of items It uses the wiki's public API proxied through our servers to reduce strain on their servers Results may be as outdated as 20 minutes, which shouldn't matter too much for most applications


## Methods

- `static int get ​(int id)()` — This gets the average current price of an item by id
- `static int get ​(java.lang.String itemName)()` — This gets the average current price of an item by name
 Note: You must have logged into the game as this method uses the cache to find item names
- `static int get ​( Item item)()` — This gets the average current price of an item
- `static int getHigh ​(int id)()` — This gets the current high end price of an item by id
- `static int getHigh ​(java.lang.String itemName)()` — This gets the current high end price of an item by name
 Note: You must have logged into the game as this method uses the cache to find item names
- `static int getHigh ​( Item item)()` — This gets the current high end price of an item
- `static int getLow ​(int id)()` — This gets the current low end price of an item by id
- `static int getLow ​(java.lang.String itemName)()` — This gets the current low end price of an item by name
 Note: You must have logged into the game as this method uses the cache to find item names
- `static int getLow ​( Item item)()` — This gets the current low end price of an item
