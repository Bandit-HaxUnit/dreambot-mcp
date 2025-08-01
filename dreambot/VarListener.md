# org.dreambot.api.script.listener.VarListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/VarListener.html)

Fires an event when vars change


## Methods

- `default void onVarBitUpdate ​(int varbitId,
              int value)()` — Fires a tick deferred varbit event
 Tick deferred means it will fire on the tick after the change.
- `default void onVarBitUpdate ​(int varbitId,
              int before,
              int after)()` — Deprecated. use onVarBitUpdate(int, int) instead
- `default void onVarpUpdate ​(int varpId,
            int value)()` — Fires a tick deferred varp event
 Tick deferred means it will fire on the tick after the change.
- `default void onVarpUpdate ​(int varpId,
            int before,
            int after)()` — Deprecated. see onVarpUpdate(int, int) instead
