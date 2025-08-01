# org.dreambot.api.utilities.Logger

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/utilities/Logger.html)

Returns the path to the log file for this instance


## Methods

- `static void commandLog ​( Logger.LogType level,
          java.lang.Object obj)()` — 
- `static void consoleLog ​( Logger.LogType level,
          java.lang.Object obj)()` — 
- `static void debug ​(java.lang.Object object)()` — 
- `static void debug ​(java.util.function.Supplier<java.lang.Object> objectSupplier)()` — 
- `static void error ​(java.lang.Object object)()` — 
- `static void error ​(java.lang.Object object,
     java.lang.Throwable e)()` — 
- `static void error ​(java.lang.String message,
     java.lang.Throwable e)()` — 
- `static void format ​(java.lang.String format,
      java.lang.Object... args)()` — 
- `static void format ​( Logger.LogType level,
      java.lang.String format,
      java.lang.Object... args)()` — 
- `static java.lang.String getCurrentLogPath()` — Returns the path to the log file for this instance
- `static void info ​(java.lang.Object object)()` — 
- `static boolean isCommandLogging()` — 
- `static boolean isConsoleLogging()` — 
- `static boolean isDebugDisabled()` — 
- `static boolean isDisplayDebugMessages()` — 
- `static void log ​(java.awt.Color color,
   java.lang.Object message)()` — 
- `static void log ​(java.lang.Object object)()` — 
- `static void log ​( Logger.LogType level,
   java.lang.Object obj)()` — 
- `static void setCommandLogging ​(boolean commandLogging)()` — 
- `static void setConsoleLogging ​(boolean consoleLogging)()` — 
- `static void setDisplayDebugMessages ​(boolean displayDebugMessages)()` — 
- `static void setForceNoDebug ​(boolean forced)()` — 
- `static void warn ​(java.lang.Object object)()` — 
