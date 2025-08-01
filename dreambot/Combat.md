# org.dreambot.api.methods.combat.Combat

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/combat/Combat.html)

A class used to handle and retrieve data related to combat.


## Methods

- `static int getCombatLevel()` — Returns the current player's combat level
- `static int getCombatModeIndex()` — Returns the current combat style's mode index (almost always 0-3 inclusive)
- `static @Nullable CombatStyle getCombatStyle()` — Returns the current combat style
- `static int getHealthPercent()` — Gets your players health percentage as an int (0 - 100),
 based skills.
- `static int getSpecialModifier()` — Gets the actual value of the special attack bar
- `static int getSpecialPercentage()` — Gets the percentage of special attack bar.
- `static int getWildernessLevel()` — Gets the wilderness level that your player is in.
- `static boolean hasPoisonImmunity()` — Checks whether your player is immune to poison.
- `static boolean isAntiFireEnabled()` — Checks antifire potion protection is active
- `static boolean isAutoRetaliateOn()` — Checks whether autoretaliate is on.
- `static boolean isDiseased()` — Checks whether your player is diseased.
- `static boolean isEnvenomed()` — Checks whether your player is envenomed.
- `static boolean isExtAntiFireEnabled()` — Deprecated. see isAntiFireEnabled() for the normal antifire or isSuperAntiFireEnabled() for the super antifire
- `static boolean isInMultiCombat()` — Checks whether your player is in a multiway combat zone.
- `static boolean isInWild()` — Checks whether your player is in the wilderness.
- `static boolean isPoisoned()` — Checks whether your player is poisoned.
- `static boolean isSpecialActive()` — Checks whether special attack is active.
- `static boolean isSuperAntiFireEnabled()` — Checks if the super antifire potion protection is active
- `static boolean openTab()` — Opens the Combat tab.
- `static boolean setCombatModeIndex ​(int index)()` — Sets the current combat style by index (almost always 0-3 inclusive)
- `static boolean setCombatStyle ​(@NonNull CombatStyle combatStyle)()` — Sets your active combat style
- `static boolean toggleAutoRetaliate ​(boolean enable)()` — Toggles the autoretaliate option.
- `static boolean toggleSpecialAttack ​(boolean enable)()` — Toggles the special attack option.
