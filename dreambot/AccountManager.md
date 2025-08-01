# org.dreambot.api.utilities.AccountManager

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/utilities/AccountManager.html)

Adds an account with the given nickname, username, and password.


## Methods

- `static boolean addAccount ​(java.lang.String nickname,
          java.lang.String username,
          java.lang.String password)()` — Adds an account with the given nickname, username, and password.
- `static boolean addAccount ​(java.lang.String nickname,
          java.lang.String username,
          java.lang.String password,
          java.lang.String pin,
          java.lang.String totp)()` — Adds an account with the given nickname, username, password, bank pin, and totp key
- `static boolean addAccount ​(java.lang.String nickname,
          java.lang.String username,
          java.lang.String password,
          java.lang.String pin,
          java.lang.String totp,
          java.lang.String characterID,
          java.lang.String sessionID)()` — Adds an account with the given nickname, username, password, bank pin, and totp key
- `static boolean bulkImportAccounts ​(java.io.File file)()` — Bulk imports accounts from a file
 Formats accepted:
 JSON:

 {"accounts":[
 {"nickname":"Account1", "username":" [email protected] ", "password":"password1234", "pin":"1234", "totp":"totp key"},
 {"nickname":"Account1", "username":" [email protected] ", "password":"password1234", "pin":"1234"},
 {"nickname":"Account1", "username":" [email protected] ", "password":"password1234", "totp":"totp key"},
 {"nickname":"Account1", "username":" [email protected] ", "password":"password1234"},
 {"username":" [email protected] ", "password":"password1234", "pin":"1234", "totp":"totp key"},
 {"username":" [email protected] ", "password":"password1234", "pin":"1234"},
 {"username":" [email protected] ", "password":"password1234", "totp":"totp key"},
 {"username":" [email protected] ", "password":"password1234"}
 ]}
 order agnostic
 nickname optional: defaults to username
 pin optional: defaults to empty
 totp optional: defaults to empty

 Colon Delimited: [email protected] :password1234
 Account1: [email protected] :password1234
 Account1: [email protected] :password1234:1234
 Account1: [email protected] :password1234:1234:totp key
 Account1: [email protected] :password1234::totp key
 Given only username:password results in nickname defaulting to username
- `static boolean containsAccount ​(java.lang.String nickname)()` — Checks if the client has an account with the supplied nickname
- `static boolean containsAccountWithEmail ​(java.lang.String email)()` — Checks if the client has an account with the supplied email
- `static boolean deleteAccount ​(java.lang.String nickname)()` — Removes the account with the specified nickname from the accounts list.
- `static java.lang.String getAccountBankPin()` — Gets the currently selected account's bank pin
- `static java.lang.String getAccountHash()` — Hashes the selected account's username, which is allowed in SDN scripts (unlike getUsername)
- `static java.lang.String getAccountNickname()` — Gets the currently selected account's nickname
- `static java.lang.String getAccountTOTPKey()` — Gets the currently selected account's TOTP key
- `static java.lang.String getAccountUsername()` — 
- `static java.util.List<java.lang.String> getAll()` — Gets a list of all account nicknames
- `static boolean hasPin ​(java.lang.String nickname)()` — Checks if the account matching the given nickname has a bank pin value set
- `static boolean isBanned ​(java.lang.String nickname)()` — Checks if the account matching the given nickname is set to banned
- `static boolean isLegacyAccount()` — Checks if the current account is a legacy account
- `static boolean setAccount ​(java.lang.String nickname)()` — Sets the currently selected account based on nickname
- `static boolean updateAccount ​(java.lang.String nickname,
             java.lang.String username,
             java.lang.String password,
             java.lang.String pin,
             java.lang.String totp)()` — Updates an account based on the given username
 If an account does not yet exist for this username, a new one will be added
- `static boolean updateAccount ​(java.lang.String nickname,
             java.lang.String username,
             java.lang.String password,
             java.lang.String pin,
             java.lang.String totp,
             boolean banned)()` — Updates an account based on the given username
 If an account does not yet exist for this username, a new one will be added
- `static boolean updateAccount ​(java.lang.String nickname,
             java.lang.String username,
             java.lang.String password,
             java.lang.String pin,
             java.lang.String totp,
             boolean banned,
             java.lang.String characterID,
             java.lang.String sessionID)()` — 
- `static boolean updateBanStatus ​(java.lang.String nickname,
               boolean banned)()` — Updates the ban status on an account based on the given nickname.
