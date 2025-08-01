# org.dreambot.api.script.listener.LoginListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/LoginListener.html)

This fires when the login loading state changes


## Methods

- `default void onLoadingStateChange ​(int state)()` — This fires when the login loading state changes
- `default void onLoginResponse ​(int response)()` — This will fire when the game receives a login response code
- `default void onLoginResponseChange ​(java.lang.String message0,
                     java.lang.String message1,
                     java.lang.String message2)()` — This will fire when the login response messages change
- `default void onLoginStageChange ​(int stage)()` — This fires when the game's login stage changes
