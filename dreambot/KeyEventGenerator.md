# org.dreambot.api.input.event.impl.keyboard.KeyEventGenerator

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/keyboard/KeyEventGenerator.html)

Generates a KeyEvent using the given information.
 Generally used internally. Please see the implementations of AbstractKeyEvent for creating and sending events
 Automatically sets all internal fields of the key event to emulate system events where available.
 NOTE - the methods that take a char do not verify against the Key list! Internal information will not be set correctly.


## Methods

- `static java.awt.event.KeyEvent generatePressed ​(char character)()` — 
- `static java.awt.event.KeyEvent generatePressed ​( Key key)()` — 
- `static java.awt.event.KeyEvent generatePressed ​( Key key, KeyLocation location)()` — 
- `static java.awt.event.KeyEvent generatePressed ​( Key key, KeyLocation location,
               int modifierOverride)()` — 
- `static java.awt.event.KeyEvent generateReleased ​(char character)()` — 
- `static java.awt.event.KeyEvent generateReleased ​( Key key)()` — 
- `static java.awt.event.KeyEvent generateReleased ​( Key key, KeyLocation location)()` — 
- `static java.awt.event.KeyEvent generateReleased ​( Key key, KeyLocation location,
                int modifierOverride)()` — 
- `static java.awt.event.KeyEvent generateTyped ​(char character)()` — 
- `static java.awt.event.KeyEvent generateTyped ​( Key key)()` — 
- `static java.awt.event.KeyEvent generateTyped ​( Key key,
             int modifierOverride)()` — 
