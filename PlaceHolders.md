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
%*TARGET*_last_login% | player(offline) | Gets the last date and time that this player was witnessed on this server. | 
%*TARGET*_has_played% | player(offline) | | false
%*TARGET*_flying% | player | | true
%*TARGET*_sneaking% | player | | true
%*TARGET*_money% | player(offline) | The money of player has. | 1000
%*TARGET*_points% | player(offline) | The [points](https://dev.bukkit.org/projects/playerpoints) of player has. | 100
***
### General
> > If the player is offline, the placeholder of player without "(offline)" will return nothing.  

Placeholder | Target | Description | Example
--- | :---: | --- | :---:
%*TARGET*% | player(offline), entity, item, block, item, material | The target name. | Momocraft
%*TARGET*_type% | entity, item, block, item, material | The target type. | Momocraft
%*TARGET*_type_local% | entity, block, item, material | The the local language of target type. | Momocraft
%*TARGET*_display_name% | player, entity, item | | §c§lZombie King
%*TARGET*_has_custom_name% | player, entity, item | | true
%*TARGET*_amount% | item | | 64
%*TARGET*_max_stack% | item, material | | 16
%*TARGET*_uuid% | player(offline), entity | | f11915de-e889-3fd8-b79a-71ba4ffe919b
%*TARGET*_world% | player, entity, block, location | | world
%*TARGET*_loc% | player, entity, block, location | | 100, 80, 100
%*TARGET*_loc_x% | player, entity, block, location | | 100
%*TARGET*_loc_y% | player, entity, block, location | | 80
%*TARGET*_loc_z% | player, entity, block, location | | 100
%*TARGET*_loc_x%*NUMBER*% | player, entity, block, location |The coordinate of x and offset value. | 101
%*TARGET*_loc_y%*NUMBER*% | player, entity, block, location |The coordinate of y and offset value. | 81
%*TARGET*_loc_z%*NUMBER*% | player, entity, block, location |The coordinate of z and offset value. | 101
%*TARGET*_nearby_players_name%*RADIUS*% | player, entity, block, location | | Momocraft, AllBye
%*TARGET*_nearby_players_display_name%*RADIUS*% | player, entity, block, location | | Momocraft, AllBye
%*TARGET*_nearby%*TYPE*%*NAME/TYPE*%*GROUP*%*RADIUS*% | player, entity, block, location | Getting the nearby targets' name or type. More information: [group.yml](https://github.com/momoservertw/CorePlus/wiki/groups.yml) | Momocraft, §c§lZombie King, CREEPER
%*TARGET*_world_time% | player, entity, block, location | The world time. | 23850
%*TARGET*_boimes% | player, entity, block, location | | DESERT
%*TARGET*_light% | player, entity, block, location | Mobs spawn: ">8", Crop grow: ">9", Ice melts: ">12". More information: [Light](https://minecraft.gamepedia.com/Light) | 15
%*TARGET*_liquid% | player, entity, block, location | The location is in liquid or not. | true
%*TARGET*_solid% | player, entity, block, location | The location is in solid or not. | false
%*TARGET*_cave% | player, entity, block, location | The location is in cave or not. Searching radius: 3 blocks | true
%*TARGET*_residence% | player, entity, block, location | The location's [residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/) name. | spawn
%*TARGET*_in_residence% | player, entity, block, location | The location's [residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/) name. | true
%*TARGET*_inv%*SLOT*% | player, entity, block | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | DIAMOND_SWORD
%*TARGET*\_inv_name%*SLOT*% | player, entity, block | More information: [Slot](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders#slot). | &e&lExcalibur
***
### New Target
`Comparator: ">", "<", "=", ">=", "<=", "!>", "!="...`  
`Condition: "or: {|}", "and: {&}"
`Space: "{s}"`
`Empty: "{e}"`
***
### Other
Placeholder | Description | Example
--- | --- | :---:
%server_name% | To get name of server. | lobby
%localtime_time% | To get the local time. | 2020/08/08 12:30:00
%random_number%*NUMBER*% | To get a random number.	| 1120
%random_player% | To get a random online player. | AllBye
%random_player_except%*PLAYER1,PLAYER2*% | To get a random online player except for some players. | Momocraft
***
### Custom
`Space: "{s}"`  
`Empty: "{e}"`  

#### String

Placeholder | Description | Input | Output
--- | :---: | --- | :---:
%string.replace%*VALUE*%*OLDCHAR*%*NEWCHAR*% | Returns a new string resulting from replacing all occurrences of oldChar in this string with newChar. | %string.replace%Momocraft%craft%{e}% | Momo
%string.endsWith%*VALUE*%*SUFFIX*% | Tests if this string ends with the specified suffix. | $string.endsWith: {v}Momocraft{1}craft$ | true
%string.endsWith%VALUE%SUFFIX% | Tests if this string ends with the specified suffix. | $string.endsWith: {v}Momocraft{1}craft$ | true
%string.startsWith%VALUE%prefix% | Tests if this string starts with the specified prefix. | $string.endsWith: {v}Momocraft{1}momo$ | false
%string.startsWith%VALUE%prefix%offset% | Tests if the substring of this string beginning at the specified index starts with the specified prefix. | $string.startsWith%Momocraft%omo%1% | true
%string.matches%VALUE%regex% | Tells whether or not this string matches the given regular expression. | $string.matches: Momocraft{1}[a-zA-Z]+$ | true
%string.toLowerCase%VALUE% | Converts all of the characters in this String to lower case using the rules of the given Locale. | $string.toLowerCase: Momocraft$ | MOMOCRAFT
%string.toUpperCase%VALUE% | Converts all of the characters in this String to upper case using the rules of the given Locale. | $string.toLowerCase: Momocraft$ | momocraft
%string.lengt%VALUE% | Returns the length of this string. | $string.length: Momocraft$ | 9
%string.indexO%VALUE%ch% | Returns the index within this string of the first occurrence of the specified substring. | $string.indexOf: Momocraft{1}M$ | 0
%string.lastIndexOf%VALUE%ch% | Returns the index within this string of the last occurrence of the specified character. | %string.lastIndexOf%Momocraft%t% | 8
%string.equalsIgnoreCase%VALUE{1}anotherString$ | Compares this String to another String, ignoring case considerations. | %string.equalsIgnoreCase%Momocraft%momocraft% | true
%string.contains%VALUE%s% | Returns true if and only if this string contains the specified sequence of char values. | $string.contains: Momocraft%craf$ | true
%string.charAt%VALUE%index% | Returns the char value at the specified index. An index ranges from 0 to length() - 1. | $string.charAt: Momocraft{1}m$ | 3
%string.substring%VALUE%beginIndex% | Returns a new string that is a substring of this string. | $string.substring: Momocraft{1}4$ | craft
%string.substring%VALUE%beginIndex%endIndex% | Returns a new string that is a substring of this string. | $string.substring%Momocraft%5%%string.length%Momocraft$% | craft
%string.split%VALUE%regex% | Splits this string around matches of the given regular expression. | $string.split: 1+2+3{1}+$ | 123
%string.split%VALUE%regex%limit% | Splits this string around matches of the given regular expression. | $string.split: 1+2+3{1}+{2}2$ | 12

#### JavaScript

Placeholder | Description | Example | Input | Output
--- | :---: | --- | :---: | :---:
%js%FORMULA% | Calculation formula. | %js%(%AMOUNT%/(9+1)*10)%10% | %AMOUNT%=11 | 1
%js%SCRIPT% | Execution script. | %js%"var input='%VALUE%';" + "var output ='' ;" + "for (i = 0; i <= input.length; i++) { " + " output = input.charAt(i) + output" + "}"% | %VALUE%=abcdefg | gfedcba

#### Condition

Placeholder | Description
--- | :---:
%if%...%trueValue% | The placeholder will be "trueValue" if the condition "..." is true.
%if%...%trueValue%falseValue% | The placeholder will be "trueValue" if the condition "..." is true. Otherwise, it will be "falseValue".
%if%...%{e}%falseValue% | The placeholder will be "faluseValue" if the condition "..." is false.

| Example | Input | Output |
| --- | :---: | :---: |
| %if%%server_name%=survival%&a&lSurvival%%server_name%% | %server_name%=survival | &a&lSurvival
| %if%%server_name%=lobby, {true}true{false}false$ | %server_name%=lobby2 | false
| %if%%server_name%=lobby, {false}false$ | %server_name%=lobby | 
| %if%%server_name%=lobby{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| %if%%server_name%=lobby{&}%random_number%2%=1{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| %if%%server_name%=lobby{2}%server_name%=survival, {true}&c&lLobby{true2}&a&lSurvival{false}%server_name%$ | %server_name%=survival | &a&lSurvival
***
### EntityPlus

Placeholder | Description | Example
--- | --- | :---:
%new_entity% | To get the type of new entity or spawner. | ZOMBIE
%new_entity_display_name% | To get the display name of the new entity. | Zombie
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
