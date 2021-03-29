**Using command to send advance sounds.**  
***
## Normal
`Format: "particle: -p:Particle, -a:Amount -t:Times -i:Interval -x:OffsetX -y:OffsetY -z:OffsetZ -e:Extra -m:Material -c:Color -rgb:0,0,0"`

Arg | Depiction | Example
:---: | --- | ---
-p:Particle |
-a:Amount |
-t:Times |
-i:Interval | 
-x:OffsetX | 
-y:OffsetY | 
-z:OffsetZ | 
-e:Extra | 
-m:Material | 
-c:Color | 
-rgb:0,0,0 | 

## Group
Sending sound to player from sound.yml.
```
Format: "sound-group: SlimeJump"

Sound:
  SlimeJump:
    Type: ENTITY_SLIME_JUMP
    Run:
      Times: 8
      Interval: 20
```
* **SlimeJump** - The name of this group.
* **Type** - [Sound type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***