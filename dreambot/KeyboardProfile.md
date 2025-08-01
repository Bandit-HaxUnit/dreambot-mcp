# org.dreambot.api.input.keyboard.KeyboardProfile

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/keyboard/KeyboardProfile.html)

Contains various fields for a typing profile, uses a seeded random in order to give each account a unique profile
 Auto rebuilds the profile based on newly set words per minute


## Methods

- `static double getWordsPerMinute()` — 
- `static boolean isMakeMistakes()` — 
- `static void resetToDefaults()` — 
- `static void setMakeMistakes ​(boolean mistakes)()` — 
- `static void setWordsPerMinute ​(double wpm)()` — Sets the word per minute and rebuilds the profile based on the new typing speed.
