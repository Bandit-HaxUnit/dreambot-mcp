# org.dreambot.api.methods.worldhopper.WorldHopper

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/worldhopper/WorldHopper.html)

Created by Pandemic


## Methods

- `static boolean changeWorldDirect ​(@NonNull World w)()` — Directly calls a set world method inside of RS, correctly updating all members information required
 Only works while logged out.
- `static boolean closeWorldHopper()` — 
- `static int getDefaultWorld()` — 
- `static @Nullable WidgetChild [] getWorldsInList()` — 
- `static boolean hopWorld ​(int world)()` — Hops to specified world
- `static boolean hopWorld ​(int world,
        boolean combatCheck)()` — Uses the in game hopper to change worlds
 Note: This does choose the option to not ask again.
- `static boolean hopWorld ​(@NonNull World w)()` — Hops to specified World
- `static boolean isWorldHopperOpen()` — 
- `static boolean openWorldHopper()` — 
- `static boolean quickHop ​(int world)()` — quickHops to specified world
