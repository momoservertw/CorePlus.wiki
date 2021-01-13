Checking if there are certain blocks nearby.  
Testing Command: `/crp test blocks <group>`  
> Configuration file: CorePlus/config.yml
***
**Index:**  
- [Groups](#Groups)  
- [Shape Examples](#Shape-Examples)
  - [1. Cuboid](#1-Cuboid)
  - [2. Cube](#2-Cube)
  - [3. Sphere](#3-Sphere)
  - [4. Cylinder](#4-Cylinder)
  - [5. Round](#5-Round)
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

| Mode | Description | Available Values
| :---: | :---: | :---: 
| Cuboid | ❑ 【Default】 | X, Y, Z, R, H
| Sphere | ⦿ | R
| Cylinder | ❍ | R, H

  * **Values** - The value of "X", "Y", "Z".

| Values | Description
| :---: | --- |
| X | ← • →
| Z | ← • →
| Y | ↓ • ↑
| R | ◜ • ◝
| H | The height of "Y".
***
## Shape Examples
### 1. Cuboid
```
Cuboid:
  Types:
    - STONE
  Search:
    Values:
      X: 2
      Z: 4
      Y: 1
```
### 2. Cube
```
Cube:
  Types:
    - STONE
  Search:
  Values:
    R: 5
```
### 3. Sphere
```
Sphere:
  Types:
    - STONE
  Search:
    Mode: Sphere
    Values:
      R: 5
```
### 4. Cylinder
```
Cylinder:
  Types:
    - STONE
  Search:
    Mode: Cylinder
    Values:
      R: 5
      Y: 5
```
### 5. Round
```
Round:
  Types:
    - STONE
  Search:
    Mode: Cylinder
    Values:
      R: 5
      H: 1
```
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