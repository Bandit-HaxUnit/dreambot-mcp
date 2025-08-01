# org.dreambot.api.methods.input.MouseKeys

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/input/MouseKeys.html)

Created by Chris on 1/25/2015.


## Methods

- `static boolean clickAndSkipItem()` — Clicks 5, sleeps, pushes 8 then 2 twice
- `static boolean dropAllItems()` — 
- `static boolean dropAllItemsExcept ​(int[] excludedItems)()` — 
- `static boolean dropAllItemsExceptInSlots ​(int[] excludedItems,
                         int[] slots)()` — 
- `static boolean dropAllItemsInSlots ​(int[] slots)()` — 
- `static boolean dropAllSpecificItems ​(int[] items)()` — 
- `static boolean dropAllSpecificItemsInSlots ​(int[] items,
                           int[] slots)()` — 
- `static boolean dropColumn ​(int column, Filter < Item > dropFilter)()` — Drops all the items in a given column that match the given filter
- `static boolean dropItem ​( Item item, Filter < Item > dropFilter)()` — Checks the item against the given filter, if the item is null or dropFilter doesn't match, it skips it otherwise calls mouseKeyCombo
- `static boolean dropItems ​( Filter < Item > dropFilter)()` — Drops all items in all rows that match the dropFilter
- `static int getJumpDistance()` — Gets the mouse jump distance in pixels
- `static boolean initialColumnMouseCheck ​(int column, Filter < Item > dropFilter)()` — Moves mouse to the top item in the column and right clicks, returns if menu is visible
- `static boolean mouseKeyCombo()` — Pushes 5, sleeps, pushes 2, sleeps
- `static boolean pushEight()` — Jumps up by the jump distance
- `static boolean pushFive()` — Left clicks and then right clicks with no delay between
- `static boolean pushFour()` — Jumps left by the jump distance
- `static boolean pushNine()` — Jumps up and right by the jump distance
- `static boolean pushOne()` — Jumps down and to the left by the jump distance
- `static boolean pushSeven()` — Jumps up and left by the jump distance
- `static boolean pushSix()` — Jumps right by the jump distance
- `static boolean pushThree()` — Jumps down and right by the jump distance
- `static boolean pushTwo()` — Jumps down by the jump distance
- `static boolean setKeySleeps ​(int min,
            int max)()` — Sets the min and max values for the sleep between key presses
 Will throw exceptions if you give negative values or if min is greater than or equal to max
- `static void setYJumpDistance ​(int jump)()` — Sets the jump distance in pixels
- `static boolean skipItem()` — if menu is visible, clicks and skips next item, otherwise pushes 2
- `static boolean tabCheck()` — Checks if the inventory tab is open, if it isn't it opens it
