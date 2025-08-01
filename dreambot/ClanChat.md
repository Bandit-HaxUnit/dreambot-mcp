# org.dreambot.api.methods.clan.chat.ClanChat

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/clan/chat/ClanChat.html)

Gets a list of the clan members in your chat


## Methods

- `static java.util.List< ClanChatMember > getMembers()` — Gets a list of the clan members in your chat
- `static java.lang.String getName()` — Gets clan chat name
- `static java.lang.String getOwner()` — Gets clan chat owner's name
- `static ClanChatTab getSelected()` — Gets the currently selected ClanChatTab, Clan Tab open/closed is irrelevant
- `static int getSize()` — Gets the current size of the clan chat
- `static boolean inChat()` — Checks whether you're in any clan chat
- `static boolean inChat ​(java.lang.String name)()` — Checks whether you're in a given clan chat
 Names are formatted to replace all non-alphabetical/numerical characters with spaces
- `static boolean isOpen ​( ClanChatTab tab)()` — Checks to see if a given clan chat tab is currently open, including checking the clan tab itself
- `static boolean join ​(java.lang.String clanChat)()` — Joins a clan chat specified by the name
 If you're already in a chat but not the specified chat, it will leave your current chat
- `static boolean leave()` — Leaves the current clan chat you're in
- `static boolean openChatTab ​( ClanChatTab tab)()` — Opens a given clan chat tab
