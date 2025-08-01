# org.dreambot.api.methods.walking.pathfinding.impl.web.WebPathResponse

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/web/WebPathResponse.html)

Checks if you have all RequiredItem s for this path response, boolean to determine if bank cache can be used for this check.


## Methods

- `static WebPathResponse.WebPathResponseBuilder builder()` — 
- `java.util.List< Teleport > getAllTeleports()` — 
- `java.util.List< TeleportWebNode > getCustomTeleportNodes()` — 
- `java.util.List< RequiredItem > getEntranceItems()` — 
- `java.util.List< ItemTeleport > getItemTeleports()` — 
- `java.util.List< MagicTeleport > getMagicTeleports()` — 
- `java.util.List< AbstractWebNode > getNodes()` — 
- ` WebPathQuery getQuery()` — 
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` boolean haveAllRequiredItems ​(boolean withBank)()` — Checks if you have all RequiredItem s for this path response, boolean to determine if bank cache can be used for this check.
- ` void setQuery ​( WebPathQuery query)()` — 
