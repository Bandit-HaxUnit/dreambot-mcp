# org.dreambot.api.methods.widget.helpers.ItemProcessing

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/widget/helpers/ItemProcessing.html)

This helper class makes processing / crafting / creating items easier


## Methods

- `static int getSelectedQuantity()` — This returns the currently selected quantity
- `static boolean isOpen()` — This checks if the item processing interface is open
- `static boolean make ​(int id,
    int quantity)()` — This will make the chosen item
- `static boolean make ​(java.lang.String itemName,
    int quantity)()` — This will make the chosen item
- `static boolean make ​( Filter < Item > filter,
    int quantity)()` — This will make the first matching item
- `static boolean make ​( Item item,
    int quantity)()` — This will make the chosen item
- `static boolean makeAll ​(int id)()` — This will make all of the chosen item
- `static boolean makeAll ​(java.lang.String itemName)()` — This will make all of the chosen item
- `static boolean makeAll ​( Filter < Item > filter)()` — This will make all of the first matching item
- `static boolean makeAll ​( Item item)()` — This will make all of the chosen item
- `static boolean setSelectedQuantity ​(int quantity)()` — This will set the selected quantity on the interface
