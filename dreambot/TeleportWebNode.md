# org.dreambot.api.methods.walking.web.node.impl.teleports.TeleportWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/teleports/TeleportWebNode.html)

Creates and automatically adds connections to the resulting TeleportWebNode


## Methods

- ` boolean execute()` — This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.
- ` boolean forceNext()` — This is used to see if the walker should AbstractWebNode.execute() this node even if there's a web node further along
 the GlobalPath that it can reach.
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` Teleport getTeleport()` — 
- `static java.util.List< TeleportWebNode > getTeleportNodes()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- `static void setDefaultWeight ​(int defaultWeight)()` — 
- ` java.lang.String toString()` — 
