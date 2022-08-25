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
||int|o/v|o/v|`range(1,...+1)`|`range(1,...+1)`|`...!=0`|`+,-,0`|`range(1,...+1)`|
||flt|o/v|o/v|`range(1,(...//1)+1)`|`range(1,(...//1)+1)`|`...>0`|`+,-,0`|`range(1,(...//1)+1)`|
||str|`len(...)`|`len(...)`|`list(...)`|`list(...)`|`...!=''`|`...[0]`|`list(...)`|
||arr|`len(...)`|`len(...)`|o/v|o/v|`...!=[]`|`'['`|o/v|
||set|`len(...)`|`len(...)`|`sorted(list(...))`|o/v|`...!=[]`|`'{'`|`shuffle(...)`|
||bol|`0,1`|`0,1`|`[]`|`[]`|o/v|`y,n`|`[]`|
||
||

# Comparison

| | | | | | | | |
|-|-|-|-|-|-|-|-|
||
||int|flt|str|arr|set|bol|
||o/v|o/v|
||
||

# WIP