# org.dreambot.api.wrappers.interactive.interact.Interactable

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/interact/Interactable.html)

Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 7/29/2014
 Time: 12:31 PM


## Methods

- `abstract java.awt.Point getCenterPoint()` — Gets center point of the object, which is used as a base location.
- `abstract java.awt.Point getClickablePoint()` — Gets a clickable point within the object, used for interaction.
- ` boolean hover ​(java.lang.String action, Condition interrupt)()` — 
- ` boolean interact()` — Interacts with the given object using a default left click.
- ` boolean interact ​(java.lang.String action)()` — Interacts with the given object using an action.
- ` boolean interact ​(java.lang.String action,
        boolean rightClick,
        boolean forceRightClick)()` — 
- ` boolean interact ​(java.lang.String action,
        boolean rightClick,
        boolean forceRightClick, Condition interrupt)()` — 
- ` boolean interact ​( Filter <java.lang.String> filter)()` — Interacts with the given object using the first matching action.
- ` boolean interactForceLeft ​(java.lang.String action)()` — Interacts with current object by forcing a left click.
- ` boolean interactForceRight ​(java.lang.String action)()` — Interacts with current object by forcing a right click and interacting with menu
 (Interact using Menus)
- ` boolean rightClick ​( Condition interrupt)()` — 
