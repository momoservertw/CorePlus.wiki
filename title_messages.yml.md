Sends title message to the player.
***
**Index:**  
- [Normal](#Normal)
- [Group](#Group)
***
## Normal
```
title: <message> -in:\<fadeIn\> -out:\<fadeOut\> -s:\<stay\> -s:\<stay\> -i:\<interval\>
```
```
Example: /crp cmdplayer <player> title: &4Warning!\n&7You leave the safe area. 
```

| Arg | Depiction | Default |Example
| :---: | --- | :---: | ---
\<message\> | The type of [sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html). | ENTITY_PLAYER_LEVELUP | ENTITY_PLAYER_LEVELUP
-in:\<fadeIn\> | The time in ticks for titles to fade in. | 10 | -in:10
-out:\<fadeOut\> | The time in ticks for titles to fade out. | 20 | -out:20
-s:\<stay\> | The time in ticks for titles to stay. | 70 | -s:70
-t:\<times\> | The repeat times. | 1 | -t:2
-i:\<interval\> | The repeat interval. | 20 | -i:20
***
## Group
Sends title message to player from title_messages.yml.
```
title-group: <group>, <message>
```
```
> title_messages.yml

Title-Messages:
  Example:
    Type: ENTITY_SLIME_JUMP
    Run:
      Times: 8
      Interval: 20
```
```
Title-Messages:
  Winner:
    Stay: 70
    FadeIn: 10
    FadeOut: 20
```
* **Example** - The name of this group.
* **Stay** - The time in ticks for titles to stay.
* **FadeIn** - The time in ticks for titles to fade in.
* **FadeOut** - The time in ticks for titles to fade out.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***
| title-custom  | title-custom: Group, Message | Sends a formatted action bar message to the player. | -actionbar-custom: ShutDown, The server will shut down after 10 second." |  
***