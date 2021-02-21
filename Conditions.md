**Commands can be executed by following types.**  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Location](#Location)
- [Blocks](#Blocks)
***
## Types
| Type | Format | Example
| :---: | --- | --- | 
| boolean | true/false | condition: true
| number | >, <, >=, <=, =, != | condition: ">= 100"
| number | ~, \!~ | condition: "50 ~ 100"
| string |  | condition: "STONE"
| compare | =, != | condition: "%player%=Momocraft"
| and | (&) | condition: "%item%=STONE{&}%amount%=1"
| or | {|} | condition: "%item%=STONE{|}%item%=DIRT"
| or | ", " | condition: "%item%=STONE, DIRT"
| and, or | {|} | condition: "%item%=DIAMOND{&}%amount%=9{|}%item%=DIAMOND_BLOCK{&}%amount%=1"

| Condition | Depiction | Type | Example
| :---: | --- | --- |  
light | Mobs spawn: ">8", Crop grow: ">9", Ice melts: ">12". More information: [Light](https://minecraft.gamepedia.com/Light) | number | light: "12 ~ 15"
time | Executes the player command. | number | light: "12 ~ 15"
useBlock | door, button, crafing_table, etc. | boolean | useBlock: true
containerBlock | chest, Sshulker_box, hopper, etc. | containerBlock: true
itemjoin | Is [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/)'s custom item. | itemjoin: true

***