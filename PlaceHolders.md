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
### Player
> If the player is offline, the placeholder of player without "(offline)" will return nothing.  

Placeholder | Target | Description | Example
--- | :---: | --- | :---:
%TARGET_last_login% | player(offline) | Gets the last date and time that this player was witnessed on this server. | 
%TARGET_has_played% | player(offline) | | false
%TARGET_flying% | player | | true
%TARGET_sneaking% | player | | true
%TARGET_money% | player(offline) | The money of player has. | 1000
%TARGET_points% | player(offline) | The [points](https://dev.bukkit.org/projects/playerpoints) of player has. | 100
***
### General
> > If the player is offline, the placeholder of player without "(offline)" will return nothing.  

Placeholder | Target | Description | Example
--- | :---: | --- | :---:
%**TARGET**% | player(offline), entity, item, block, item, material | The target name. | Momocraft
%*TARGET*_type% | entity, item, block, item, material | The target type. | Momocraft
%`TARGET`_type_local% | entity, block, item, material | The the local language of target type. | Momocraft
%TARGET_display_name% | player, entity, item | | §c§lZombie King
%TARGET_has_custom_name% | player, entity, item | | true
%TARGET_amount% | item | | 64
%TARGET_max_stack% | item, material | | 16
%TARGET_uuid% | player(offline), entity | | f11915de-e889-3fd8-b79a-71ba4ffe919b
%TARGET_world% | player, entity, block, location | | world
%TARGET_loc% | player, entity, block, location | | 100, 80, 100
%TARGET_loc_x% | player, entity, block, location | | 100
%TARGET_loc_y% | player, entity, block, location | | 80
%TARGET_loc_z% | player, entity, block, location | | 100
%TARGET_loc_x_NUMBER% | player, entity, block, location |The coordinate of x and offset value. | 101
%`TARGET`_loc_y_`NUMBER`% | player, entity, block, location |The coordinate of y and offset value. | 81
%`TARGET`_loc_z_`NUMBER`% | player, entity, block, location |The coordinate of z and offset value. | 101
%`Target`_nearby%%`players`%`RADIUS`% | player, entity, block, location | | Momocraft, AllBye
%TARGET_nearby_name%entities%all%RADIUS% | player, entity, block, location | | Momocraft, §c§lZombie King, CREEPER
%TARGET_nearby_type%entities%all%RADIUS% | player, entity, block, location | | Momocraft, §c§lZombie King, CREEPER
%TARGET_nearby_type%blocks%all%RADIUS% | player, entity, block, location | | STONEx2, DIRT
%TARGET_nearby_name%TYPE%GROUP_RADIUS% | player, entity, block, location | The groups from CorePlus/group.yml. | STONEx43, DIRTx5
%TARGET_nearby_type%TYPE%GROUP_RADIUS% | player, entity, block, location | The groups from CorePlus/group.yml. | STONEx43, DIRTx5
%TARGET_world_time% | player, entity, block, location | The world time. | 23850
%TARGET_boimes% | player, entity, block, location | | DESERT
%TARGET_light% | player, entity, block, location | Mobs spawn: ">8", Crop grow: ">9", Ice melts: ">12". More information: [Light](https://minecraft.gamepedia.com/Light) | 15
%TARGET_liquid% | player, entity, block, location | The location is in liquid or not. | true
%TARGET_solid% | player, entity, block, location | The location is in solid or not. | false
%TARGET_cave% | player, entity, block, location | The location is in cave or not. Searching radius: 3 blocks | true
%TARGET_residence% | player, entity, block, location | The location's [residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/) name. | spawn
%TARGET_in_residence% | player, entity, block, location | The location's [residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/) name. | true
%TARGET_inv_SLOT% | player, entity, block | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | DIAMOND_SWORD
%TARGET_inv_SLOT_display_name% | player, entity, block | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | &e&lExcalibur
***
### Other
Placeholder | Description | Example
--- | --- | :---:
%server_name% | To get name of server. | lobby
%localtime_time% | To get the local time. | 2020/08/08 12:30:00
%random_number%NUMBER% | To get a random number.	| 1120
%random_player% | To get a random online player. | AllBye
%random_player_except%player1,player2% | To get a random online player except for some players. | Momocraft
***
### Custom
`Comparator: ">", "<", "=", ">=", "<=", "!>", "!="...`  
`Condition: "or: {|}", "and: {&}"
`Space: "{s}"`
`Empty: "{e}"`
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

Placeholder | Description | Example
--- | --- | :---:
%entity%| To get the type of entity or spawner. | ZOMBIE
%entity_display_name% | To get the display name of this entity or spawner. | Zombie
%new_entity% | To get the type of new entity or spawner. | ZOMBIE
%new_entity_display_name% | To get the display name of the new entity. | Zombie
%targets% | To get the nearby players' names. | Momocraft, AllBye, hunagge0513
***
### PlayerdataPlus

Placeholder| Description | Example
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
