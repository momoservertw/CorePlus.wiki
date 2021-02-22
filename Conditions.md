**Commands can be executed by following types.**  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Location](#Location)
- [Blocks](#Blocks)
***
## Format
| Type | Format | Example
| :---: | :---: | --- | 
| boolean | true/false | %player_allow_flight%=true
| string | =, != | %material%!=STONE
| number | >, <, >=, <=, =, != | %player_y%>=80
| number | \~ | light=12~15
| number | \~, != | light!=12~15
| and | {&} | %item%=STONE{&}%amount%=1
| or | {\|} | %item%=STONE{\|}%item%=DIRT
| or | ", " | %item%=STONE, DIRT
| and, or | {\|} | %item%=DIAMOND{&}%amount%=9{\|}%item%=DIAMOND_BLOCK{&}%amount%=1

| Condition | Depiction | Type | Example
| :---: | --- | :---: | --- |
isLiquid
light | Mobs spawn: ">8", Crop grow: ">9", Ice melts: ">12". More information: [Light](https://minecraft.gamepedia.com/Light) | number | light=12~15
world_time | Gets the world time. Night=12300\~23850, Day!=12300~23850 | number | world_time=12\~15
isUseBlock | If the material is door, button, crafing_table, etc. | boolean | isUseBlock=true
isContainerBlock | If the material is chest, shulker_box, hopper, etc. | isContainerBlock=true
isItemjoin | If the item is [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/)'s custom item. | isItemjoin=true
itemjoin_node | Gets the itemjoin node on hand | string | itemjoin_node=menu
isMenu | If the item is server menu. Needs to setup in CorePlus/condif.yml | boolean | isMenu=true
isLiquid | If the the location of block is liquid.| boolean | isLiquid=true
skull_textures | If the skull item match the textures. | string | skull_textures=TEXTURES_VALUE

***