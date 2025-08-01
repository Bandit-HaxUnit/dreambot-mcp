# org.dreambot.api.methods.walking.web.node.CustomWebPath

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/CustomWebPath.html)

CustomWebPath is a helper class that makes creating and attaching custom web nodes to our standard web nodes easier

## Fields

- ` int endNode` — 
- ` int startNode` — 

## Methods

- ` void addNode ​( Tile tile)()` — see addNode(Tile, boolean) with default of True
- ` void addNode ​( Tile tile,
       boolean twoWay)()` — Creates a BasicWebNode and adds it to this custom web path using addNode(AbstractWebNode, boolean)
- ` void addNode ​( AbstractWebNode node)()` — Adds a web node to this custom path using addNode(AbstractWebNode, boolean) with a default of True
- ` void addNode ​( AbstractWebNode node,
       boolean twoWay)()` — Adds a web node to the end of this path's list.
- ` void addNodes ​( Tile ... tiles)()` — Adds each Tile using addNode(Tile, boolean) with a default of True
- ` void addNodes ​( AbstractWebNode ... nodes)()` — Adds each node using addNode(AbstractWebNode, boolean) with a default of True
- ` void attachToWeb()` — Attaches this custom web path into the global web
- ` boolean attachToWeb ​(boolean attachStart,
           boolean attachEnd)()` — Attaches this custom web path into the global web
 Will automatically call connectStartToClosestNode() and connectEndToClosestNode() based on the parameters passed
- ` boolean connectEndToClosestNode()` — This will connect the end of this path to the nearest BasicWebNode when attachToWeb() or WebFinder.addCustomWebPath(CustomWebPath) is called
- ` boolean connectStartToClosestNode()` — This will connect the start of this path to the nearest BasicWebNode when attachToWeb() or WebFinder.addCustomWebPath(CustomWebPath) is called for this path
 This will NOT cadd this path to the full global web.
- ` void connectToEnd ​(int nodeIndex)()` — This will connect the end of this path to the provided node index when attachToWeb() or WebFinder.addCustomWebPath(CustomWebPath) is called for this path
 This will NOT connect this path to the full global web
- ` void connectToStart ​(int nodeIndex)()` — This will connect the start of this path to the provided node index when attachToWeb() or WebFinder.addCustomWebPath(CustomWebPath) is called for this path
 This will NOT add this path to the full global web.
- ` AbstractWebNode getEnd()` — 
- `java.util.ArrayList< AbstractWebNode > getNodes()` — 
- ` AbstractWebNode getStart()` — 
