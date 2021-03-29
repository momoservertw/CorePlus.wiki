Using command to display advance particles.
***
**Index:**  
- [Types](#Types)
- [Custom](#Custom)
***
| Type | Format | Depiction | Command Example |
| :---: | --- | --- | --- | 
| particle | particle: Group| To display a particle. | - "particle: Barrier" |  
| particle | particle: Group| To display a particle. | - "particle-custom: Barrier" |  

```
Particles:
  Slime:
    Type: SLIME
    Amount: 3
    Run:
      Times: 8
      Interval: 20
```
* **Slime** - The name of this group.
* **Type** - [Particle type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
* **Amount** - The amount of particle.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.

```
Particles:
  Slime:
    Type: SLIME
    Amount: 3
    Run:
      Times: 8
      Interval: 20
```
* **Slime** - The name of this group.
* **Type** - [Particle type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).
* **Amount** - The amount of particle.
* **Run**
  * **Times** - The execute times.
  * **Interval** - The interval between next execution.
***