# org.dreambot.api.methods.walking.web.node.impl.pathaware.ShipWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/pathaware/ShipWebNode.html)

This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.


## Methods

- ` boolean equals ​(java.lang.Object o)()` — 
- ` boolean execute()` — This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.
- `java.util.List< RequiredItem > getRequiredItems()` — 
- `static java.util.List< ShipWebNode > getShipNodes()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` java.lang.String toString()` — 
