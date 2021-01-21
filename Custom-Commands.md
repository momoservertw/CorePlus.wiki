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
[Title](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Title-Message) | Sends a title message to the player. Using "/n", or " /n " to separate the title and subtitle. | title: Titile /n Subtitle
[Action Bar](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Title-Message) | Sends a action bar message to the player. | actionbar: Action Bar test
Print | Sends the message to console. | - "print: Print message test" |  
[Log](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Log) | To add text in the "CorePlus/Logs" | log: Log test
[Particle ](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Particle) | Creates a particle on the player's feet. | particle: Barrier
[Sound](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Sound) | Sends a sound to the player. | sound: Succeed  
[Custom Command](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands#Custom) | Sends a sound to the player. | custom: reward, Gold"
***
### Action Bar
| Type | Format | Depiction | Example |
| :---: | --- | --- | --- | 
| actionbar | actionbar: Message | Sends a action bar message to the player. | action-bar: This is Action Bar message. |  
| actionbar-custom  | actionbar-custon: Group, Message | Sends a formatted action bar message to the player. | actionbar-custom: shutdown, The server will shut down after 10 second. |  

```
CorePlus/config.yml

Action-Bar:
  ShutDown:
    Times: 4
    Interval: 50
```
* **ShutDown** - The group name.
* **Times** - The execute times.
* **Interval** - The interval between next execution.
***
### Title Message
| Type | Format | Depiction | Example |
| :---: | --- | --- | --- | 
| title | title: Title /n Subtitle | Sends a action bar message to the player. | action-bar: This is Action Bar message. |  
| title-custom  | title-custom: Group, Message | Sends a formatted action bar message to the player. | -actionbar-custom: ShutDown, The server will shut down after 10 second." |  
```
CorePlus/config.yml

Title-Message:
  Winner:
    Stay: 70
    FadeIn: 10
    FadeOut: 20
```
* **Winner** - The group name.
* **Stay** - The  time in ticks for titles to stay.
* **FadeIn** - The time in ticks for titles to fade in.
* **FadeOut** - The time in ticks for titles to fade out.
***
### Log
Type | Format | Depiction | Example
| :---: | --- | --- | --- |  
log | log: Message | To add text in the "CorePlus/Logs" | log: Log test
log-custom | log-custom: Group, Message| To add text in custom file. | log-custom: CorePlus, Test

```
CorePlus/config.yml

Logs:
  Default:
    Path: "plugins//CorePlus//Logs"
    Name: "latest.log"
    Time: true
    New-File: false
    Zip: false
```
* **Path** - The path of folder. For example, C://Logs, server//Logs, plugins//Logs.  
* **Name** - The name of log. For examole, latest.log, settings.yml, players.txt  
* **New-File** - Create a new file every day and rename the old file.  
* **Time** - To add a time in front of the message. Format: "[yyyy/MM/dd HH:mm:ss]: Message".  
* **New-File** - To create a new file every day and rename the old file.  
* **Zip** - To compress the old renamed file.  
***
### Particle
| Type | Format | Depiction | Example |
| :---: | --- | --- | --- | 
| particle | particle: Group| To display a particle. | particle: Barrier |  

```
CorePlus/particle.yml

Particles:
  Slime:
    Type: SLIME
    Amount: 3
    Run:
      Times: 8
      Interval: 20
```
* **Slime** - The group name.
* **Type** - The [particle type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
* **Amount** - The amount of particle.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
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