# Commands
## Backpack command
### Usage
The backpack command can be used to lock, unlock or block individual backpack extensions of the backpack.\
The command can only be used by server operators.

### Unlocking extensions
If a backpack extension that a player has not yet unlocked, is unlocked by the command, he can use it from then on.

### Locking extensions
When a backpack extension that a player has already unlocked is locked again,\
the player must unlock it again by crafting the corresponding block.

### Blocking extensions
When an extension is blocked, it is no longer accessible to the player,\
and the player can no longer unlock it by crafting the corresponding block.

### Syntax
The syntax of the command is as follows:
>/backpack extension \<player> <*|extension> <blocked|locked|unlocked>

**Player**: The player for which the changes come into force, the command only supports one player.\
**Extension**: The backpack extension whose status should be changed, if '*' is used all extensions will be changed at once.\
**State**: The status to be changed to. Omitting the status will output the current status of the backpack extension.

## Tooltip command
### Usage
The tooltip command can be used to enable or disable the advanced tooltip for the item modifiers.

### Syntax
The syntax of the command is as follows:
> /tooltip <disable|enable>
