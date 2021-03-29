**Commands can be executed by following types.**  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Custom](#Custom)
- [Online Players](#Online-Players)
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

 Type | From Console | Depiction | Example
| :---: | :---: | --- | --- |  
Player command | ✖ | Executes the player command. | player: msg %player% Player command test
Console command | ✔ | Executes the command by server. | console: say Console command test
Operator command | ✔ | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick 
BungeeCord command | ✔ | Executes BungeeCord command. | bungee: alert Bungee command test
Switch server | ✖ | Sends player to another server. | switch: lobby %player%
Broadcast | ✔ | Sends the message to all players. | broadcast: Broadcast message test
Discord | ✔ | Sends the message to discord channel. Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | discord: glabal, test
Discord-Chat | ✖ | Sends the message to discord channel as player. Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) | discord-chat: glabal, test
Chat | ✖ | Executes the player | chat: Chat test
Message | ✖ | Sends message to player. | message: Message test
[Title Message](https://github.com/momoservertw/CorePlus/wiki/title_message.yml) | ✖ | Sends a title message to the player. Using " /n " to separate the title and subtitle. | title: Titile /n Subtitle
[Action Bar](https://github.com/momoservertw/CorePlus/wiki/action_bars.yml) | ✖ | Sends a action bar message to the player. | actionbar: Action Bar test
Print | ✔ | Sends the message to console. | - "print: Print message test" |  
[Log](https://github.com/momoservertw/CorePlus/wiki/logs.yml) | ✔ | To add text in the "CorePlus/Logs" | log: Log test
[Particle](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | ✖ | Displays particles. `Format: "particle: -p:Particle, -a:Amount -t:Times -i:Interval -x:OffsetX -y:OffsetY -z:OffsetZ -e:Extra -m:Material -c:Color -rgb:0,0,0"` | particle: -p:BARRIER
[Particle Group](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | ✖ | Displays particles from particle.yml. | particle-group: Succeed  
[Sound](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | ✖ | Sends a sound to player. `Format: "sound: -s:Sound, -p:Pitch -v:Volume -t:Times -i:Interval"` | sound: -s:ENTITY_PLAYER_LEVELUP -p:1 -v:1
[Sound Group](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | ✖ | Sends a sound to player from particle.yml. | sound-group: Succeed  
[Condition](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Condition) | ✔ | Sends a command by conditions. | condition: %server_name%!=lobby, console: say server_name=lobby
[Custom](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Custom) | ✔ | Sends a formatted command to player. | custom: reward, Gold
***
### Condition
`Comparator: ">", "<", "=", ">=", "<=", "!>", "!="...`  
`Or: "{|}"`  
`And: "{&}"`
```
condition: ..., command
condition: ..., command1{false}command2
condition: ..., {true}command1{false}command2
condition: ..., {false}command
```

| Example | Input | Output |
| --- | :---: | :---: |
| condition: %amount%>=10, command | %amount%=100 | command
| condition: %server_name%!=lobby, {true}command1{false}command2 | %server_name%=survival | command1
| condition: %server_name%=lobby{&}%random_number%2%=1{\|}%server_name%=lobby2, {true}command1{false}command2 | %server_name%=lobby | command1
***
### Custom Command
To send frequently used commands with placeholders.  
> Command placeHolder: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...  
```
> Input: commands

Commands:
  - "custom: Reward - Diamond"
  - "custom: Cgl - Lottery ticket, Jackpot, $10,000"
```
```
> Process: commands.yml

Custom-Commands:
  Reward:
    - "message: &6&lReward&c✤ &f%cmd_arg1%"
  Cgl:
    - "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
```
```
> Output: normal command
  
- "message: &6&lReward&c✤ &fDiamond"
- "broadcast: &6Congratulate &e%player% &6use &fLottery ticket &8- &6Get the Jackpot &7<&f$10,000&7>"
```
***
### Online Players
If the command can execute for all online players.

| Type | Depiction | Example |
| :---: | --- | --- |  
| all-COMMAND_TYPE | Executes commands for every online players. | - "all-message: Message test" |  
***
### Multiple Players
Some features have multiple targets.  
```
Targets-Commands:
  - ""
```
***
### Multiple Commands
Executing multiple commands in one line. Just separating the commands with "**{n}**".  
` - "console: say line1{n}console: say line2"`
***