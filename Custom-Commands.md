Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Multiple targets](#Multiple-targets)
- [Log](#Log)
- [Custom command](#Custom-command)
***
## Types
| Type | Depiction | Example |
| :---: | --- | --- |  
| print | Sends the message to console. | - "print: Print message test" |  
| broadcast | Sends the message to all players. | - "broadcast: Broadcast message test" |  
| console | Executes the command by server. |- "console: say Console command test" |  
| bungee | Executes BungeeCord command. | - "bungee: alert Bungee command test" |  
| message | Sends message to player. | - "message: Message test" |  
| player | Executes the player command. | - "player: msg %player% Player command test" |  
| chat | Executes the player | - "chat: Chat test" |
| op | Executes the player command as operator. It will bypass that command permission. | - "op: give %player% stick" |  
| particle | Creates a particle on the player's feet. New feature, more settings are coming soon. More information: [Particle](https://github.com/momoservertw/CorePlus/wiki/Particle) | - "particle: Barrier" |
| sound | Sends a sound to the player. New feature, more settings are coming soon. More information: [Sound](https://github.com/momoservertw/CorePlus/wiki/Sound) | - "sound: Succeed" |  
***
### Multiple targets  
If the command can execute for multiple targets.

| Type | Depiction | Example |
| :---: | --- | --- |  
| all-COMMAND_TYPE | Executes commands for every target. | - "all-message: Message test" |  
***
### Log
| Type | Format | Depiction | Example |
| :---: | --- | --- | --- |  
| log | log: MESSAGE | To add text in the "CorePlus/Logs" | log: Log test
| log-custom | log-custom:Path:Name: MESSAGE | To add text in custom file. | - "log-custom:plugins//Logs//:latest.log: Log" 
| log-custom | log-custom:Path:Name:Time: MESSAGE | To add text in custom file. | - "log-custom:server//CorePlus_Log//:latest.log: Log" 
| log-custom | log-custom:Path:Name:Time:Value: MESSAGE | To add text in custom file. | - "log-custom:server//CorePlus_Log//:latest.log: Log" 

* **Path**

| Type | Depiction | Example |
| :---: | --- | --- |  
| Disk | The path of disk.  | **C://Logs**
| server | The server folder. | **server**//Logs
| plugins | The plugin folder | **plugins**//CorePlus//Logs

* **Name** - latest.log, settings.yml, players.txt  
* **Time** - true, false -> It will add a time in front of the message. Format: "[yyyy/MM/dd HH:mm:ss]: MESSAGE". 

* **Value**
| Type | Depiction |
| :---: | --- |
| default | No create new files. |
| new | Create new file. |
| zip | The plugin folder |
### Custom command
To send frequently used commands with placeholders.  
> Special placeHolder: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...  

**CorePlus config.yml**
```
General:
  Custom-Commands:
    Groups:
      reward: "message: &6&lReward&c✤ &f%cmd_arg1%"
      awards: "message: &d✧ &f%cmd_arg1% &d✧"
      cgl: "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
      money: "console: money give %player% %cmd_arg1%"
```
**Other plugin settings**
```
Commands:
  # message: &6&lReward&c✤ &fDiamond
  - "custom: reward, Diamond" 
  
  # message: &d✧ &fNormal award &d✧
  - "custom: awards, Normal award"
  
  # broadcast: &6Congratulate &e%player% &6use &fLottery ticket &8- &6Get the Jackpot &7<&f$10,000&7>
  - "custom: cgl, Lottery ticket, Jackpot, $10,000"
  
  # console: money give %player% 1000
  - "custom: money, 1000"
```
***