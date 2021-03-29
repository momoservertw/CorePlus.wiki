Using command to send advance sounds.
***
**Index:**  
- [Normal](#Normal)
- [Group](#Group)
***
## Normal
```
sound: <sound> -p:<pitch> -v:<volume> -t:<times> -i:<interval> 
```
```
Example: /crp cmdplayer <player> sound: flame -t:5 -i:20
```

| Arg | Depiction | Default |Example
| :---: | --- | :---: | ---
\<sound\> | The type of [sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html). | ENTITY_PLAYER_LEVELUP | ENTITY_PLAYER_LEVELUP
-p:\<pitch\> | The pitch of sound. | 1 | -p:1
-v:\<volume\> | The volume of sound. | 1 | -v:1
-t:\<times\> | The repeat times. | 1 | -t:2
-i:\<interval\> | The repeat interval. | 20 | -i:20
***
## Group
Sends sound to player from sound.yml.
```
sound-group: <group>
```
```
> sounds.yml

Sound:
  Example:
    Type: ENTITY_SLIME_JUMP
    Run:
      Times: 8
      Interval: 20
```
* **Example** - The name of this group.
* **Type** - [Sound type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***