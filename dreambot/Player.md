# org.dreambot.api.wrappers.interactive.Player

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/Player.html)

Note: This shouldn't be used by API users, it's an internal constructor.


## Methods

- ` boolean exists()` — Determines where or not this object exists in game.
- ` java.lang.String[] getActions()` — Gets the actions available for a player.
- ` int[] getAppearance()` — 
- ` int[] getBodyColors()` — 
- ` java.awt.Rectangle getBoundingBox()` — Gets the bounding box for the entity's model
- ` PlayerComposite getComposite()` — 
- `java.util.List< Item > getEquipment()` — Gets a list of Items that the player is wearing based on PlayerComposite.getAppearance() and adjusting the value to translate from appearance to item.
- ` int getId()` — Gets ID number of the given object.
- ` int getIndex()` — Gets the index of this Character.
- ` int getLevel()` — Gets the Character's combat level.
- ` java.lang.String getName()` — Gets the name of the entity
- ` NameComposite getNameComposite()` — Deprecated. internal use, use getName
- ` int getOverheadIcon()` — 
- ` int getSkullIcon()` — 
- ` int getTeam()` — 
- ` boolean hasAction ​(java.lang.String... actions)()` — Determines if player contains at least one of the
 following actions.
- ` java.lang.String hashed()` — 
- ` java.lang.String hashed ​(java.lang.String prepend,
      java.lang.String append)()` — 
- ` boolean isHidden()` — Deprecated. not used
- ` boolean isSkulled()` — 
- ` void setIndex ​(int index)()` — 
- ` java.lang.String toString()` — 
