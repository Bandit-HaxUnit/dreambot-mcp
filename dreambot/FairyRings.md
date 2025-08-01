# org.dreambot.api.methods.fairyring.FairyRings

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/fairyring/FairyRings.html)

Created by Nezz on 10/4/2016.


## Methods

- `static boolean codeEquals ​(java.lang.String[] code)()` — Checks if the current code of the fairy ring equals the given code
 Ignores case
- `static boolean enterCode ​(int slot,
         java.lang.String letter)()` — Enters a letter for a given slot
 First slot starts at 0
- `static boolean enterTravelCode ​(java.lang.String[] s)()` — See enterTravelCode(FairyLocation fl)
- `static boolean enterTravelCode ​( FairyLocation fl)()` — Enters the code for a given fairy location
- `static java.lang.String getCode ​(int slot)()` — Gets the current letter of a given slot in the fairy code
- `static java.lang.String[] getCurrentCode()` — Gets the current fairy ring code as a String array
- `static java.awt.Rectangle getQuickTravelRect()` — Gets the Rectangle surrounding the quick travel widget container
- `static boolean openTravelInterface()` — Opens the fairy ring travel interface, if a fairy ring is available and it is not already open
- `static boolean quickTravel ​(java.lang.String[] code)()` — See quickTravel(FairyLocation fl)
- `static boolean quickTravel ​( FairyLocation fl)()` — Travels using the quick travel list on the fairy ring
- `static boolean quickTravelContains ​(java.lang.String[] s)()` — See quickTravelContains(FairyLocation fl)
- `static boolean quickTravelContains ​( FairyLocation fl)()` — Checks if a fairy location is within your quick travel list
- `static boolean rotateSlotClockwise ​(int slot)()` — Rotates a slot clockwise once
- `static boolean scrollToQuickTravel ​(java.lang.String[] code)()` — Scrolls to the quick travel widget with the given code
- `static boolean travel ​(java.lang.String[] code)()` — See travel(FairyLocation fl)
 Except given the code as a String array (ignores upper/lower case)
- `static boolean travel ​( FairyLocation location)()` — Travels to a fairy location, if it exists in your quick travel list, it will use the quick travel
 otherwise it will enter the code and click travel.
- `static boolean travelInterfaceOpen()` — Checks if the fairy ring travel interface is open
