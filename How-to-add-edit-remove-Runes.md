## In Game
In Game you can edit and remove runes via command.

### Edit runes

`/runes edit [rune_name] [category] [add/edit/remove] [block/tag/enchantment] (<min> <max>)`

* rune_name is automatically generated based on the existing runes
* category can be either "blocks", "block_tags" or "enchantments"
* add/edit/remove defines if you want to add, edit or remove something in the given category
* block/tag/enchantment requires you to specify what exactly in the category you want to modify
* min/max can only be set if you add a block. And it defines:
* * <min> the power given per block
* * <max> the max power you can obtain from that block/tag

### Remove runes
`runes remove [rune_name]`


## Through Jsons
Navigate to `~/config/truly_enchanting/runes` to find the rune definitions. Here you can change existing runes, delete them or add new ones.

After all changes done, run the `/runes reload` command to apply the changes during run time or restart the game

Additional information:
* "id" has to match the files name. It also dynamically generates the runes name based on the id/file name.
* "color" defines the theme of the rune (hex code only).
* "enchantments" defines the enchantments that can be unlocked. Modded Enchantments are supported.
* "blocks" define the block pallet to unlock the enchantments. 
* * min sets the power per block
* * max the maximum acquirable power per block
* "block_tags" same like blocks, just for tags (multiple blocks)
* "loot" defines in which loot chests runes can be found in
* * "chance" defines the odds to generate it in the given loot chests
* "trade" defines if the runes is obtainable through villager  trades
* * "profession" defines which villager profession can trade the rune
* * "level" defines in which level the villager can unlock the rune trade
* * "max_uses" is wrong labeled. It defines the price of the rune

If you want to remove a rune just remove the json. If you want to add a rune just copy paste an existing json and do the desired changes.

If you want to get back to the default settings, remove the "runes" folder and restart the game. It will re-generate the default runes.


## Singleplayer / Multiplayer Information

If you edit runes via command in Singleplayer, you change the jsons on your local files. If you do it on the server, your local files stay untouched and those on the server are edited instead. Singleplayer changes will be shared across all worlds you create, while the Multiplayer changes are bond to that one instance.
