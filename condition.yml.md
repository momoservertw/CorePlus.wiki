Using placeholders to check conditions.
More information: [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**
- [Format](#Format)
- [Examples](#Examples)
***
## Format
| Type | Format | Example
| :---: | :---: | --- | 
| string | =, != | %material%!=STONE
| number | >, <, >=, <=, =, != | %player_y%>=80
| number | \~ | %player_light%=12~15
| opposite | !=, !\~, !>... | %player_light%!>12

```
Conditions:
  - "CONDITION1"
  - "CONDITION2"
```
```
Conditions:
  - "CONDITION1<and>CONDITION2"
```

Type | Description
--- | :---:
*CONDITION1*\<and\>*CONDITION2* | Checking if the the "CONDITION1" and "CONDITION2" both matched.
*CONDITION1*\<or\>*CONDITION2* | Checking if the the "CONDITION1" or "CONDITION2" is matched.
*CONDITION1*\<and\>*CONDITION2*\<or\>*CONDITION3* | Checking if the the "CONDITION1" and "CONDITION2" both matched or "CONDITION3" is matched.

| Example | Input | Output |
| --- | :---: | :---: |
| %server_name%=lobby | %server_name%=lobby | true
| %server_name%=lobby\<and\>%random_number%2%=1 | %server_name%=lobby, %random_number%2%=2  | false
| %server_name%=lobby\<and\>%random_number%2%=1\<or\>%server_name%=lobby2 | %server_name%=lobby2 | false
***

***
## Examples
### 1. In certain server
```
ServerLobby:
  - "%server_name%=lobby"
```
### 2. In the areas or worlds
```
NormalWorlds:
  - "%player_location%NormalWorlds%"
```
### 3. Nearby certain blocks.
```
InWitherRose:
  - "%player_blocks%NormalWorlds%"
```
***