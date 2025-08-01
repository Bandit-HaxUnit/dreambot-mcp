# org.dreambot.api.methods.widget.helpers.Smithing

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/widget/helpers/Smithing.html)

This helper class makes smithing items easier


## Methods

- `static boolean canMake ​(int id)()` — This will check if you can make at least one of the chosen item
- `static boolean canMake ​(java.lang.String itemName)()` — This will check if you can make at least one of the chosen item
- `static boolean canMake ​( Filter < Item > filter)()` — This will check if you can make at least one of the chosen item
- `static boolean canMake ​( Item item)()` — This will check if you can make at least one of the chosen item
- `static int getSelectedQuantity()` — This returns the currently selected quantity
- `static boolean isOpen()` — This checks if the smithing interface is open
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
