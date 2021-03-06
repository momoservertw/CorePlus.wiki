**Commands can be executed by following types.**  
Support [Placeholders](https://github.com/momoservertw/CorePlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
***
## Format
| Type | Format | Example
| :---: | :---: | --- | 
| string | =, != | %material%!=STONE
| number | >, <, >=, <=, =, != | %player_y%>=80
| number | \~ | %player_light%=12~15
| opposite | !=, !\~, !>... | %player_light%!>12

## Conditions
Type | Description
--- | :---:
*CONDITION1*\<and\>*CONDITION2*\ | Checking if the the "CONDITION1" and "CONDITION2" both matched.
*CONDITION1*\<or\>*CONDITION2*\ | Checking if the the "CONDITION1" or "CONDITION2" is matched.
*CONDITION1*\<and\>*CONDITION2*\<or\>*CONDITION3*\ | Checking if the the "CONDITION1" and "CONDITION2" both matched or "CONDITION3" is matched.

| Example | Input | Output |
| --- | :---: | :---: |
| \<if\>%server_name%=lobby\</if\> | %server_name%=lobby | true
| \<if\>%server_name%=lobby\<and\>%random_number%2%=1\</if\> | %server_name%=lobby, %random_number%2%=2  | false
| \<if\>%server_name%=lobby\<and\>%random_number%2%=1\<or\>%server_name%=lobby2\</if\> | %server_name%=lobby2 | false
***