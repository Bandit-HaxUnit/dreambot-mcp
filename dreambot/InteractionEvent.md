# org.dreambot.api.input.event.impl.InteractionEvent

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/InteractionEvent.html)

Created by Chris on 2/22/2015.


## Methods

- ` Condition failed()` — Abstract Condition used to determine if
 current event has failed.
- ` Condition getInterrupt()` — 
- `static int getMaxRetryAttempts()` — 
- ` boolean interact()` — Interacts with the given object.
- ` boolean interact ​(java.lang.String action)()` — Interacts with the given object using an action.
- ` boolean interact ​(java.lang.String action,
        boolean right,
        boolean forceRight)()` — Interacts with the given object using an action.
- ` boolean interact ​(java.lang.String action, InteractionSetting ... settings)()` — Interacts with the given object using an action.
- ` boolean interactForceLeft ​(java.lang.String action)()` — Interacts with current object by forcing a left click.
- ` boolean interactForceRight ​(java.lang.String action)()` — Interacts with the current object by forcing a left right.
- ` boolean isHoverOnly()` — 
- ` void setHoverOnly ​(boolean hoverOnly)()` — 
- ` void setInterrupt ​( Condition c)()` — 
- `static void setMaxRetryAttempts ​(int maxRetryAttempts)()` — 
- ` void stop()` — Kills the current interaction event instance.
