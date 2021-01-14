**Index:**  
- [Support Plugins](#Support-Plugins)
- [Placeholders](#Placeholders)
  - [Player](#Player)
  - [Other](#Other)
***
## Support plugins
Plugin | Description
--- | ---
[PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | To get more placeholders.
[PlayerPoints](https://dev.bukkit.org/projects/playerpoints) | Give and take points from players.
***
## Placeholders
### Player
Player | Description | Example
--- | --- | ---
%player% | The player name. | Momocraft
%player_display_name% | The player display name. | Momo(Momocraft)
%player_uuid% | The player UUID. | f11915de-e889-3fd8-b79a-71ba4ffe919b
%player_world% | The world of player. | world
%player_boimes% | The area's boime of player. | DESERT
%player_day% | The world time is day or night. | true
%player_liquid% | The location is in liquid or not. | true
%player_loc% | The location of event. | 100, 80, 100
%player_loc_x% | The coordinate of x. | 100
%player_loc_y% | The coordinate of y. | 80
%player_loc_z% | The coordinate of z. | 100
%player_loc_x_NUMBER% | The coordinate of x and offset value. | 95
%player_loc_y_NUMBER% | The coordinate of y and offset value. | 75
%player_loc_z_NUMBER% | The coordinate of z and offset value. | 105
%money% | The money of player has. | 1000
%points% | The [points](https://dev.bukkit.org/projects/playerpoints) of player has. | 100

### Other
Other | Description | Example
--- | --- | ---
%server_name%| To get name of server. | lobby
%localtime_time% | To get the local time. | 2020/08/08 12:30:00
%random_number%NUMBER%| To get a random number.	| 1120
%random_player% | To get a random online player. | AllBye
%random_player_except%player1,player2% | To get a random online player except for the players. | Momocraft

EntityPlus | Description | Example
--- | --- | ---
%entity%| To get the type of entity or spawner. | ZOMBIE
%entity_display_name% | To get the display name of this entity or spawner. | Zombie
%new_entity% | To get the type of new entity or spawner. | ZOMBIE
%new_entity_display_name% | To get the display name of the new entity. | Zombie
%targets% | To get the nearby players' names. | Momocraft, AllBye, hunagge0513

PlayerdataPlus | Description | Example
--- | --- | ---
%nick%| To get the input nick of player. | Momo
%color% | To get color code of nick. | a
***