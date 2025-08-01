# org.dreambot.api.methods.walking.web.node.impl.pathaware.SpiritTreeWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/pathaware/SpiritTreeWebNode.html)

This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.


## Methods

- ` boolean execute ​( AbstractWebNode next)()` — This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.
- `java.util.List< AbstractWebNode > getConnections()` — 
- `java.util.List< ConditionalLocation > getLocations()` — 
- `static java.util.List< SpiritTreeWebNode > getSpiritTreeNodes()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
