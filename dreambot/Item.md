# org.dreambot.api.wrappers.items.Item

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/wrappers/items/Item.html)

Gets the RectangleDestination for the Item.


## Methods

- ` boolean equals ​(java.lang.Object obj)()` — 
- ` java.lang.String[] getActions()` — 
- ` int getAmount()` — 
- ` org.dreambot.internal.cache.wrappers.def.ItemDefinition getComposite()` — 
- ` ContainerType getContainerType()` — 
- ` AbstractMouseDestination getDestination()` — Gets the RectangleDestination for the Item.
- ` int getDiscardableID()` — 
- ` int getDiscardableValue()` — 
- ` int getEquippedModelFemale1()` — 
- ` int getEquippedModelFemale2()` — 
- ` int getEquippedModelFemale3()` — 
- ` int getEquippedModelFemaleDialogue1()` — 
- ` int getEquippedModelFemaleDialogue2()` — 
- ` int getEquippedModelFemaleTranslationY()` — 
- ` int getEquippedModelMale1()` — 
- ` int getEquippedModelMale2()` — 
- ` int getEquippedModelMale3()` — 
- ` int getEquippedModelMaleDialog1()` — 
- ` int getEquippedModelMaleDialog2()` — 
- ` int getEquippedModelMaleDialogue1()` — 
- ` int getEquippedModelMaleDialogue2()` — 
- ` int getEquippedModelMaleTranslationY()` — 
- ` java.lang.String[] getGroundActions()` — 
- ` int getHighAlchValue()` — 
- ` int getId()` — Gets ID number of the given object.
- ` java.awt.image.BufferedImage getImage()` — 
- ` java.awt.image.BufferedImage getImageWithAmount()` — 
- ` int getInventoryModelID()` — 
- ` int getLightIntensity()` — 
- ` int getLightMagnitude()` — 
- ` int getLivePrice()` — This will get the average selling price on the GE, if available
- ` int getLowAlchValue()` — 
- ` short[] getModelRecolorOriginal()` — 
- ` short[] getModelRecolorTarget()` — 
- ` int getModelScaleX()` — 
- ` int getModelScaleY()` — 
- ` int getModelScaleZ()` — 
- ` java.lang.String getName()` — Gets the name of the given object.
- ` int getNotedItemId()` — 
- ` int getNotedItemID()` — Deprecated. see getNotedItemId()
- ` java.util.Map<java.lang.Integer,​java.lang.Object> getParams()` — 
- ` int getPlaceholderID()` — 
- ` int getPlaceholderValue()` — 
- ` short[] getReTextureToFind()` — 
- ` short[] getReTextureToReplace()` — 
- ` int getRotationLength()` — 
- ` int getRotationX()` — 
- ` int getRotationY()` — 
- ` int getRotationZ()` — 
- ` int getShiftClickIndex()` — 
- ` int getSlot()` — For Inventory items only!
- ` int[] getStackVariantID()` — 
- ` int[] getStackVariantSize()` — 
- ` int[] getSubActionIndex ​(java.lang.String... actions)()` — Gets the first parent index for a sub action found
- ` int getTeam()` — 
- ` int getTranslateX()` — 
- ` int getTranslateY()` — 
- ` int getUnnotedItemId()` — 
- ` int getUnnotedItemID()` — Deprecated. see getUnnotedItemId()
- ` int getValue()` — Base item value determined by Jagex, high/low alch is based on this value.
- ` boolean hasAction ​(java.lang.String... actions)()` — 
- ` boolean hasDefinition()` — 
- ` int hashCode()` — 
- ` boolean hasSubAction ​(java.lang.String... actions)()` — 
- ` boolean interact()` — see interact(String) with action of null
- ` boolean interact ​(java.lang.String action)()` — Interacts with this item in its respective container using the action given.
- ` boolean isMembersOnly()` — 
- ` boolean isNotable()` — 
- ` boolean isNoted()` — 
- ` boolean isPlaceholder()` — 
- ` boolean isStackable()` — 
- ` boolean isTradable()` — 
- ` boolean isValid()` — Checks to make sure the item has valid id, stack size, and name
- ` void setAmount ​(int amount)()` — 
- ` void setComposite ​(org.dreambot.internal.cache.wrappers.def.ItemDefinition composite)()` — 
- ` void setDestination ​( RectangleDestination destination)()` — Manually sets the destination for this item.
- ` java.lang.String toString()` — 
- ` boolean useOn ​(int id)()` — Uses this item on another item Note: this item MUST be an inventory item for this method to work
- ` boolean useOn ​(java.lang.String name)()` — Uses this item on another item Note: this item MUST be an inventory item for this method to work
- ` boolean useOn ​( Filter < Item > filter)()` — Uses this item on another item Note: this item MUST be an inventory item for this method to work
- ` boolean useOn ​( Entity entity)()` — Uses this item on an entity Note: this item MUST be an inventory item for this method to work
- ` boolean useOn ​( Item item)()` — Uses this item on another item Note: both items MUST be inventory items for this method to work
