# org.dreambot.api.methods.container.general.ItemContainer

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/general/ItemContainer.html)

ItemContainer node, contains a list of items
 Examples of ItemContainers are Bank, Inventory, Equipment
 Known ID's can be found at ItemContainerId This will not set Item.getDestination() when building the items


## Methods

- ` int getContainerId()` — 
- `java.util.List< Item > getItems()` — Gets the items in this item container
 Does not add empty slots to the list
 Does not set item destinations
