# org.dreambot.api.settings.CacheSettings

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/settings/CacheSettings.html)

Gets the time in ms for a cache key

## Fields

- `static java.lang.String GAME_OBJECTS_CACHE_TIMER` — 
- `static java.lang.String GROUND_ITEM_CACHE_TIMER` — 
- `static java.lang.String NPC_CACHE_TIMER` — 
- `static java.lang.String PLAYER_CACHE_TIMER` — 
- `static java.lang.String WIDGET_CACHE_TIMER` — 
- `static java.lang.String WORLD_CACHE_TIMER` — 

## Methods

- `static int getCacheTime ​(java.lang.String key)()` — Gets the time in ms for a cache key
- `static void resetToDefaults()` — Clears the cache timers and resets internal cache timers to defaults.
- `static void setCacheTimer ​(java.lang.String key,
             java.lang.Integer cacheTime)()` — Sets a cache time for the given key.
