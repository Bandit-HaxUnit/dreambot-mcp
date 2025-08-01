# org.dreambot.api.input.event.impl.keyboard.type.HoldKey

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/keyboard/type/HoldKey.html)

Event to handle holding a key
 Does not create a new thread on its own, you must put this call inside a thread if you require it to be threaded.
 Will repeatedly call pressed and typed(if needed) during hold process. This is the current expected behavior for the Windows OS with most implementations of the JVM
 If you find that is incorrect, please report to a client developer what your OS and JVM is, so we can do more testing.
 Runs until the release condition is met, it times out, or is forcefully stopped using Keyboard.markHeld(Key, boolean) with false
 Calls a key released event at the end


## Methods

- ` Condition completed()` — Abstract Condition used to determine if
 current event is complete.
- ` boolean equals ​(java.lang.Object o)()` — 
- ` Condition getRelease()` — 
- ` long getTimeout()` — 
- ` int hashCode()` — 
- ` void run()` — 
- ` void setRelease ​( Condition release)()` — 
- ` void setTimeout ​(long timeout)()` — 
- ` java.lang.String toString()` — 
