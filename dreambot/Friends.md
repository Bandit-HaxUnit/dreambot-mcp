# org.dreambot.api.methods.friend.Friends

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/friend/Friends.html)

Adds a given name to your friend's list


## Methods

- `static boolean addFriend ​(java.lang.String playerName)()` — Adds a given name to your friend's list
- `static boolean addFriend ​( Player player)()` — Adds a Player to your friend's list
 See addFriend(String)
- `static java.util.List< Friend > all()` — Gets a list of your friends
- `static boolean deleteFriend ​(java.lang.String playerName)()` — Removes a player from your friends list based on player name
- `static boolean deleteFriend ​( Friend friend)()` — Removes a Friend from your friends list
- `static Friend get ​(java.lang.String playerName)()` — Gets a Friend in your friend list based on player name
 Auto formats all names checked
 Looks for both current and previous names of the Friend
- `static Friend getFriend ​(java.lang.String playerName)()` — Deprecated. see get(String)
- `static Friend [] getFriends()` — Deprecated.
- `static Friends getFriendsInstance()` — Deprecated. no longer used.
- `static int getFriendsSize()` — Deprecated. see getSize()
- `static int getSize()` — Gets the size of your friends list
- `static boolean haveFriend ​(java.lang.String playerName)()` — Checks if a player's name is inside of your friends list
 Auto formats non-alphabetical/numerical characters to spaces
 Checks both current and previous names on the Friend
- `static boolean isFriendsSelected()` — Checks whether Friends tab type is selected instead of Ignored
- `static boolean sendMessage ​(java.lang.String playerName,
           java.lang.String message)()` — Sends a message to a friend
- `static boolean swapToFriends()` — Swaps to the friend specific tab instead of the ignored tab
