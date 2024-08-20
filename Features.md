# Features
## Inventory
### Slots
The backpack has 873 main slots that serve as a storage.\
54 slots are displayed by default, the other slots can be accessed by moving the scroll bar.

### Vanilla slots
In the inventory of the backpack the vanilla armor and offhand slot are accessible.

### Additional slots
The backpack also has 3 tool compartments that can only accommodate tools.\
The tools can be accessed directly without opening the backpack,\
see the tool swapping section in usage for more detailed information.

## Usage
### Open backpack
The backpack can be opened and closed default by the key 'B'.

### Tool swapping
If the item in your main hand is not empty, you can cycle through the tool slots by pressing 'N'.\
The items in the tool slots are moved as follows:
1. From upper tool slot into the middle tool slot
2. From middle tool slot into the lower tool slot
3. From lower tool slot into the selected hotbar slot
4. From selected hotbar slot into the upper tool slot

It is also possible to cycle through the tools in the tool slots with the mouse wheel.\
Here you need to press the sneak button and move the mouse wheel up or down.\
When the mouse wheel is moved upwards, the tools are swapped against the cycle described above.\
When the mouse wheel is moved downwards, the tools are swapped in the cycle described above.\

If you want to get a tool directly from one slot you can press the key defined for it.\
The default keys are:
* 'G' for the upper tool slot
* 'H' for the middle tool slot
* 'J' for the lower tool slot

## Extensions
There are 8 extensions.\
Each extension must be unlocked by craftening the corresponding block.\
Extensions can also be blocked by the server administrator, in this case no unlocking is possible.\
The following extensions are available:
* Crafting table
* Furnace (include normal furnace, blast furnace and the smoker)
* Anvil (no name editing possible)
* Enchantment table
* Stonecutter
* Brewing stand
* Grindstone
* Smithing table

## Item modifiers
The item modifiers can be used to filter the items, sort them or search for an item.

### Item filters
The item filters can be used to filter the items in the storage slots of the backpack,\
when a filter is active, only the items that match the filter are displayed.\
The following item filters can be used:
* **None Filter**\
All items are displayed.
* **Stackable Filter**\
Only items that are stackable are displayed.
* **None Stackable Filter**\
Only items that are not stackable are displayed.
* **Max Count Filter**\
Only items that have the maximum stack size are displayed.
* **Enchantable Filter**\
Only items that can be enchanted are displayed.
* **Enchanted Filter**\
Only items that are enchanted are displayed.
* **Damageable Filter**\
Only items that can be damaged are displayed.
* **Damaged Filter**\
Only items that are damaged are displayed.
* **Edible Filter (Merged in 1.21 with 'Food Filter')**\
Only items that are edible are displayed.
* **Repairable Filter (Removed in 1.21, will return in 1.21.2 or 1.21.3)**\
Only items that can be repaired are displayed.
* **Fire Resistant Filter**\
Only items that are resistant to fire are displayed.
* **Food Filter**\
Only food is displayed.
* **Weapon Filter**\
Only weapons are displayed.
* **Tool Filter**\
Only tools are displayed.
* **Armor Filter**\
Only armor is displayed.

The following item filters are default filters they are applied when using the search bar,\
it is not possible to disable them, as they run in the background. However, you can apply an additional filter.
* **Name Filter**\
Only items that match the search term will be displayed.
* **Namespace Filter**\
Only items are displayed whose namespace corresponds the entered search term.
* **Tag Filter**\
Only items that are subordinate the entered tag are displayed.
* **Count Filter**\
Only items that correspond to the entered number are displayed.

### Item sorters
The item sorters can be used to sort the items in the storage slots of the backpack,\
when a sorter is active, the item ordering will be changed based on it.
The following item sorters can be used:
* **No Sorter**\
All items are displayed in the normal order.
* **Alphabetical Sorter**\
The items are sorted alphabetically.
* **Count Downwards Sorter**\
The items are sorted by the stack size.\
The item with the largest stack size comes first.
* **Count Upwards Sorter**\
The items are sorted by the stack size.\
The item with the smallest stack size comes first.

The following item sorters are default sorters they are applied when using the search bar,\
it is not possible to disable them and you cannot apply any other sorter.
* **Name Sorter**\
The items are sorted by the search term.\
The item that most matches the search term comes first.
* **Namespace Sorter**\
The items are sorted by the searched namespace.
* **Tag Sorter**\
The items are sorted by the searched tag.
* **Count Sorter**\
The items are sorted by the searched count.
### Searchbar
The search bar can be used to search for an item, simply enter the name of the item into the search bar.\
If you enter a number that is greater than 0 and less than or equal to 64,\
the system searches for items that have exactly this stack size.\
If you enter '@' as a prefix, you can search for items in a specific namespace.\
It is also possible to use a '#' as a prefix then the system searches for items that are subordinate in the entered tag.

### Item merger
The item merger can be used, to stack all items in the storage slots of the backpack,\
that do not match the maximum stack size of the item, with other items that also do not match the maximum stack size.\
Furthermore, empty slots between items are filled.\
The item merge can only be used if no item filter and no item sorter is active.
