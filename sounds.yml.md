**Using command to send advance sounds.**  

| Type | Format | Depiction | Command Example
| :---: | --- | --- | --- | 
| sound | sound: Group| To display a particle. | - "sound-group: SlimeJump"  
```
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