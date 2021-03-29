Commands can execute by following types.  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Custom](#Custom)
- [Online Players](#Online-Players)
- [Multiple Targets](#Multiple-Targets)
- [Multiple Commands](#Multiple-Commands)
***
## Types
```
< Command >
Console: /crp cmd <COMMAND>
Player: /crp cmdplayer <player> <COMMAND>
```
```
< Configuration >
Commands:
  - "COMMAND1"
  - "COMMAND2"
```
> Command: No need to add "/" in front.  

| Type | From Console | Depiction | Format
| :---: | :---: |  --- | ---   
Player command | ✖ | Executes the player command. | player: \<command\>
Console command | ✔ | Executes the command by server. | console: \<command\>
Operator command | ✖ | Executes the player command as operator. It will bypass that command permission. | op: \<command\>
BungeeCord command | ✔ | Executes BungeeCord command. | bungee: \<command\>
Switch server | ✖ | Sends player to another server. | switch: \<server\>
Broadcast | ✔ | Sends the message to all players. | broadcast: \<message\>
Discord | ✔ | Sends the message to discord channel. Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | discord: \<chanal\>, \<message\>
Discord Chat | ✖ | Sends the message to discord channel from player. Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | discord-chat: \<chanal\>, \<message\>
Chat | ✖ | Sends the message from player. | chat: \<message\>
Chat Operator | ✖ | Sends the message from player as operator without the chat limit. | chat-op: \<message\>
Message | ✖ | Sends message to player. | message: \<message\>
[Title Message](https://github.com/momoservertw/CorePlus/wiki/title_message.yml) | ✖ | Sends a title message to the player. Using "\n" to separate the title and subtitle. | title: \<message\> [attributes]
[Title Message Group](https://github.com/momoservertw/CorePlus/wiki/title_message.yml) | ✖ | Sends a title message to the player from title_messages.yml | title-grouup: \<group\>, \<message\>
[Action Bar](https://github.com/momoservertw/CorePlus/wiki/action_bars.yml) | ✖ | Sends a action bar message to the player. | actionbar: \<message\> [attributes]
[Action Bar Group](https://github.com/momoservertw/CorePlus/wiki/action_bars.yml) | ✖ | Sends a action bar message to the player from action_bars.yml. | actionbar-group: \<message\>
[Log](https://github.com/momoservertw/CorePlus/wiki/logs.yml) | ✔ | Adds text in the file "CorePlus/Logs/latest.log" | log: \<message\>
[Log group](https://github.com/momoservertw/CorePlus/wiki/logs.yml) | ✔ | Adds text in the file from the logs.yml | log-group: \<group\> \<message\>
[Particle](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | ✖ | Displays particles. | particle: \<particle\> [attributes]
[Particle Group](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | ✖ | Displays particles  from particles.yml. | particle-group: \<group\>
[Sound](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | ✖ | Sends a sound to player. | sound: \<particle\> [attributes]
[Sound Group](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | ✖ | Sends a sound to player from sounds.yml. | sound-group: \<group\>
[Condition](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Condition) | ✔ | Sends a command by conditions. | condition: \<condition\>, \<custom command\>
[Custom](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Custom) | ✔ | Sends a formatted command to player. | custom: \<group\>, \<args...\>
***
### Condition
To execute command by the condition.  
More information: [Conditions](https://github.com/momoservertw/CorePlus/wiki/condition.yml)  
```
condition: <condition>, command
condition: <condition>, command1{false}command2
condition: <condition>, {true}command1{false}command2
condition: <condition>, {false}command
```

***
### Custom
To send frequently used commands with placeholders.  
> Command placeHolder: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...  
```
> Input

Commands:
  - "custom: Reward - Diamond"
  - "custom: Cgl - Lottery ticket, Jackpot, $10,000"
```
```
> commands.yml

Custom-Commands:
  Reward:
    - "message: &6&lReward&c✤ &f%cmd_arg1%"
  Cgl:
    - "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
```
```
> Output

- "message: &6&lReward&c✤ &fDiamond"
- "broadcast: &6Congratulate &e%player% &6use &fLottery ticket &8- &6Get the Jackpot &7<&f$10,000&7>"
```
***
### Online Players
Executes the commands from all online players.
```
Commands:
  - "all-COMMAND_TYPE: <command>"
```
***
### Multiple Targets
Some features have multiple targets.  
```
Targets-Commands:
  - <command>
```
***
### Multiple Commands
Executing multiple commands in one line. Just separating the commands with "**{n}**".  
```
Commands:
 - "<command>{n}<command>"
```
***