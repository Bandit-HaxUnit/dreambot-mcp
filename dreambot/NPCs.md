# org.dreambot.api.methods.interactive.NPCs

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/interactive/NPCs.html)

A class containing methods which are used to retrieve local NPC from the game.


## Methods

- `static @NonNull java.util.List<@NonNull NPC > all ​(@NonNull java.lang.Integer... ids)()` — 
- `static @NonNull java.util.List<@NonNull NPC > all ​(@NonNull java.lang.String... names)()` — 
- `static @NonNull java.util.List<@NonNull NPC > all ​(@NonNull Filter < NPC > filter)()` — 
- `static @Nullable NPC closest ​(@NonNull java.lang.Integer... ids)()` — 
- `static @Nullable NPC closest ​(@NonNull java.lang.String... names)()` — 
- `static @Nullable NPC closest ​(@NonNull Filter < NPC > filter)()` — 
- `static @Nullable NPC closest ​(@NonNull Filter < NPC > filter,
       @NonNull Tile toTile,
       boolean walkingDistance)()` — 
- `static @Nullable NPC closest ​(@NonNull Filter < NPC > filter, Tile toTile)()` — 
- `static @Nullable NPC @NonNull [] getArray()` — 
- `static @Nullable NPC getAtIndex ​(int index)()` — Gets local NPC at index specified
- `static @NonNull java.util.List<@NonNull NPC > getInteractingWith ​(int playerIndex)()` — Gets a list of NPC's that are interacting with a given player index.
- `static boolean isIgnoreHealth()` — 
- `static boolean isIncludeNullNames()` — 
- `static void setIgnoreHealth ​(boolean ignoreHealth)()` — Setting this to true will allow for NPCs with 0 health to show up in closest(Filter) and all(Filter) calls.
- `static void setIncludeNullNames ​(boolean includeNullNames)()` — 
