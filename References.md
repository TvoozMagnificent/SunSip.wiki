# String Representation

| | | | | | | | |
|-|-|-|-|-|-|-|-|
| | | | | | | | | |
||int|flt|str|arr|set|bol|
||o/v|o/v|`len(...)==1 ? "'"+... : '"'+...+'"'`|`'['+','.join(...)+']'`|`'{'+','.join(...)+'}'`|`...?'y':'n'`|
| | | | | | | | | |
| | | | | | | | | |

# Implied Type Conversion

For strings, refer to the section on [String Representation](https://github.com/TvoozMagnificent/SunSip/wiki/References#string-representation).

| | | | | | | | | | |
|-|-|-|-|-|-|-|-|-|-|
||
||**from** \ **to**|int|float|array|set|bool|character|stack|
||int|o/v|o/v|`range(1,value+1)`|`range(1,value+1)`|`range(1,value+1)`|
||flt|o/v|o/v|`range(1,(value//1)+1)`|`range(1,(value//1)+1)`|`range(1,(value//1)+1)`|
||str|`len(value)`|`len(value)`|`list(value)`|`list(value)`|`list(value)`|
||arr|`len(value)`|`len(value)`|o/v|
||set
||bol
||
||