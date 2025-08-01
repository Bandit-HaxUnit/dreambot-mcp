# org.dreambot.api.methods.magic.Magic

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/magic/Magic.html)

Created by Pandemic


## Methods

- `static boolean canCast ​(@NonNull Spell spell)()` — Checks if you can cast the given spell.
- `static boolean canCast ​(@NonNull Spell spell,
       boolean useBank)()` — Checks if you can cast the given spell
 Does account for any staffs equipped.
- `static boolean castSpell ​(@NonNull Spell spell)()` — Casts a spell
- `static boolean castSpell ​(@NonNull Spell spell,
         @Nullable java.lang.String action)()` — Casts a spell with the given action
- `static boolean castSpellOn ​(@NonNull Spell spell,
           @NonNull Entity entity)()` — Casts a spell on an entity
- `static boolean castSpellOn ​(@NonNull Spell spell,
           @NonNull Item item)()` — Casts a spell on an item in inventory
- `static boolean deselect()` — Deselects the current spell if one is selected
- `static @Nullable Spell getAutocastSpell()` — Gets the active spell that is selected via autocast
- `static @Nullable java.lang.String getSelectedSpellName()` — Gets the currently selected spell name
- `static @Nullable Spellbook getSpellbook()` — Returns the current spellbook
- `static boolean interact ​(@NonNull Spell spell,
        @Nullable java.lang.String action)()` — Interacts with the spell with the given action
- `static boolean isAutocastDefensive()` — 
- `static boolean isAutocasting()` — 
- `static boolean isSpellFilteringEnabled()` — This is used to check if spell filtering is enabled.
- `static boolean isSpellSelected()` — Checks if a spell is currently selected
- `static boolean setAutocastSpell ​(@NonNull Spell spell)()` — 
- `static boolean setDefensiveAutocastSpell ​(@NonNull Spell spell)()` — 
- `static boolean setSpellFilteringEnabled ​(boolean enabled)()` — Either enables or disables the spell filtering options in the Magic tab
