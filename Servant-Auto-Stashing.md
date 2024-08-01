## Overview

This functionality allows servants to automatically deposit their gathered items into designated chests or "Mission overflow chests," ensuring players can maintain a tidy inventory without manual intervention.

## What Auto Stashing Does

### Functionality

When enabled, Auto Stashing automatically directs servants to stash their items into nearby chests upon returning from missions. This eliminates the need for players to manually retrieve items, streamlining inventory management and resource collection.

### Command Activation

To enable or disable the Auto Stashing feature, use the following command:

- **Command**: `.logistics autostashmissions`
- **Shortcut**: `.l asm`

Remember that just like conveyors, **the owner of the territory is the one who's settings will be used** to decide if servants will auto-stash. Being in a clan does not qualify. The plot owner must have it enabled in their personal settings.

## How to Use the Auto Stashing Feature

### Step-by-Step Instructions

1. **Enable Auto Stashing**: Enter the command to activate the feature:

   ```
   .logistics autostashmissions
   ```

2. **Designate Chests**: Ensure that your chests are properly labeled. For mission overflow, label them "Spoils" to receive items when no matching storage is available. You can have multiple "spoils" chests.

3. **Send Servants on Missions**: Deploy your servants to gather resources or complete tasks.

4. **Automatic Stashing**: Upon their return, servants will automatically stash their collected items into the designated chests. They will first stash similarly to .stash functionality, but if they find no matching chests, or the matching chest is full, the remainders will go to the "spoils" chests.

### Important Considerations

- **Chest Accessibility**: Servants can only stash items in chests that are accessible and designated for storage. Ensure you have enough storage space to accommodate incoming items.

- **Multiple Stashes**: You can set up multiple mission overflow chests to manage larger collections efficiently.

