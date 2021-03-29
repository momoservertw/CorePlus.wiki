Display particles.
***
**Index:**  
- [Normal](#Normal)
- [Group](#Group)
***
## Normal
```
particle: <particle> -a:<amount> -t:<times> -i:<interval> -x:<offsetX> -y:<offsetY> -z:<offsetZ> -e:<extra> -m:<material> -c:<color> -rgb:<R,G,B>
```
```
Example: /crp cmdplayer <player> particle: flame -t:5 -i:20
```

| Arg | Depiction | Default |Example
| :---: | --- | :---: | ---
\<particle\> | The type of [particle](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | FLAME | FLAME
-a:\<amount\> | The amount of particle. | 1 | -a:1
-x:\<offsetX\> | The maximum random offset on the "X" axis. | 0 | -x:0
-y:\<offsetY\> | The maximum random offset on the "Y" axis. | 0 | -y:0
-z:\<offsetZ\> | The maximum random offset on the "Z" axis. | 0 | -z:0
-e:\<extra\> | The extra data for this particle, depends on the particle used (normally speed) | 0 | -e:0
-m:\<material\> | The [material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) of particle. Only works on the particle type like "ITEM_CRACK", "BLOCK_CRACK", etc... | STONE | -m:STONE
-c:\<color\> | The [color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html) of particle. Only works on the particle type "REDSTONE", "SPELL_MOB" or "SPELL_MOB_AMBIENT". | RED | -c:RED
-rgb:\<R,G,B\> | The color of particle from RGB code. The value is form "0-255". More information: [Color Tool](https://www.rapidtables.com/web/color/RGB_Color.html) | 255,255,255 | -rgb:255,255,255
-t:\<times\> | The repeat times. | 1 | -t:2
-i:\<interval\> | The repeat interval. | 20 | -i:20
***
## Group
```
particle-group: <group>
```
```
> particles.yml

Particles:
  Example:
    Type: SLIME
    Amount: 3
    Run:
      Times: 8
      Interval: 20
```
* **Example** - The name of this group.
* **Type** - [Particle type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
* **Amount** - The amount of particle.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***