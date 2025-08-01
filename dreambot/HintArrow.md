# org.dreambot.api.methods.hint.HintArrow

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/hint/HintArrow.html)

Gets the height of the hint arrow
 Gamepack usage is height*2 when grabbing field, so this field automatically adjusts to *2
 If you want the true base value, divide this value by 2


## Methods

- `static boolean exists()` — 
- `static int getHeight()` — Gets the height of the hint arrow
 Gamepack usage is height*2 when grabbing field, so this field automatically adjusts to *2
 If you want the true base value, divide this value by 2
- `static int getNpcIndex()` — 
- `static int getPlayerIndex()` — 
- `static Character getPointed()` — 
- `static Tile getTile()` — If there is a character being pointed at, it will return the Character's Tile
 Otherwise if the type of hint is a Tile, it will return the arrow's Tile from x/y + your player's Z
 Otherwise it will return null
- `static HintArrowType getType()` — 
- `static int getTypeValue()` — 
- `static int getX()` — 
- `static int getY()` — 
- ` java.lang.String toString()` — 
