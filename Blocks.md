Checking if there are certain blocks nearby. 
> Configuration file: CorePlus/config.yml
***
**Index:**  
- [Groups](#Groups)  
- [Examples](#Examples)  
  - [1. Nearby Liquid](#1-Nearby-Liquid)
  - [2. In Wither Rose](#2-In-Wither-Rose)
  - [3. Nearby Monument](#3-Nearby-Monument)
  - [4. Nearby Hay](#4-Nearby-Hay)
***
## Groups
```
General:
  Blocks:
    Hot:
      Types:
        - LAVA
        - MAGMA_BLOCK
      Search:
        S: 5
        V: 3
      Ignore:
        - Cold
    Cold:
      Types:
        - SNOW
        - SNOW_Block
      Search:
        S: 5
        V: 3
```
* **Types** - The target's block types. 

| Types | Description |  
| --- | --- |  
| [MATERIAL](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) | The material of the block. |  
| [Custom-Groups](https://github.com/momoservertw/CorePlus/wiki/Custom-Groups) | The materials from the group. |  
* **Search** - The Searching range form the center.  

| Search (Example) | Description | Example |  
| :---: | --- | :---: |  
| Square | The horizontal line of the center radius (square) is within "3" blocks. | S: 3 |
| Round | The horizontal line of the center radius (round) is within "3" blocks. | R: 3 |
| Vertical | The vertical line of the center radius is within "1" blocks. | V: 0 |
| High | At the vertical of the center. (ex. -1: Below the block, 0: In the block, 1: On the block, 2: Above the block) | H: 1 |
| Around | Within a radius of "3" blocks. | A: 3 |

* **Ignore** - The ignore group name of Blocks.
***
## Examples
### 1. Nearby Liquid
```
Liquid:
  Types:
    - LAVA
    - WATER
  Search:
    S: 5
    V: 3
```
### 2. In Wither Rose
```
InWitherRose:
  Types:
    - WITHER_ROSE
  Search:
    H: 1
```
### 3. Nearby Monument
```
Monument:
  Types:
    - PRISMARINE
    - DARK_PRISMARINE
    - PRISMARINE_BRICKS
  Search:
    S: 5
    V: 5
```
### 4. Nearby Hay
```
Hay:
  Types:
    - HAY_BLOCK
  Search:
    S: 3
    V: 2
```
***