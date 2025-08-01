# org.dreambot.api.script.listener.GameTickListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/GameTickListener.html)

Fires an event on each game tick processed


## Methods

- `default void onGameTick()` — Deprecated. see onServerTick() instead
- `default void onPreTick()` — Fires once before npcs are updated every game tick
- `default void onServerTick()` — Fires on cycle following server tick packet, signifies a tick being fully processed
