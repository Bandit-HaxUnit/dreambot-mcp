# org.dreambot.api.ClientSettings

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/ClientSettings.html)

Created by Nezz on 10/25/2015.


## Methods

- `static void addStoredAuth ​(java.lang.String username,
             int auth)()` — 
- `static boolean areChatEffectsEnabled()` — Checks if chat effects are enabled
- `static boolean areCollectionLogNotificationsEnabled()` — 
- `static boolean areCollectionLogPopupsEnabled()` — 
- `static boolean areDataOrbsEnabled()` — Checks if data orbs are enabled
- `static boolean areFoodSupplyPilesOnDeathEnabled()` — Checks if food and potions can form supply piles on death
- `static boolean areItemPilesOnDeathEnabled()` — Checks if item piles on death are enabled
- `static boolean areLootNotificationsEnabled()` — Checks whether loot notifications are enabled or not
- `static boolean areRoofsHidden()` — Checks if roofs are currently set to hidden
- `static boolean areRunesAutoPouching()` — 
- `static boolean canUseMiddleMouseForCamera()` — Checks to see if RS's middle mouse button controls the camera setting is enabled
- `static void clearLayoutPreferences()` — 
- `static boolean closeSettingsInterface()` — This will close the "All Settings" interface
- `static int getAreaVolume()` — Gets the area volume
- `static double getBrightness()` — Gets the brightness level
- `static int getClientBrightness()` — Gets the in game brightness setting
- `static ClientLayout getClientLayout()` — Gets the current client layout
- `static java.util.Map<java.lang.Integer,​java.lang.Integer> getClientParameters()` — Returns the client parameters
- `static int getEnergyThresholdToEnableRunning()` — 
- `static int getLootDropMinimumValue()` — Gets the minimum value set for loot drop notifications
- `static int getMinimumAlchWarningValue()` — 
- `static int getMinimumDropWarningValue()` — 
- `static int getMusicVolume()` — Gets the music volume
- `static ActionMode getNPCAttackOptionsMode()` — Returns the current ActionMode for NPC attack options
- `static ActionMode getPlayerAttackOptionsMode()` — Returns the current ActionMode for player attack options
- `static int getResizableValue()` — Gets an int value of if resizable mode is enabled
 1 is disabled, 2 is enabled
- `static java.lang.String getSavedUsername()` — Gets the currently saved login username, null if none saved
- `static int getSoundEffectVolume()` — Gets the sound effect volume
- `static boolean isAcceptAidEnabled()` — Checks if accept aid is enabled
- `static boolean isAmmoAutoEquipping()` — 
- `static boolean isBuyPriceWarningEnabled()` — Checks if the buy price warning is enabled
- `static boolean isClickThroughChatboxEnabled()` — Checks if click through chatbox is enabled
- `static boolean isDisplayFps()` — Gets whether the client is displaying the current FPS or not
- `static boolean isEscInterfaceClosingEnabled()` — Checks if escape to close interfaces is enabled
- `static boolean isFeroxExitWarningEnabled()` — Checks if the exit warning is enabled for Ferox
- `static boolean isFeroxExitWarningOnHighRiskWorldEnabled()` — Checks if the exit warning is enabled for Ferox while on a high risk world
- `static boolean isGameAudioOn()` — Gets the current game audio settings
- `static boolean isHideUsername()` — Checks if the "hide username" setting is enabled
- `static boolean isLevelUpInterfaceEnabled()` — Checks if data orbs are enabled
- `static boolean isLoginMusicDisabled()` — Checks whether the login screen music is disabled or not
- `static boolean isLoginMusicEnabled()` — Deprecated. see isLoginMusicDisabled()
- `static boolean isMakeXDartsEnabled()` — 
- `static boolean isMoveFollowerOptionsLowerEnabled()` — Checks if the move follower options lower setting is enabled
- `static boolean isOpen()` — 
- `static boolean isRememberUsername()` — Checks whether the client's remember username setting is enabled
- `static boolean isResizableActive()` — Returns whether resizable mode is enabled
- `static boolean isScrollToZoomEnabled()` — Checks if scroll to zoom is enabled
- `static boolean isSellPriceWarningEnabled()` — Checks if the sell price warning is enabled
- `static boolean isShiftClickDroppingEnabled()` — Checks if shift click dropping is enabled
- `static boolean isShiftInteractionEnabled()` — Deprecated.
- `static boolean isSkullPreventionActive()` — Checks whether skull prevention is active or not
- `static boolean isTradeDelayEnabled()` — 
- `static boolean isTransparentChatboxEnabled()` — Checks if the transparent chatbox is enabled
- `static boolean isTransparentSidePanelEnabled()` — Checks if the transparent chatbox is enabled
- `static boolean isWildernessLeversWarningEnabled()` — Checks if the wilderness teleport levers warning is on or off
- `static boolean isWorldHopConfirmationEnabled()` — 
- `static boolean isZoomingEnabled()` — Checks if scroll to zoom is enabled on the account
- `static boolean restoreDefaultKeybinds()` — 
- `static boolean roofsEnabled()` — Deprecated. see areRoofsHidden()
- `static boolean setClientBrightness ​(int brightness)()` — Sets the in game brightness setting
- `static boolean setClientLayout ​( ClientLayout layout)()` — 
- `static boolean setDefaultZoom()` — Sets the zoom to the default zoom value
- `static void setDisplayFps ​(boolean display)()` — Calls a direct set on if FPS should be displayed
- `static boolean setEnergyThresholdToEnableRunning ​(int value)()` — 
- `static void setHideUsername ​(boolean hide)()` — Calls a direct set on the hide username setting, this setting should be persisted
- `static void setLoginMusicDisabled ​(boolean disabled)()` — Calls a direct set on whether login music is disabled, these settings should be persisted
- `static boolean setLootDropMinimumValue ​(int value)()` — 
- `static boolean setMinimumAlchWarningValue ​(int value)()` — 
- `static boolean setMinimumDropWarningValue ​(int value)()` — 
- `static boolean setNPCAttackOptionsMode ​( ActionMode mode)()` — Sets the NPC attack options mode
- `static boolean setPlayerAttackOptionsMode ​( ActionMode mode)()` — Sets the player attack options mode
- `static void setSavedUsername ​(java.lang.String username)()` — Calls a direct set on saved username, this setting should be persisted
- `static boolean toggleAcceptAid ​(boolean on)()` — Toggles whether accept aid is on or off
- `static boolean toggleAmmoAutoEquipping ​(boolean on)()` — 
- `static boolean toggleBuyPriceWarning ​(boolean on)()` — Toggles whether the buy price warning is on or off
- `static boolean toggleChatEffects ​(boolean on)()` — Toggles whether chat effects are on or off
- `static boolean toggleClickThroughChatbox ​(boolean on)()` — Toggles whether click through chatbox is on or off
- `static boolean toggleCollectionLogNotifications ​(boolean on)()` — 
- `static boolean toggleCollectionLogPopups ​(boolean on)()` — 
- `static boolean toggleDataOrbs ​(boolean on)()` — Toggles whether data orbs are on or off
- `static boolean toggleEscInterfaceClosing ​(boolean on)()` — Toggles whether using the escape key to close interfaces is on or off
- `static boolean toggleFeroxExitWarning ​(boolean on)()` — Toggles whether the exit warning for Ferox is on or off
- `static boolean toggleFeroxExitWarningOnHighRiskWorld ​(boolean on)()` — Toggles whether the exit warning for Ferox while on a high risk world is on or off
- `static boolean toggleFoodSupplyPilesOnDeath ​(boolean on)()` — Toggles whether food and potions can form supply piles on death is on or off
- `static boolean toggleGameAudio ​(boolean on)()` — Toggles whether all game audio settings are on or off
- `static boolean toggleItemPilesOnDeath ​(boolean on)()` — Toggles whether certain items are piled on death is on or off
- `static boolean toggleLevelUpInterface ​(boolean on)()` — Toggles whether level-up interfaces are enabled
- `static boolean toggleLootNotifications ​(boolean on)()` — Turns the loot notifications on or off
 Does not do initial setting value for loot drop notifications
- `static boolean toggleMakeXDarts ​(boolean enabled)()` — 
- `static boolean toggleMoveFollowerOptionsLower ​(boolean on)()` — Toggles whether follower options are lower is on or off
- `static boolean toggleResizable ​(boolean on)()` — Toggles whether resizable mode is enabled or not
- `static boolean toggleRoofs ​(boolean on)()` — Toggles roof visibility through the settings screen
- `static boolean toggleRuneAutoPouching ​(boolean on)()` — 
- `static boolean toggleScrollToZoom ​(boolean on)()` — Toggles whether scroll to zoom the camera is on or off
- `static boolean toggleSellPriceWarning ​(boolean on)()` — Toggles whether the sell price warning is on or off
- `static boolean toggleSetting ​( ClientSettings.SettingsTab tab,
             java.lang.String settingLabel, Condition completedCondition)()` — 
- `static boolean toggleShiftClickDropping ​(boolean on)()` — Toggles whether shift click dropping is on or off
- `static boolean toggleSkullPrevention ​(boolean on)()` — Turns skull prevention on or off
- `static boolean toggleTradeDelay ​(boolean on)()` — 
- `static boolean toggleTransparentChatbox ​(boolean on)()` — Toggles whether transparent chatbox is on or off
- `static boolean toggleTransparentSidePanel ​(boolean on)()` — Toggles whether transparent side panel is on or off
- `static boolean toggleWildernessLeversWarning ​(boolean on)()` — Toggles whether the wilderness teleport levers warning is on or off
- `static boolean toggleWorldHopConfirmation ​(boolean enabled)()` — 
