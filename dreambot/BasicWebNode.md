# org.dreambot.api.methods.walking.web.node.impl.BasicWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/BasicWebNode.html)

Basic web node, which stores connections and location.


## Methods

- ` boolean execute ​( AbstractWebNode next)()` — This is the same as AbstractWebNode.execute() except the web walker will pass the next web node in the
 path after this node.
- ` double getRandomizationFactor()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` Condition getValid()` — 
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` boolean isValid()` — Checks the validity of this web node to see if it should be considered at all during path finding
- ` void setRandomizationFactor ​(double randomizationFactor)()` — 
- ` void setValid ​( Condition valid)()` — 
