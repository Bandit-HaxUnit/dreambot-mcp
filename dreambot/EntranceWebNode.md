# org.dreambot.api.methods.walking.web.node.impl.EntranceWebNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/web/node/impl/EntranceWebNode.html)

Web node that uses an object to go somewhere on a different plane or far away
 Default weight of 25


## Methods

- ` boolean execute()` — This is called by the walker to handle the actual walking, entity handling, or whatever else needed to get past
 this node.
- ` boolean execute ​( AbstractWebNode nextNode)()` — 
- ` boolean forceNext()` — This is used to see if the walker should AbstractWebNode.execute() this node even if there's a web node further along
 the GlobalPath that it can reach.
- ` java.lang.String getAction()` — 
- ` java.lang.String[] getActions()` — 
- ` Condition getCondition()` — 
- ` java.lang.String getEntityName()` — 
- ` Tile getForcedObjTile()` — 
- `java.util.List< RequiredItem > getRequiredItems()` — 
- ` WebNodeType getType()` — Returns the WebNodeType of this node, used during path finding to ensure they're not disabled by the script
- ` boolean hasRequirements()` — This is used to determine during path finding if the current player can use this node
- ` boolean isUseSleeps()` — 
- ` boolean isValid()` — Checks the validity of this web node to see if it should be considered at all during path finding
- ` void setAction ​(java.lang.String action)()` — 
- ` void setActions ​(java.lang.String[] actions)()` — 
- ` void setCondition ​( Condition condition)()` — 
- ` void setEntityName ​(java.lang.String entityName)()` — 
- ` void setForcedObjTile ​( Tile forcedObjTile)()` — 
- ` void setUseSleeps ​(boolean useSleeps)()` — 
- ` java.lang.String toString()` — 
