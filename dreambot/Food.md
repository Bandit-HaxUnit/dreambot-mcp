# org.dreambot.api.data.consumables.Food

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/data/consumables/Food.html)

Eats the given food using Inventory.interact(Filter, String) using getFilter() and either "Eat" or "Drink" as the action.


## Methods

- ` boolean eat()` — Eats the given food using Inventory.interact(Filter, String) using getFilter() and either "Eat" or "Drink" as the action.
- `static boolean eat ​(boolean overEat)()` — See eat(int, boolean) using Skill.HITPOINTS 's Skill.getLevel() as the minimum health
- `static boolean eat ​(int minHealth,
   boolean overEat)()` — Checks for the best Food and eats it based on the minHealth and overEat parameters.
- `static Food getBestOnHand ​(boolean overEat)()` — Gets the best Food in your Inventory based on if you pass in true/false for over eating.
- ` Condition getCondition()` — 
- `Filter < Item > getFilter()` — Gets a Filter to match a non-null, non-noted non-placeholder Item that matches the current Food
- ` Item getFromInventory()` — Gets an existing Item from your Inventory that matches getFilter()
- ` int getHeals()` — 
- ` java.lang.String[] getNames()` — 
- ` java.lang.String toString()` — Returns the proper name without _'s and proper casing.
- `static Food valueOf ​(java.lang.String name)()` — Returns the enum constant of this type with the specified name.
- `static Food [] values()` — Returns an array containing the constants of this enum type, in
the order they are declared.
