# org.dreambot.api.settings.ScriptSettings

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/settings/ScriptSettings.html)

Checks if a saved file exists at the provided file location steps and (if provided) checks if it can be loaded
 as the provided class


## Methods

- `static <T> boolean exists ​(@Nullable java.lang.Class<T> clazz,
      java.lang.String... fileLocationSteps)()` — Checks if a saved file exists at the provided file location steps and (if provided) checks if it can be loaded
 as the provided class
- `static <T> T load ​(java.lang.Class<T> clazz,
    java.lang.String... fileLocationSteps)()` — Loads a given class from a settings object, location base is scripts.path
- `static boolean save ​(java.lang.Object obj,
    java.lang.String... fileLocationSteps)()` — Saves a given object using GSON pretty print to the given file.
