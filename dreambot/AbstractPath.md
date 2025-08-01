# org.dreambot.api.methods.walking.path.AbstractPath

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/walking/path/AbstractPath.html)

Created with IntelliJ IDEA.


## Methods

- ` boolean add ​( E e)()` — 
- ` boolean addAll ​( E ... e)()` — 
- ` boolean addAll ​(java.util.Collection<? extends E > c)()` — 
- ` void addToFront ​( E e)()` — 
- ` void clear()` — 
- ` PathDirection direction()` — Gets the PathDirection
- ` E first()` — 
- ` E get ​(int index)()` — 
- ` PathObstacle getObstacleForTile ​( E tile)()` — Gets a PathObstacle for a given tile
- ` int indexOf ​(java.lang.Object o)()` — 
- ` boolean isObstacleTile ​( E tile)()` — Checks if the tile has an obstacle on it
- `java.util.Iterator< E > iterator()` — 
- ` E last()` — 
- `java.util.ListIterator< E > listIterator()` — 
- `abstract E next()` — Gets the next node in the path
- `java.util.Map< E ,​ PathObstacle > obstacles()` — Gets a Map of the obstacles for the path
- `java.util.List< E > path()` — Gets the path
- ` boolean remove ​(java.lang.Object o)()` — 
- ` void reverse()` — Reverses the path
- ` void setDirection ​( PathDirection direction)()` — Sets the PathDirection
- ` int size()` — 
- `abstract boolean walk()` — Walks the next point in the path
