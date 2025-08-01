# org.dreambot.api.input.event.impl.keyboard.awt.Key

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/keyboard/awt/Key.html)

Enum representing the possible keys to press
 Alphabet will automatically adjust to upper/lowercase based on whether shift is currently being held if you use getChar()


## Methods

- ` char getChar()` — If key char is a letter, it will automatically adjust to upper/lowercase based on if the shift key is held
- ` KeyLocation getDefaultLocation()` — 
- ` int getDefaultModifiers()` — 
- ` int getExtendedKeyCode()` — 
- `static Key getForChar ​(char character)()` — Gets a Key based on the given character
 Note: not all keys have a character like CAPS please use getForCode(int) or use the Key directly
 Automatically adjusts alphabetical characters to be uppercase to match the key's default char value
 If the error is logged for failing to find the key for your character, please report to a client developer what character you're trying to use.
- `static Key getForCode ​(int code)()` — Gets a Key based on the given key code
 Note: keys that require shift like EXCLAMATION share the same key code as their non-shift counterparts
 Either use the key enum directly or use getForChar(char) If you get the error for key not found, please report to one of the client developers which key you're trying to use so it may be added
- ` int getKeyChar()` — 
- ` int getKeyCode()` — 
- ` KeyLocation getLastPressedLocation()` — 
- ` int getPrimaryLevelUnicode()` — 
- ` int getRawCode()` — 
- ` int getScanCode()` — 
- ` boolean isPressed()` — 
- ` void markPressed()` — 
- ` void markReleased()` — 
- ` boolean requiresTyped()` — 
- ` void setLastPressedLocation ​( KeyLocation location)()` — 
- `static Key valueOf ​(java.lang.String name)()` — Returns the enum constant of this type with the specified name.
- `static Key [] values()` — Returns an array containing the constants of this enum type, in
the order they are declared.
