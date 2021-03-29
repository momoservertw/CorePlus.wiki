Using command to send advance sounds.
***
**Index:**  
- [Normal](#Normal)
- [Group](#Group)
***
## Normal
`Format: "particle: -p:Particle, -a:Amount -t:Times -i:Interval -x:OffsetX -y:OffsetY -z:OffsetZ -e:Extra -m:Material -c:Color -rgb:0,0,0"`
`Example: /crp cmdplayer particle: -p:flame`

Arg | Depiction | Example
:---: | --- | ---
-p:\<particle\> | The type of [particle](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | -p:FLAME
-a:\<amount\> | The amount of particle. | -a:1
-x:\<offsetX\> | The maximum random offset on the "X" axis. | -x:0
-y:\<offsetY\> | The maximum random offset on the "Y" axis. | -y:0
-z:\<offsetZ\> | The maximum random offset on the "Z" axis. | -z:0
-e:\<extra\> | The extra data for this particle, depends on the particle used (normally speed) | -e:0
-m:\<material\> | The [material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) of particle. Only works on the particle type like "ITEM_CRACK", "BLOCK_CRACK", etc... | -m:STONE
-c:\<color\> | The [color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html) of particle. Only works on the particle type "REDSTONE", "SPELL_MOB" or "SPELL_MOB_AMBIENT". | -c:RED
-rgb:\<R,G,B\> | The color of particle from RGB code. The value is form "0-255". More information: [Color Tool](https://www.rapidtables.com/web/color/RGB_Color.html) | -rgb:255,255,255
-t:\<times\> | The repeat times of showing particle. | -t:2
-i:\<interval\> | The repeat interval of showing particle. | -i:20
***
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