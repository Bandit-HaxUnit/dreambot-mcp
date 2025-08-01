# org.dreambot.api.methods.walking.web.node.impl.pathaware.MagicCarpetWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/pathaware/MagicCarpetWebNode.html)

This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.


## Methods

- ` boolean equals ​(java.lang.Object o)()` — 
- ` boolean execute ​( AbstractWebNode destinationNode)()` — This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.
- ` org.dreambot.api.methods.walking.web.node.impl.pathaware.MagicCarpetWebNode.MagicCarpetLocation getLocation()` — 
- `static java.util.List< MagicCarpetWebNode > getMagicCarpetNodes()` — 
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` java.lang.String toString()` — 
