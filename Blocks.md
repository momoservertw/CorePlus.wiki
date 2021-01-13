Checking if there are certain blocks nearby. 
> Configuration file: CorePlus/config.yml
***
**Index:**  
- [Groups](#Groups)  
- [Examples](#Examples)  
  - [1. Nearby Something](#1-Nearby-Something)
  - [2. In Wither Rose](#2-In-Wither-Rose)
  - [3. Beside Piston](#3-Beside-Piston)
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
        Mode: Cuboid
        Values:
          R: 5
          Y: 3
      Ignore:
        - Cold
    Cold:
      Types:
        - SNOW
        - SNOW_Block
      Search:
        Mode: Cylinder
        Values:
          X: 5
          Z: 10
          H: 1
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
| Cuboid | ❑ 【Default】
| Sphere | ⦿
| Cylinder | ❍

  * **Values** - The value of "X", "Y", "Z".

| Values | Description
| :---: | --- |
| X | -x ← center → +x
| Z | -z ← center → +z
| Y | -y ↓ center ↑ +y
| H | The height of "Y".
| R | The fixed range of "X", "Z", "Y". The value of "Y" can be overrode.
***
## Examples
### 1. Nearby Something
```
Nearby-Something:
  Types:
    - STONE
  Search:
    Values:
      R: 5
      V: 3
```
### 2. In Wither Rose
```
In-Wither-Rose:
  Types:
    - WITHER_ROSE
  Search:
    Values:
      H: 1
```
### 3. Beside Piston
```
Beside-Piston:
  Types:
    - PISTON
    - STICKY_PISTON
  Search:
    Values:
      R: 1
```
***