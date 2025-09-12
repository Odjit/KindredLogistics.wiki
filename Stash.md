_**Note:**_ **`.stash`** is always enabled. **sortstash** is disabled by default, and must be enabled for use.

# The `.stash` Command

### What It Does

The **`.stash`** command sends all items from a player’s inventory, *excluding those in the hotbar*, to chests that contain matches to the item type within the player’s territory. This is particularly useful for players looking to declutter their inventory without manually transferring each item. It will only stash to the territory the player is currently standing in, *if* that territory is their own or an allied (clan) territory. It is not dictated by distance, so neighboring allied territories will not accidently stash into one another.

### How to Use .stash

- **Command**: Simply type `.stash` in the chat to execute the command.
- **Requirements**: The player must either own the chests or have allyship to those chests in order for items to be stashed successfully.

### Example Usage

1. Type `.stash` and press Enter.
2. All items (except those on your hotbar) will be sent to their respective chests in the territory.

### Excluding Chests

Players can prevent specific chests from receiving items by naming them with two single apostrophes at the end. For example, a chest named `IronOre''` will not receive any iron ore from the stash command.

### What chests are deliberately ignored during player stashing

These chest names are skipped during the “match existing stacks” pass so they do not compete with your organized storage (unless also marked as a receiver so that the conveyor system will interact.):

* Chests whose name contains **`salvage`**. These are reserved for Auto Salvage to feed a Devourer.
* Chests whose name contains **`spoils`**. These are reserved for the remainders from servant missions only.
* Chests whose name contains **`overflow`**. These are reserved as Overflow only.
* Any chest whose name **ends with** `''` (two single quotes). This is an opt out from logistics scans (unless also an overflow).

## Safety gates (when stashing is blocked)

Emptying is refused if any of these are true:

* You are **outside a territory**.
* You are **dead** or **downed**.
* The castle heart for that territory is **not allied** with you.
* The heart is in an **active event** (for example attacked).
* You are **in PvP combat**.

# The Sortstash Setting

### What It Does

The **sortstash** feature enables players to toggle their personal ability to use the sort button within their inventory to stash items automatically. This adds convenience and speed to the process of managing inventory.

### How to Use sortstash

- **Command**: Use `.logistics sortstash` to enable or disable this feature.
- **Shortcut**: The shortcut for this command is `.l ss`.

### Example Usage

1. Open your inventory.
2. Click the sort button twice to trigger stashing. This will, however, 'sort' your personal inventory at the same time.
3. Items will be sent to the respective chests based on type, similar to using the `.stash` command.

### Enabling and Disabling

Players can toggle the sortstash feature on or off using the command:
- To **enable**: `.logistics sortstash`
- To **disable**: Run the same command again to turn it off.


