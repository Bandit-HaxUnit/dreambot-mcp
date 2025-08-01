# org.dreambot.api.methods.walking.web.node.impl.AgilityWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/AgilityWebNode.html)

Represents a agility node


## Methods

- ` boolean execute()` — This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.
- ` boolean forceNext()` — This is used to see if the walker should AbstractWebNode.execute() this node even if there's a web node further along
 the GlobalPath that it can reach.
- ` java.lang.String getAction()` — 
- ` int getLevel()` — 
- ` java.lang.String getObjectName()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` boolean isValid()` — Checks the validity of this web node to see if it should be considered at all during path finding
- ` void setAction ​(java.lang.String action)()` — 
- ` void setLevel ​(int level)()` — 
- ` void setObjectName ​(java.lang.String objectName)()` — 
