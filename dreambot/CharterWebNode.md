# org.dreambot.api.methods.walking.web.node.impl.pathaware.CharterWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/pathaware/CharterWebNode.html)

This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.


## Methods

- ` boolean execute ​( AbstractWebNode next)()` — This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.
- `static java.util.List< CharterWebNode > getCharterNodes()` — 
- `java.util.List< AbstractWebNode > getConnections()` — 
- `java.util.List< ConditionalLocation > getLocations()` — 
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
