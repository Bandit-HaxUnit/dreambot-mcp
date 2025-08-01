# org.dreambot.api.methods.input.Keyboard

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/input/Keyboard.html)

Deprecated. see Keyboard.closeInterfaceWithEsc()


## Methods

- `static boolean closeInterfaceWithESC()` — Deprecated. see Keyboard.closeInterfaceWithEsc()
- `static void gainFocus()` — Deprecated. see Keyboard.gainFocus()
- `static double getWordsPerMinute()` — Deprecated. see KeyboardProfile.getWordsPerMinute()
- `static void holdControl ​( Condition c)()` — Deprecated. see Keyboard.holdControl(Condition)
- `static void holdControl ​( Condition c,
           long timeout)()` — Deprecated. see Keyboard.holdControl(Condition, long)
- `static void holdKey ​(char character, Condition c,
       long timeout)()` — Deprecated. see Keyboard.holdKey(Key, Condition, long)
- `static void holdShift ​( Condition c)()` — Deprecated. see Keyboard.holdShift(Condition)
- `static void holdShift ​( Condition c,
         long timeout)()` — Deprecated. see Keyboard.holdShift(Condition, long)
- `static void holdSpace ​( Condition c,
         long timeout)()` — Deprecated. see Keyboard.holdSpace(Condition, long)
- `static boolean isHoldingShift()` — Deprecated. see Keyboard.isHeld(Key) using Key.SHIFT
- `static boolean isTyping()` — Deprecated. no longer used
- `static void loseFocus()` — Deprecated. see Keyboard.loseFocus()
- `static void pressEsc()` — Deprecated. see Keyboard.pressEsc()
- `static void pressShift()` — Deprecated. see Keyboard.pressShift()
- `static void releaseShift()` — Deprecated. see Keyboard.releaseShift()
- `static void setHoldingShift ​(boolean holdingShift)()` — Deprecated. see Keyboard.markHeld(Key, boolean) using Key.SHIFT
- `static void setTypeEventOpen ​(boolean open)()` — Deprecated. no longer used
- `static void setWordsPerMinute ​(double wordsPerMinute)()` — Deprecated. see KeyboardProfile.setWordsPerMinute(double)
- `static void type ​(java.lang.Object message)()` — Deprecated. see Keyboard.type(Object)
- `static void type ​(java.lang.Object message,
    boolean enter)()` — Deprecated. see Keyboard.type(Object, boolean)
- `static void type ​(java.lang.Object message,
    boolean enter,
    boolean makeMistakes)()` — Deprecated. see Keyboard.type(Object, boolean, boolean)
- `static void type ​(java.lang.Object message,
    boolean enter, Condition stopCondition)()` — Deprecated. see Keyboard.type(Object, boolean, Condition)
- `static void typeSpecialKey ​(int key)()` — Deprecated. see Keyboard.typeKey(Key)
