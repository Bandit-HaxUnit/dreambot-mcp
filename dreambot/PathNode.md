# org.dreambot.api.methods.walking.pathfinding.impl.node.PathNode

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/pathfinding/impl/node/PathNode.html)

A path node in the current region.


## Methods

- ` float getCost()` — Gets the movement cost of this node.
- ` int getDepth()` — Gets the depth of search used for this node.
- ` float getHeuristic()` — Deprecated.
- ` GameObject getObject()` — 
- ` PathNode getOwner()` — Gets owner of this node.
- ` int getX()` — Gets the X coordinate for this node.
- ` int getY()` — Gets the Y coordinate for this node.
- ` int getZ()` — 
- ` void setCost ​(float cost)()` — Sets the movement cost of this node.
- ` void setDepth ​(int depth)()` — Sets the depth of search used for this node.
- ` void setHeuristic ​(float heuristic)()` — Deprecated.
- ` int setOwner ​( PathNode owner)()` — Set the owner of this node.
- ` void setX ​(int x)()` — Sets the X coordinate for this node.
- ` void setY ​(int y)()` — Sets the Y coordinate for this node.
- ` void setZ ​(int z)()` — 
- ` java.lang.String toString()` — 
- ` Tile toTile()` — Creates a global tile from current client global coordinates from node coordinates
- ` Tile toTile ​(int baseX,
      int baseY)()` — Creates a global tile from node coordinates.
