To specify areas or worlds for other plugins' features.  
Testing Command: `/crp test location <group>`  
> Configuration file: CorePlus/config.yml
***
**Index:**  
- [World List](#World-List)
- [Area](#Area)
- [Coordinate Format](#Coordinate-Format)
- [Radius Format](#Radius-Format)
***
## World List
You can add "Worlds" or the "Area Name".
```
Location:
  - world
  - world_nether
  - world_the_end
  - NormalWorlds
```
| World Type | Description |  
| --- | --- |  
| WORLD_NAME | The world name. |  
| Area-Group | The location group form CorePlus configuration. |  
***
## Groups
> Configuration file: CorePlus/config.yml
```
General:
  Location:
    Example1:
      Worlds:
        - world
  　Example2:
      Worlds:
        - world
        - world2
      Area:
        X: 1000
        Z: 1000
        Y: ">= 80"
　  Example3:
      Worlds:
        - world_nether
      Area:
        S: 1000
        Y: ">= 80"
　  Example4:
      Worlds:
        - world_the_end
      Area:
        "!R": 1000
```
> Example1 - World: world
> Example2 - World: world, world2; X: ±1000, Z: ±1000, Y: ≥80  
> Example3 - As same as "NormalWorlds"(radius: squared), but the world is "world_nether".  
> Example4 - World: world_the_end. Outside the radius (round) of "1000" blocks.  
***
## Coordinate Format
### X: 1000
> X ➯ "-1000" to "1000".  

### Y: ">= 80"
> Y ➯ greater than or equal to "80".  

```Support operator: >, <, =, >=, <=, ==```  

### Z: "-1000 ~ 1000"
> Z ➯ "-1000" to "1000"  

### "!Y": ">= 80"
> "!Y" ➯ Y: "< 80"  

Adding "!" in front of any coordinate will check the opposite coordinate range.  
You need to bracket up the coordinate if you use it.  
***
## **Radius Format**
| Radius Type | Description |  Example |  
| :---: | --- | --- |  
| S | Radius form the center. Type: squared | S: 100 |  
| R | Radius form the center. Type: round | R: 100 |  
| !S | The out side of "S". | "!S": 100 |  

### R: 1000
> Radius: 1000, Shape: round  

### **R: "1000 100 100"**
> Radius: 1000, Center: "100, 100", Shape: round  

### **R: "10 100 80 100"**
> Radius: 10, Center: "100, 80, 100", Shape: spherical

### "!R": 1000
> outside of 1000, Shape: round    

Adding "!" in front of any radius will check the opposite coordinate range.  
You need to bracket up the coordinate if you use it.  
***