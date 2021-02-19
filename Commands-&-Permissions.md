**Index:**  
- [Commands](#Commands)
- [Permissions](#Permissions)
- [Residence Flags](#Residence-Flags)
***
# Commands
＊<>: necessary, []: optional  

Command | Description | Arguments | Permission
--- | --- | --- | :---: |
/coreplus \| crp | Displays main command menu.
/crp help | To show command menu.
/crp reload | Reloads all configuration files and caches any new data. | | coreplus.command.reload
/crp version | Check the plugin version and updates. | | coreplus.command.version 
/crp test \<type\> \<group\> | Check the Location or Blocks on your location. |  Type: location, blocks; Group: the group in that type. | coreplus.command.test
/crp configbuilder \<group\> | Generates the configuration of that group. | Type: Entity, Material, OfflinePlayer-UUID, OfflinePlayer-Name | coreplus.command.configbuilder 
/crp cmdcustom \[player\] \<group\> | Executes the [custom command group](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands). | | coreplus.command.cmd
/crp cmd \<command\> | Executes the [custom command](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands). | | coreplus.command.cmd
/crp cmdplayer \<player\> \<command\>| Executes [custom command](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands) for a player. | | coreplus.command.cmdplayer
/crp cmdonline \<player\> \[expiration\] \<command\> | Executes the [custom command](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands) after the player joined the server. | expiration: the expiration time. Set "-1" will not expire until the server restart. | coreplus.command.cmdonline
***
## Permissions
Permission node | Description
--- | ---
coreplus.* | Allows use all plugin feature and bypass any clean.
coreplus.command.* | Allows use all commands.

***
## Residence Flags
This feature needs [Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/).  

Custom Flags | Description
--- | ---
none | none
***