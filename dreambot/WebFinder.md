# org.dreambot.api.methods.walking.pathfinding.impl.web.WebFinder

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/web/WebFinder.html)

Web pathfinding class, generally shouldn't need to be accessed directly


## Methods

- ` void addBlacklistedNode ​(@NonNull AbstractWebNode node)()` — 
- ` void addCustomWebPath ​(@NonNull CustomWebPath customWebPath)()` — 
- ` boolean addNode ​(@NonNull Tile newNodeTarget)()` — Creates and adds a new BasicWebNode at the provided tile and connects it to the nearest web node in our web
- ` void addWebNode ​(@NonNull AbstractWebNode node)()` — This adds a custom web node to our standard web nodes without adding any connections automatically
- ` void addWebNodes ​(@NonNull AbstractWebNode ... nodes)()` — This just calls addWebNode for each web node passed in
- `@Nullable GlobalPath < AbstractWebNode > calculate ​(@Nullable AbstractWebNode start,
         @NonNull AbstractWebNode destination)()` — 
- `@Nullable GlobalPath < AbstractWebNode > calculate ​(@Nullable AbstractWebNode start,
         @NonNull AbstractWebNode destination,
         int maxDepth)()` — Calculates a web path with a given start node, destination node, and a maximum depth
- `GlobalPath < AbstractWebNode > calculate ​( Tile start, Tile destination)()` — 
- `GlobalPath < AbstractWebNode > calculate ​( WebPathQuery query)()` — 
- ` boolean canEquipTeleports()` — 
- ` boolean canUseEquipmentTeleports()` — 
- ` boolean canUseInventoryTeleports()` — 
- ` void clearBlacklist()` — 
- ` void clearCustomNodes()` — 
- `@Nullable AbstractWebNode createAndAddNode ​(@NonNull Tile newNodeTarget)()` — Creates and adds a new BasicWebNode at the provided tile and connects it to the nearest web node in our web
- ` void disableEquipmentTeleports()` — 
- ` void disableEquippingTeleports()` — 
- ` void disableInventoryTeleports()` — 
- ` void disableTeleport ​(@NonNull Teleport teleport)()` — Disables a teleport from being used in the pathfinder
- ` void disableWebNodeType ​(@NonNull WebNodeType type)()` — Disables a type of web nodes from being used in the pathfinder
- ` void enableEquipmentTeleports()` — 
- ` void enableEquippingTeleports()` — 
- ` void enableInventoryTeleports()` — 
- ` void enableTeleport ​(@NonNull Teleport teleport)()` — Re-enables a previously disabled teleport to be used in the pathfinder
- ` void enableWebNodeType ​(@NonNull WebNodeType type)()` — Re-enables a previously disabled type of web nodes to be used in the pathfinder
- `@Nullable AbstractWebNode get ​(int index)()` — Returns the web node with the given index
- `@NonNull java.util.List< AbstractWebNode > getAll()` — 
- ` WebPathQuery getCurrentPathQuery()` — 
- ` int getId ​(@NonNull AbstractWebNode abstractWebNode)()` — 
- `@Nullable GlobalPath < AbstractWebNode > getLastCalculatedPath()` — Deprecated.
- `@Nullable AbstractWebNode getNearest ​(@NonNull Tile target,
          int threshold)()` — Gets the closest BasicWebNode to the given tile within the threshold
- `@Nullable AbstractWebNode getNearest ​(@NonNull AbstractWebNode target)()` — Gets the closest BasicWebNode to the given AbstractWebNode that's within five tiles of the given
 node
- `@Nullable AbstractWebNode getNearest ​(@NonNull AbstractWebNode target,
          int threshold)()` — Gets the closest BasicWebNode to the given AbstractWebNode within the threshold
- `@Nullable AbstractWebNode getNearestGlobal ​(@NonNull Tile target,
                int threshold)()` — 
- `@NonNull java.util.ArrayList< AbstractWebNode > getNodesWithin ​(int distance,
              @NonNull Tile tile)()` — Returns a list of all AbstractWebNode 's within the given distance on any plane
- ` double getPathRandomization()` — 
- `static WebFinder getWebFinder()` — 
- `static @NonNull java.lang.String getWebNodeVersion()` — 
- `static boolean isLoaded()` — Checks if the base web nodes have been loaded into the client
- `static boolean isWebNodeDebugEnabled()` — 
- ` boolean isWebNodeTypeEnabled ​(@NonNull WebNodeType type)()` — 
- `static boolean isWebNodeVersionAtLeast ​(@NonNull java.lang.String version)()` — 
- `static void loadWebNodes()` — 
- ` void removeNode ​(int idx)()` — 
- ` void removeNode ​(@NonNull AbstractWebNode node)()` — 
- ` void resetWebNodes()` — 
- ` void setCurrentPathQuery ​( WebPathQuery currentPathQuery)()` — 
- ` void setPathRandomization ​(double randomization)()` — Sets the randomization factor used when web pathfinding.
- `static void setWebNodeVersion ​(@NonNull java.lang.String version)()` — This can be used to load web nodes from a prior version, allowing you to ensure any future node updates don't
 affect your custom web nodes.
- `static void toggleWebNodeDebug ​(boolean enable)()` — 
