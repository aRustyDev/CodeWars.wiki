# Lua
* Variables
* String manipulation
* Operators
* Syntax
* Data Structures
* Data Types

## Variables
In Lua, though we don't have variable data types, we have three types based on the scope of the variable.
1. **Global Variables** − All variables are considered global unless explicitly declared as a local.
2. **Local Variables** − When the type is specified as local for a variable then its scope is limited with the functions inside their scope.
3. **Table Fields** − This is a special type of variable that can hold anything except nil including functions.

#### Examples
Basic Structure of variable declaration: `<type> <variable_list>;`   

**Local Variables**
```lua
local    i, j
local    i
local    a,c
```  
**Global Variables**
```lua
d , f = 5, 10; 
```
## String manipulation  

## Operators  
#### [Arithmetic Operators](lua-operators#arithmetic-operators)
`+, -, *, /, %, ^`
#### [Relational Operators](lua-operators#relational-operators)
`==, ~=, >, <, >=, <=`
#### [Logical Operators](lua-operators#logical-operators)
`'and', 'or', 'not'`
#### [Misc Operators](lua-operators#misc-operators)
`.. #`
#### [Operators Precedence in Lua](lua-operators#operators-precedence-in-lua)
Left -> Right : `*, /, %, +, -, <, >, <=, >=, ==, ~=, ==, ~=, 'and', 'or'`  
Right -> Left : `'not', #, -, ..`

## Syntax  

## Data Structures
* Tables
* Iterators
* Arrays
* Strings

## Data Types
| # |   Type   | Description                                                                                                                                                      |
|:-:|:--------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 |    nil   | Used to differentiate the value from <br>having some data or no(nil) data                                                                                        |
| 2 |  boolean | Includes true and false as values. <br>Generally used for condition checking.                                                                                    |
| 3 |  number  | Represents real numbers.<br>ie: Double Precision Floating Point                                                                                                  |
| 4 |  string  | Represents array of characters                                                                                                                                   |
| 5 | function | Represents a method that is written <br>in C or Lua.                                                                                                             |
| 6 | userdata | Represents arbitrary C data.                                                                                                                                     |
| 7 |  thread  | Represents independent threads of <br>execution and it is used to implement <br>coroutines.                                                                      |
| 8 |   table  | Represent ordinary arrays, symbol tables, <br>sets, records, graphs, trees, etc., <br>and implements associative arrays. <br>It can hold any value (except nil). |

**Check Type**  
```lua
print(type("What is my type"))   --> string
t = 10

print(type(5.8*t))               --> number
print(type(true))                --> boolean
print(type(print))               --> function
print(type(nil))                 --> nil
print(type(type(ABC)))           --> string
```

#### Sources
1. [Tutorials Point](https://www.tutorialspoint.com/lua)  
