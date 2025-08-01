# org.dreambot.api.utilities.Sleep

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/utilities/Sleep.html)

Contains static methods for sleeping


## Methods

- `static long getDefaultPoll()` — 
- `static void setDefaultPoll ​(long defaultPoll)()` — 
- `static void sleep ​(long ms)()` — Sleeps for specified milliseconds
 Do NOT use this in custom mouse algorithms, as it will cause blocking forever during random events, use Thread#sleep instead
- `static void sleep ​(long min,
     long max)()` — Sleeps for a random number of milliseconds between min (inclusive) and max (exclusive)
- `static void sleepTick()` — Sleeps until the start of the next game tick
- `static void sleepTicks ​(int ticks)()` — Sleeps through the specified number of game ticks
- `static boolean sleepUntil ​( Condition predicate,
          long timeout)()` — Sleeps until the passed predicate returns true or sleeping for longer than the timeout.
- `static boolean sleepUntil ​( Condition predicate,
          long timeout,
          long polling)()` — Sleep until the given timeout value or condition is met; polling at a rate defined by used.
- `static boolean sleepUntil ​( Condition predicate, Condition resetCondition,
          long timeout,
          long polling)()` — Sleep until the given timeout value after a false reset condition or the condition is met.
- `static boolean sleepUntil ​( Condition predicate, Condition resetCondition,
          long timeout,
          long polling,
          int successfulPolls)()` — Sleep until the given timeout value after a false reset condition or the condition is met.
- `static boolean sleepWhile ​( Condition predicate,
          long timeout)()` — Sleeps until the passed predicate returns false.
- `static boolean sleepWhile ​( Condition predicate,
          long timeout,
          long polling)()` — Sleep while the given timeout value or condition is met; polling at a rate defined by used.
- `static boolean sleepWhile ​( Condition predicate, Condition resetCondition,
          long timeout,
          long polling)()` — Sleeps while the given timeout value after a false reset condition or the condition is met.
