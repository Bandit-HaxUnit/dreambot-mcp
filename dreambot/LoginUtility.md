# org.dreambot.api.methods.login.LoginUtility

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/login/LoginUtility.html)

This is an API class used to give easier access to scripters to writing their own login handlers.
 Created by Nezz on 2/20/2018.


## Methods

- `static boolean changeWorld ​(int givenWorld)()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static boolean closeWorldScreen()` — Closes the world select screen
- `static void enterPassword ​(java.lang.String password)()` — 
- `static void enterUsername ​(java.lang.String username)()` — 
- `static java.awt.Rectangle getAcceptTOSButton()` — 
- `static int getAccountStatus()` — Gets the account status, only used to determine locked vs banned in login screen.
- `static java.awt.Rectangle getBackButton()` — 
- `static java.awt.Rectangle getBackButtonOnLauncher()` — 
- `static int getBaseX()` — Deprecated.
- `static int getBaseY()` — Deprecated.
- `static java.awt.Rectangle getCancelLoginButton()` — 
- `static java.awt.Rectangle getCancelWorldButton()` — 
- `static java.awt.Rectangle getContinueButton()` — 
- `static java.awt.Rectangle getDisabledBackButton()` — 
- `static java.awt.Rectangle getDisconnectedBackButton()` — 
- `static java.awt.Rectangle getDobBackButton()` — 
- `static java.awt.Rectangle getExistingUserButton()` — Gets the "Existing user" button rectangle
- `static int getHopWorld()` — 
- `static int getIndex()` — Gets the current login index of the game.
- `static java.lang.String getLoginEmail()` — Gets the currently typed text in the email field of the login screen.
- `static java.lang.String getLoginPassword()` — Gets the currently typed text in the password field of the login screen.
- `static java.awt.Rectangle getMembersBackButton()` — 
- `static java.awt.Rectangle getMustAcceptTosBackButton()` — 
- `static java.awt.Rectangle getOpenWorldScreenButton()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static java.awt.Rectangle getPlayNowButton()` — 
- `static java.awt.Rectangle getPlayNowTryAgainButton()` — 
- `static java.awt.Rectangle getRememberUsernameButton()` — 
- `static RSLoginResponse getResponse()` — Gets the current login response of the login screen, based on the response text in the login screen.
- `static LoginStage getStage()` — 
- `static java.awt.Rectangle getTryAgainButton()` — 
- `static int getWorldIndex ​(int world)()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static int getWorldListColumnSize()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static java.awt.Rectangle getWorldRectangle ​(int world)()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static boolean isEnterToLogin()` — See setEnterToLogin
- `static boolean isEscToCancel()` — see setEscToCancel(boolean)
- `static boolean isNoInputLogin()` — 
- `static boolean isRememberUsername()` — 
- `static boolean isWorldScreenOpen()` — Checks if the world select screen is open
- `static RSLoginResponse login()` — Logs in to the client with the currently set Account
- `static RSLoginResponse login ​(java.lang.String email,
     java.lang.String password)()` — Logs in to the client with the given email and password
- `static RSLoginResponse login ​(org.dreambot.core.Account account)()` — Logs in to the client with the given Account
- `static boolean openWorldScreen()` — Deprecated. use WorldHopper.changeWorldDirect(World) instead
- `static void setAccount ​(org.dreambot.core.Account account)()` — 
- `static void setBaseX ​(int baseX)()` — Deprecated.
- `static void setBaseY ​(int baseY)()` — Deprecated.
- `static void setEnterToLogin ​(boolean b)()` — At the login screen you can hit enter instead of clicking the login button to open up the email/password interface
 This sets a boolean to true/false as to whether or not to use enter instead of clicking.
- `static void setEscToCancel ​(boolean b)()` — At the login screen you can hit escape instead of clicking the cancel button
- `static void setHopWorld ​(int hopWorld)()` — 
- `static void setNoInputLogin ​(boolean useSetters)()` — 
- `static void setRememberUsername ​(boolean rememberUsername)()` — 
- `static void setWorldListColumnSize ​(int worldListColumnSize)()` — Deprecated.
