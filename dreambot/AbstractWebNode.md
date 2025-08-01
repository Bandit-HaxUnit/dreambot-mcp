# org.dreambot.api.methods.walking.web.node.AbstractWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/AbstractWebNode.html)

This is the base class of all web nodes in our WebFinder A few important methods: execute() is the method called by the walker to handle this web node, and should return true if it
     handled the node successfully. hasRequirements() is used by the WebFinder to determine if the current player can use this node. isValid() is used by the WebFinder to determine if this web node can be used in a path. forceNext() is checked by the walker to find which node it should execute next. If this returns true
     then the walker will execute this node next even if it thinks it can reach the web node after.


## Methods

- ` void addConnections ​( AbstractWebNode ... connections)()` — Deprecated. see addOutgoingConnections(AbstractWebNode...)
- ` void addDualConnections ​( AbstractWebNode ... nodes)()` — Adds a two-way connection between this node and each of the given nodes.
- ` void addIncomingConnections ​( AbstractWebNode ... connections)()` — Adds incoming connections from the given nodes to this node
 Does NOT connect this node to the given list of nodes.
- ` void addOutgoingConnections ​( AbstractWebNode ... connections)()` — Adds outgoing connections from this node to the given list of nodes.
- ` void clear()` — 
- ` double distance ​( Tile tile)()` — Distance (as the crow flies) away from the given tile.
- ` boolean equals ​(java.lang.Object obj)()` — 
- ` boolean execute()` — This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.
- ` boolean forceNext()` — This is used to see if the walker should execute() this node even if there's a web node further along
 the GlobalPath that it can reach.
- `java.util.List< AbstractWebNode > getConnections()` — 
- ` int getGridX()` — Gets grid (local) X coordinate of the given object.
- ` int getGridY()` — Gets grid (local) Y coordinate of the given object.
- ` int getIndex()` — 
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` Tile getTile()` — Gets tile of the object.
- ` TileReference getTileReference()` — Gets tile reference of the given object.
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` int getWeight()` — Returns the extra weight added to the cost of this web node during path finding
- ` int getX()` — Gets X coordinate of the given object.
- ` int getY()` — Gets Y coordinate of the given object.
- ` int getZ()` — Gets Z coordinate of the given object.
- ` int hashCode()` — 
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` void initializeConnections ​(java.util.List< AbstractWebNode > connections)()` — Initializes the web node connections.
- ` boolean isValid()` — Checks the validity of this web node to see if it should be considered at all during path finding
- ` void removeConnections ​( AbstractWebNode ... connections)()` — Removes the given nodes from this node's connections.
- ` void removeDualConnections ​( AbstractWebNode ... connections)()` — Removes the given nodes from this node's connections and removes this node from the given nodes' connections
 TWO WAY REMOVAL
- ` void setConnections ​(java.util.List< AbstractWebNode > connections)()` — Deprecated.
- ` void setWeight ​(int weight)()` — Sets the extra weight added to the cost of this web node during path finding
- ` java.lang.String toString()` — 
- ` double walkingDistance ​( Tile tile)()` — Walking distance based on pathfinding to the given tile.
