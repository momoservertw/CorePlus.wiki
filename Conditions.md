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

">", "<", "=", ">=", "<=", "!>", "!="...
```
Contidions:
  - "VALUE1"
  - "%PLACEHOLDER%"
  - ""
```
***