## Editing In Game
Runes can be edited or removed directly in-game using commands

### Edit runes

`/runes edit [rune_name] [category] [add/edit/remove] [block/tag/enchantment] (<min> <max>)`

### Example
Add lanterns to the Village Rune, where each lantern provides 5 Runic Resonance with a maximum contribution of 20:

```/runes edit village blocks add "minecraft:lantern" 5 20```


Add all fence gates to the Village Rune, where each fence gate provides 5 Runic Resonance with a maximum contribution of 10:

```/runes edit village block_tags add "#minecraft:fence_gates" 5 10```

Parameters
* rune_name – Automatically generated from the rune's ID.
* category – One of blocks, block_tags, or enchantments.
* add/edit/remove – Defines the operation to perform.
* block/tag/enchantment – The target entry to modify.
* min/max – Only applicable when adding or editing blocks or tags:
* * min – Runic Resonance provided per block.
* * max – Maximum Runic Resonance obtainable from that block or tag.

### Remove runes
`runes remove [rune_name]`


## Editing Through JSON Files
Navigate to: 
`~/config/truly_enchanting/runes` 

This folder contains all rune definitions. You can modify existing runes, remove them, or create entirely new ones.

After making changes, either run:

`/runes reload`

or restart the game to apply the changes.

### JSON Properties
* id – Must match the file name. The rune's display name is generated from this ID.
* color – The rune's theme color (hex value).
* enchantments – Enchantments unlocked by the rune. Modded enchantments are supported.
* blocks – Defines the rune's block palette.
* min – Runic Resonance provided per block.
* max – Maximum Runic Resonance obtainable from that block.
* block_tags – Functions the same as blocks, but applies to entire block tags.
* loot – Defines which loot tables can generate the rune.
* chance – The chance for the rune to appear.
* trade – Defines whether the rune can be obtained through villager trades.
* profession – Villager profession offering the trade.
* level – Required villager level.
* max_uses – Despite its name, this value currently defines the rune's price.

### Adding and Removing Runes

To remove a rune, simply delete its JSON file.

To create a new rune, copy an existing JSON file, rename it, and adjust its values as needed.

Restoring Default Runes

To restore the default rune set, delete the entire runes folder and restart the game. The folder and all default rune definitions will be regenerated automatically.


## Multiplayer Information

Changes are written only to the server's configuration files. Your local files remain unchanged, and the modifications apply only to that specific server instance.
