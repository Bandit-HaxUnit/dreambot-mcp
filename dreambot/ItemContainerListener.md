# org.dreambot.api.script.listener.ItemContainerListener

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/listener/ItemContainerListener.html)

Item container listener, holds events for Inventory, Bank, and Equipment.


## Methods

- `default void onBankItemAdded ​( Item item)()` — A new item is added
- `default void onBankItemChanged ​( Item incoming, Item existing)()` — Item changed is when the item that is changing is the same ID but different stack sizes
- `default void onBankItemRemoved ​( Item item)()` — An Item is removed
- `default void onBankItemSwapped ​( Item incoming, Item outgoing)()` — An item is being swapped out with another item
- `default void onEquipmentItemAdded ​( Item item)()` — A new item is added
- `default void onEquipmentItemChanged ​( Item incoming, Item existing)()` — Item changed is when the item that is changing is the same ID but different stack sizes
- `default void onEquipmentItemRemoved ​( Item item)()` — An Item is removed
- `default void onEquipmentItemSwapped ​( Item incoming, Item outgoing)()` — An item is being swapped out with another item
- `default void onInventoryItemAdded ​( Item item)()` — A new item is added
- `default void onInventoryItemChanged ​( Item incoming, Item existing)()` — Item changed is when the item that is changing is the same ID but different stack sizes
- `default void onInventoryItemRemoved ​( Item item)()` — An Item is removed
- `default void onInventoryItemSwapped ​( Item incoming, Item outgoing)()` — An item is being swapped out with another item
- `default void onLootBagItemAdded ​( Item item)()` — An item is being added to the looting bag interface
 Only gets fired when you check/view looting bag
- `default void onLootBagItemRemoved ​( Item item)()` — 
- `default void onLootBagItemUpdated ​( Item incoming, Item existing)()` — 
