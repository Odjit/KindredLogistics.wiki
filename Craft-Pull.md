## What the CraftPull System Does

### Functionality

The **CraftPull** system enables players to pull items from their chests into their inventories from **crafting stations** automatically. When a player is at a **crafting station**, they can right-click on a recipe to retrieve the required ingredients if they are available in the connected chests. You can queue up multiple crafts by continuing to right click before choosing to craft. This significantly reduces the time spent on inventory management during crafting activities. Connected chests are chests located in the same territory that the player is in, and are accessible by the player. **Note**: Jewelcrafting station currently cannot craftpull.

### Command Activation

To use the CraftPull feature, players must ensure the command is enabled:

- **Command**: `.logistics craftpull`
- **Shortcut**: `.l cr`

### Example Usage 1

1. **Open a Crafting Station**: Access any crafting station in the game.
2. **Select a Recipe**: Choose the recipe you wish to craft.
3. **Right-Click the Recipe**: If CraftPull is enabled and the required items are available in your chests, the ingredients will be pulled automatically into your inventory.
4. **Large batch Crafting**: If you want to have multiples of a recipe made, repeatedly right-click on the potion recipe to pull multiple batches of ingredients from your chests before starting the crafting process.

### Example Usage 2
1. **Open your Inventory**: Items must be in your inventory to be eligible for repair.
2. **Repair the Item**: Use your middle mouse button (or whatever you've assigned) on the item to initiate a repair pull
3. **It repairs!**: If in your chests you have all the mats, the mod will automatically pull them to your inventory and repair the item in one click.

### Important Considerations

- **Item Availability**: CraftPull will only work if the required items are available in the connected chests. If the items are not present, the command will not retrieve them.

- **Permissions**: Players must have ownership or allyship status with the chests to use CraftPull.
- **Correct Station**: Reminder that it will only work at CRAFTING stations, and not REFINING ones. Jewelcrafting is also currently unable to craft pull.

## Additional Features

### Last Item Control / DontPullLast

Players can also manage whether the last item of a specific type can be pulled during crafting:

- **Command**: `.logistics dontpulllast`
- **Shortcut**: `.l dpl`

When this feature is enabled, players can prevent the system from pulling the last remaining item of any type, which is useful for maintaining certain resources in chests for matching use with `.stash`. Keep this in mind for attempting to pull a single weapon for upgrading- it won't come if its the only weapon of its type with dontpulllast enabled.