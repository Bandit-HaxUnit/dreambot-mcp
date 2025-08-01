# org.dreambot.api.wrappers.interactive.Character

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/interactive/Character.html)

The type Character.


## Methods

- ` boolean canAttack()` — Determines if this Character can be attacked.
- ` boolean exists()` — Determines where or not this object exists in game.
- ` int getAnimation()` — Gets the Character's current animation ID.
- ` int getAnimationDelay()` — Gets the delay between animations.
- ` Character getCharacterInteractingWithMe()` — Gets the Character currently interacting with this Character.
- `@NonNull java.util.List< Character > getCharactersInteractingWithMe()` — Gets a list of Character s interacting with this character instance.
- ` int getCombatTime()` — Gets the current time in combat for this Character.
- ` Direction getFacingDirection()` — Gets the closest facing direction for this Character in the game world.
- ` int getGridX()` — Gets grid (local) X coordinate of the given object.
- ` int getGridY()` — Gets grid (local) Y coordinate of the given object.
- ` int getHeadFrame()` — Gets the head frame ID from the current animation.
- ` int getHealthPercent()` — Get health percent of this Character if in combat.
- ` int[] getHitSplatCycles()` — Get hit splat cycles for this Character.
- ` int[] getHitSplatIds()` — 
- ` int[] getHitSplats()` — Get hit splat for this Character.
- ` int[] getHitSplatSpecials()` — 
- ` int[] getHitSplatTypes()` — Get hit splat types for this Character.
- `abstract int getIndex()` — Gets the index of this Character.
- ` Character getInteractingCharacter()` — Gets interacting character for this Character.
- ` int getInteractingIndex()` — Gets the interacting character's index.
- `abstract int getLevel()` — Gets the Character's combat level.
- ` int getLocalX()` — Gets local X coordinate of this Character.
- ` int getLocalY()` — Gets local Y coordinate of this Character Character.
- ` int getOrientation()` — Gets orientation for this Character.
- ` java.lang.String getOverhead()` — Gets overhead message for this Character.
- ` int getQueueSize()` — Gets walking queue size for this Character.
- ` int[] getQueueX()` — Get walking queue X coordinates.
- ` int[] getQueueY()` — Get walking queue Y coordinates.
- ` int getRenderableHeight()` — Gets the height of this character
- ` Tile getServerTile()` — Gets the current tile according to the server
- ` int getSmoothOrientation()` — Gets the smooth orientation for this Character.
- ` int getSpotAnimation()` — 
- ` int getStandAnimation()` — Gets the resting stand animation ID.
- ` int getTailFrame()` — Gets the tail frame ID from the current animation.
- ` long getUID()` — Gets UID of this Character.
- ` int getWalkAnimation()` — Gets walking animation ID.
- `WalkingQueueSpeed [] getWalkingQueueSpeed()` — Gets walking queue traversed index's for this Character.
- ` int getX()` — Gets X coordinate of the given object.
- ` int getY()` — Gets Y coordinate of the given object.
- ` int getZ()` — Gets Z coordinate of the given object.
- ` boolean isAnimating()` — Determines if this Character is animating.
- ` boolean isHealthBarVisible()` — Determines if the health bar visible for this Character.
- ` boolean isInCombat()` — Determines if this Character is in combat.
- ` boolean isInteractedWith()` — Determines if there is a Character that is interacting with this Character
- ` boolean isInteracting ​(@NonNull Character character)()` — Determines if this Character is interacting with the given argument.
- ` boolean isMoving()` — Determines if this Character is moving.
- ` boolean isStandingStill()` — Determines if the Character is standing still.
