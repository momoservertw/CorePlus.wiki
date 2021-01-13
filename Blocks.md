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

* **Ignore** - The ignore group name of Blocks.
* **Search**
  * **Mode** - The shape of searching range.

| Mode | Description
| :---: | --- |
| Cuboid | 【Default】❑
| Sphere | ⦿
| Cylinder | ❍

  * **Values** - The value of "X", "Y", "Z".
| Values | Description | Default
| :---: | --- | --- |
| X | The value of "X" coordinate from negative to positive from the center.
| Z | The value of "Z" coordinate from negative to positive. 
| Y | The value of "Y" coordinate from negative to positive. 
| H | The
| R | The value of "X" and "Z" coordinate from negative to positive.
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