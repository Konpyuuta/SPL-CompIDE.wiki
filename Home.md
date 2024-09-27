Welcome to the SPLCompiler wiki!
# The Programming Language SPL'

SPL' is a simple procedural programming Language that was utilized for a M. Sc. course in Compiler Construction at the University of Bern for teaching purposes. The following Wiki contains an explanation of SPL's structure.

## Keywords:
1. `var`: Keyword for the initialization of a variable.
2. `and`: Keyword for logical ∧-Operator.
3. `or`: Keyword for logical ∨-Operator.
4. `if`: Keyword for a conditional if-statement.
5. `else`: Keyword for Else-statement.
6. `true`: Keyword for boolean value true.
7. `false`: Keyword for boolean value false.
8. `while`: Keyword for initializing a while-loop.
9. `print`: Keyword for a print-statement.


## Initialization of a variable:

`var a = 36;`: Initialization of an Integer.

`var b = 16.5;`: Initialization of a Double.

`var c = "Hello World!"`: Initialization of a String.


### Assignment of variables

`a = a + 2*b;`: A new assignment to a variable.

## Operators

1. `+`: Used for addition.
2. `-`: Used for substraction.
3. `*`: Used for multiplication.
4. `/`: Used for division.
5. `()`: Used for grouping operations. For example: `var d = (13 + 8)*3`

### Comparison Operators
1. `<`: Smaller than.
2. `>`: Greater than.
3. `<=`: Smaller or equal than.
4. `>=`: Greater or equal than.

## Control structures

### If-Statement:
~~~ 
if (condition) {
...
} else {
}
~~~ 

### While-statement
~~~ 
while (condition) {
...
}
~~~ 

## Comments

Comments can be denoted as line commands as in the following example:

`// Some comment`

## Example program for calculating the first 5 Fibonacci-numbers:

~~~ 
// Print the first n Fibonacci numbers

// Amount of fibonacci numbers to calculate
var n = 5;

// Here we go
var a = 0;
var b = 1;

var i = 1;
while ( i <= n ) {
print a ;
var next = a + b ;
a = b ;
b = next ;
i = i + 1;
}
~~~ 