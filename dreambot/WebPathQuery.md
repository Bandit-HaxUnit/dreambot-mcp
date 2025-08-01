# org.dreambot.api.methods.walking.pathfinding.impl.web.WebPathQuery

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/web/WebPathQuery.html)

Web Path Query to calculate a possible web path from a tile to a tile with the option of including the bank cache for required items.


## Methods

- `static WebPathQuery.WebPathQueryBuilder builder()` — 
- ` WebPathResponse calculate()` — Calculates and returns a WebPathResponse Sets the calculated response to the field calculated
- ` boolean canUseBankCache()` — 
- ` WebPathResponse getCalculated()` — 
- ` Tile getFrom()` — 
- `GlobalPath < AbstractWebNode > getGlobalPath()` — Returns a GlobalPath that contains all of the web nodes from the calculated response.
- ` Tile getTo()` — 
- `java.util.List< Item > getWithItems()` — 
- ` boolean hasRequiredItems()` — Checks to see if you have all required items for the calculated WebPathResponse
- ` boolean isUseBankCache()` — 
- ` void setCalculated ​( WebPathResponse calculated)()` — 
- ` void setFrom ​( Tile from)()` — 
- ` void setTo ​( Tile to)()` — 
- ` void setUseBankCache ​(boolean useBankCache)()` — 
- ` void setWithItems ​(java.util.List< Item > withItems)()` — 
