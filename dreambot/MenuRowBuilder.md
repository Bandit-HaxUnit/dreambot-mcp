# org.dreambot.api.wrappers.widgets.builder.MenuRowBuilder

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/widgets/builder/MenuRowBuilder.html)

Created by Nezz on 7/10/2022
 Utility class to help create MenuRows to use in the new menu interactions


## Methods

- `static MenuRow buildForBank ​(int slot,
            java.lang.String action)()` — Builds a MenuRow for a bank withdraw/deposit action
- `static MenuRow buildForInventory ​(int slot,
                 java.lang.String action)()` — This is for normal inventory usage, adjusts for bank, GE, and shop
- `static MenuRow buildForSpell ​( Spell spell)()` — 
- `static MenuRow buildForSpell ​( Spell spell,
             java.lang.String action)()` — 
- `static MenuRow buildForWidget ​( WidgetChild widget,
              java.lang.String action,
              java.lang.String object)()` — Builds a MenuRow for a given WidgetChild with the given action and object.
- `static MenuRow buildForWorld ​(int world, WidgetChild parent)()` — 
- `static MenuRow buildFromEntity ​( Entity entity,
               java.lang.String action)()` — Builds a menu row from a given entity with the provided action.
- `static MenuRow buildFromGroundItem ​( GroundItem groundItem,
                   java.lang.String action)()` — Builds a menu row from a ground item with a given action
- `static MenuRow buildFromNpc ​( NPC npc,
            java.lang.String action)()` — Builds MenuRow for given NPC with given action
- `static MenuRow buildFromObject ​( GameObject gameObject,
               java.lang.String action)()` — Builds a MenuRow for a given GameObject and a given Action
- `static MenuRow buildFromPlayer ​( Player player,
               java.lang.String action)()` — Builds a MenuRow from a given Player with a given action
- `static java.lang.String removeFormat ​(java.lang.String action,
            java.util.regex.Pattern... patterns)()` — 
- `static java.lang.String removeFormatting ​(java.lang.String action)()` — 
