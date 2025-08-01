# org.dreambot.api.input.keyboard.StandardKeyboardAlgorithm

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/keyboard/StandardKeyboardAlgorithm.html)

Handles typing of characters
 Intended use is to type one character at a type, but not a requirement
 Message will be truncated as per the number of characters typed before being re-called
 Enter is called separately if message is completed successfully


## Methods

- ` java.lang.String getMistake ​(char c)()` — 
- ` java.lang.String getRandomCharInString ​(java.lang.String string)()` — 
- ` int handleTyping ​(java.lang.String message)()` — Handles typing of characters
 Intended use is to type one character at a type, but not a requirement
 Message will be truncated as per the number of characters typed before being re-called
 Enter is called separately if message is completed successfully
- ` void pressEnter()` — Handles pressing enter, called when the message has been typed successfully if required
- ` void typeKey ​(char character)()` — 
- ` void typeKey ​( Key key)()` — Handles typing of a singular Key If you require typing a character that is not in the Key list, the key events are able to send the raw character
 NOTE - the internal information of the event will not be correct if we do not have the key information for it.
