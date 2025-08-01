# org.dreambot.api.methods.interactive.Players

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/interactive/Players.html)

Gets all players


## Methods

- `static @NonNull java.util.List<@NonNull Player > all ​(@NonNull java.lang.Integer... ids)()` — 
- `static @NonNull java.util.List<@NonNull Player > all ​(@NonNull java.lang.String... names)()` — 
- `static @NonNull java.util.List<@NonNull Player > all ​(@NonNull Filter < Player > filter)()` — 
- `static @Nullable Player closest ​(@NonNull java.lang.Integer... ids)()` — 
- `static @Nullable Player closest ​(@NonNull java.lang.String... names)()` — 
- `static @Nullable Player closest ​(@NonNull Filter < Player > filter)()` — 
- `static @Nullable Player closest ​(@NonNull Filter < Player > filter,
       @NonNull Tile toTile)()` — 
- `static @Nullable Player @NonNull [] getArray()` — Gets all players
- `static @Nullable Player getAtIndex ​(int index)()` — Gets a player at a specific index
- `static @Nullable PlayerComposite getComposite ​(@NonNull Player player,
            @NonNull java.lang.Object playerComposite)()` — Deprecated. just use methods from Player
- `static @NonNull Player getLocal()` — Gets your player
- `static @Nullable ModelWrapper getModel ​(@NonNull Player player)()` — Deprecated. used Entity.getModel() and switch away from ModelWrapper usage
- `static boolean referenceExists ​(int index)()` — Checks to see if the player reference exists at this index
