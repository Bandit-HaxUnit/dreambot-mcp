# org.dreambot.api.methods.prayer.Prayers

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/prayer/Prayers.html)

Flicks prayer


## Methods

- `static boolean flick ​( Prayer prayer,
     int delay)()` — Flicks prayer
- `static Prayer [] getActive()` — 
- `static java.util.List< Prayer > getQuickPrayers()` — Returns a list of all selected quick prayers
- `static WidgetChild getWidgetChild ​( Prayer prayer)()` — 
- `static WidgetChild getWidgetChildQuickPrayer ​( Prayer prayer)()` — 
- `static boolean isActive ​( Prayer prayer)()` — Checks if the provided prayer is active
- `static boolean isOpen()` — 
- `static boolean isPrayerFilteringEnabled()` — This is used to check if prayer filtering is enabled.
- `static boolean isQuickPrayerActive()` — 
- `static boolean openTab()` — Opens the prayer Tab
- `static boolean setPrayerFilteringEnabled ​(boolean enabled)()` — Either enables or disables the prayer filtering options in the Prayer tab
- `static boolean setupQuickPrayers ​( Prayer ... prayers)()` — This will set up your quick prayers to enable only the given Prayer 's, disabling any others currently
 enabled.
- `static boolean toggle ​(boolean active, Prayer prayer)()` — Toggles prayer
- `static boolean toggleQuickPrayer ​(boolean active)()` — Toggles quick prayer
