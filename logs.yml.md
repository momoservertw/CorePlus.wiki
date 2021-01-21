**Creating log file from commands or other plugins.**

Type | Format | Depiction | Command Example
| :---: | --- | --- | ---
log | log: Message | To add text in the "CorePlus/Logs". You shouldn't remove the Default group. | - "log: Log Test"
log-custom | log-custom: Group, Message| To add text in custom file. | - "log-custom: CorePlus, Log Test"

```
Logs:
  Default:
    Path: "plugins//CorePlus//Logs"
    Name: "latest.log"
    Time: true
    New-File: false
    Zip: false
```
* **Default** - The name of this group.
* **Path** - The path of folder. For example, C://Logs, server//Logs, plugins//Logs.
* **Name** - The name of log. For examole, latest.log, settings.yml, players.txt.
* **New-File** - Create a new file every day and rename the old file.
* **Time** - To add a time in front of the message. Format: "[yyyy/MM/dd HH:mm:ss]: Message".
* **New-File** - To create a new file every day and rename the old file.
* **Zip** - To compress the old renamed file.
***