# org.dreambot.api.methods.interactive.GameObjects

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/interactive/GameObjects.html)

Gets all GameObjects on specified Tile

## Fields

- `static java.lang.Class<?> CLASS` — 

## Methods

- `static @NonNull java.util.List<@NonNull GameObject > all ​(@NonNull java.lang.Integer... ids)()` — 
- `static @NonNull java.util.List<@NonNull GameObject > all ​(@NonNull java.lang.String... names)()` — 
- `static @NonNull java.util.List<@NonNull GameObject > all ​(@NonNull Filter < GameObject > filter)()` — 
- `static @Nullable GameObject closest ​(@NonNull java.lang.Integer... ids)()` — 
- `static @Nullable GameObject closest ​(@NonNull java.lang.String... names)()` — 
- `static @Nullable GameObject closest ​(@NonNull Filter < GameObject > filter)()` — 
- `static @Nullable GameObject closest ​(@NonNull Filter < GameObject > filter,
       @NonNull Tile toTile)()` — 
- `static @Nullable GameObject [] getObjectsOnTile ​(@NonNull Tile tile)()` — Gets all GameObjects on specified Tile
- `static @Nullable GameObject getTopObjectOnTile ​( Tile tile)()` — Gets the top Game Object at specified Tile
- `static boolean isIncludeNullNames()` — 
- `static void setIncludeNullNames ​(boolean includeNullNames)()` — 
