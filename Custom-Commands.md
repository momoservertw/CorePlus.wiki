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
 Type | Depiction | Example
| :---: | --- | --- |  
Player command | Executes the player command. | player: msg %player% Player command test
Console command | Executes the command by server. | console: say Console command test
Operator command | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick 
BungeeCord command | Executes BungeeCord command. | bungee: alert Bungee command test
Switch server | Sends player to another server. | switch: lobby %player%
Chat | Executes the player | chat: Chat test
Message | Sends message to player. | message: Message test
Broadcast | Sends the message to all players. | broadcast: Broadcast message test
[Title Message](https://github.com/momoservertw/CorePlus/wiki/title_message.yml) | Sends a title message to the player. Using " /n " to separate the title and subtitle. | title: Titile /n Subtitle
[Action Bar](https://github.com/momoservertw/CorePlus/wiki/action_bars.yml) | Sends a action bar message to the player. | actionbar: Action Bar test
Print | Sends the message to console. | - "print: Print message test" |  
[Log](https://github.com/momoservertw/CorePlus/wiki/logs.yml) | To add text in the "CorePlus/Logs" | log: Log test
[Particle](https://github.com/momoservertw/CorePlus/wiki/particles.yml) | Displays particles. | particle: Barrier
[Sound](https://github.com/momoservertw/CorePlus/wiki/sounds.yml) | Sends a sound to player. | sound: Succeed  
[Condition](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Condition) | Sends a command by conditions. | condition: %server_name%!=lobby, console: say server_name=lobby
[Custom](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Custom) | Sends a formatted command to player. | custom: reward, Gold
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
### Custom Placeholder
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
| $calculate: (%amount%/(9+1)*10)%10$ | %amount%=10 | 1
| $condition: %server_name%=survival, {true}&a&lSurvival{false}%server_name%$ | %server_name%=survival | &a&lSurvival
| $condition: %server_name%=lobby, {true}true{false}false$ | %server_name%=lobby2 | false
| $condition: %server_name%=lobby, {false}false$ | %server_name%=lobby | 
| $condition: %server_name%=lobby{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| $condition: %server_name%=lobby{&}%random_number%2%=1{\|}%server_name%=lobby2, {true}true{false}false$ | %server_name%=lobby2 | true
| $condition: %server_name%=lobby{2}%server_name%=survival, {true}&c&lLobby{true2}&a&lSurvival{false}%server_name%$ | %server_name%=survival | &a&lSurvival
***
### Custom Command
To send frequently used commands with placeholders.  
> Command placeHolder: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...  
```
> Input: custom command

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

| Type | Depiction | Example |
| :---: | --- | --- |  
| targets-COMMAND_TYPE | Executes commands for every target players. | - "target-message: Message test" |  
***
### Multiple Commands
Executing multiple commands in one line. Just separating the commands with "**{n}**".  
` - "console: say line1{n}console: say line2"`
***