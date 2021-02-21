**Index:**  
- [Support Plugins](#Support-Plugins)
- [Placeholders](#Placeholders)
  - [Player](#Player)
  - [Other](#Other)
  - [Target](#Target)
  - [Custom](#Custom)
  - [EntityPlus](#EntityPlus)
  - [PlayerdataPlus](#PlayerdataPlus)
- [Prompt](#Prompt)
  - [Slot](#Slot)
***
## Support plugins
Plugin | Description
--- | ---
[PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | To get more placeholders.
[PlayerPoints](https://dev.bukkit.org/projects/playerpoints) | Give and take points from players.
***
## Placeholders
### General

Placeholder | Target | Description | Example
--- | :---: | --- | :---:
%TARGET% | player(offline), target, entity, item, block | The target name. | Momocraft
%TARGET_display_name% | player, target, entity, item | | §c§lZombie King
%TARGET_uuid% | player(offline), target, entity | | f11915de-e889-3fd8-b79a-71ba4ffe919b
%TARGET_last_login% | player(offline), target  | | f11915de-e889-3fd8-b79a-71ba4ffe919b
%TARGET_world% | player, target, entity, block, location | | world
%TARGET_loc% | player, target, entity, block, location | | 100, 80, 100
%TARGET_loc_x% | player, target, entity, block, location | | 100
%TARGET_loc_y% | player, target, entity, block, location | | 80
%TARGET_loc_z% | player, target, entity, block, location | | 100
%TARGET_loc_x_NUMBER% | player, target, entity, block, location |The coordinate of x and offset value. | 95
%TARGET_loc_y_NUMBER% | player, target, entity, block, location |The coordinate of y and offset value. | 75
%TARGET_loc_z_NUMBER% | player, target, entity, block, location |The coordinate of z and offset value. | 105
%TARGET_boimes% | player, target, entity, block , location | | DESERT
%TARGET_time% | player, target, entity, block , location | The world time. | 23850
%TARGET_liquid% | player, target, entity, block, location | The location is in liquid or not. | true
%TARGET_cave% | player, target, entity, block, location | The location is in cave or not. Searching radius: 3 blocks | true
%TARGET_residence% | player, target, entity, Block, location | The location's [residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/) name. | spawn
%TARGET_inventory_SLOT% | player, target, entity, inventory | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | DIAMOND_SWORD
%TARGET_inventory_SLOT_display_name% | player, target, entity, inventory | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | &e&lExcalibur
%TARGET_flying% | player, target | true
%TARGET_sneaking% | player, target | true
%TARGET_money% | player, target | The money of player has. | 1000
%TARGET_points% | player, target | The [points](https://dev.bukkit.org/projects/playerpoints) of player has. | 100

***
### Other
Other | Description | Example
--- | --- | :---:
%server_name%| To get name of server. | lobby
%localtime_time% | To get the local time. | 2020/08/08 12:30:00
%random_number%NUMBER%| To get a random number.	| 1120
%random_player% | To get a random online player. | AllBye
%random_player_except%player1,player2% | To get a random online player except for the players. | Momocraft
***
### Target
Placeholder | Type | Description | Example
--- | :---: | --- | :---:
%target_flying% | | true
%target_sneaking% | | true
%target_inventory_SLOT% | Player, Inventory, Horse, Llama, etc. | The target's inventory [slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | true
%target_money% |  Player | | 1000
%target_points% | Player | The [points](https://dev.bukkit.org/projects/playerpoints) of player has. | 100
***
### Custom
`Comparator: ">", "<", "=", ">=", "<=", "!>", "!="...`  
`Or: "{|}"`  
`And: "{&}"`
```
$calculate: ...$
$condition: ..., value$
$condition: ..., value1{false}value2$
$condition: ..., {true}value1{false}value2$
$condition: ..., {false}value$
```

| Example | Input | Output |
| --- | :---: | :---: |
| $calculate: (%amount%/(9+1)*10)%10$ | %amount%=11 | 1
| $condition: %server_name%=survival, {true}&a&lSurvival{false}%server_name%$ | %server_name%=survival | &a&lSurvival
| $condition: %server_name%=lobby, {true}true{false}false$ | %server_name%=lobby2 | false
| $condition: %server_name%=lobby, {false}false$ | %server_name%=lobby | 
| $condition: %server_name%=lobby{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| $condition: %server_name%=lobby{&}%random_number%2%=1{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| $condition: %server_name%=lobby{2}%server_name%=survival, {true}&c&lLobby{true2}&a&lSurvival{false}%server_name%$ | %server_name%=survival | &a&lSurvival
***
### EntityPlus
EntityPlus | Description | Example
--- | --- | :---:
%entity%| To get the type of entity or spawner. | ZOMBIE
%entity_display_name% | To get the display name of this entity or spawner. | Zombie
%new_entity% | To get the type of new entity or spawner. | ZOMBIE
%new_entity_display_name% | To get the display name of the new entity. | Zombie
%targets% | To get the nearby players' names. | Momocraft, AllBye, hunagge0513
***
### PlayerdataPlus
PlayerdataPlus | Description | Example
--- | --- | :---:
%nick%| To get the input nick of player. | Momo
%color% | To get color code of nick. | a
***
## Prompt
### Slot  

Slot type | Description | Values  
--- | :---: | :---:
Inventory | ⬈ | 0 ~ 35
Equipment |  | HEAD, CHEST, LEGS, FEET, HAND, OFF_HAND
Craft Table... | ⬈ | 0 ~ 3
Anvil... | ➞ | 0 ~ 2
Horse, Llama... |  | 0
