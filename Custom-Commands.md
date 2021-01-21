Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Log](#Log)
- [Custom](#Custom)
- [Online Players](#Online-Players)
- [Multiple Commands](#Multiple-Commands)
***
## Types
 Type | Depiction | Example
| :---: | --- | --- |  
Player command | Executes the player command. | player: msg %player% Player command test
Console command | Executes the command by server. | console: say Console command test
BungeeCord command | Executes BungeeCord command. | bungee: alert Bungee command test
Operator command | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick 
Chat | Executes the player | chat: Chat test
Message | Sends message to player. | message: Message test
Broadcast | Sends the message to all players. | broadcast: Broadcast message test
[Title Message](https://github.com/momoservertw/CorePlus/wiki/Title-Message) | Sends a title message to the player. Using "/n", or " /n " to separate the title and subtitle. | title: Titile /n Subtitle
[Action Bar](https://github.com/momoservertw/CorePlus/wiki/action_bars.yml) | Sends a action bar message to the player. | actionbar: Action Bar test
Print | Sends the message to console. | - "print: Print message test" |  
[Log](https://github.com/momoservertw/CorePlus/wiki/logs.yml) | To add text in the "CorePlus/Logs" | log: Log test
[Particle](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | Creates a particle on the player's feet. | particle: Barrier
[Sound](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | Sends a sound to the player. | sound: Succeed  
[Custom Commands](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Custom) | Sends a sound to the player. | custom: reward, Gold"
***
### Custom Command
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
### Online Players
If the command can execute for all online players.

| Type | Depiction | Example |
| :---: | --- | --- |  
| all-COMMAND_TYPE | Executes commands for every online players. | - "all-message: Message test" |  
***
### Multiple Players
If the command can execute for all target players. If the feature has multiple target like nearby players.

| Type | Depiction | Example |
| :---: | --- | --- |  
| targets-COMMAND_TYPE | Executes commands for every target players. | - "target-message: Message test" |  
***
### Multiple Commands
Executing multiple commands in one line. Just separating the commands with "**;;**".  
` - "console: say line1;;console: say line2"`
***