# Expressions

The definition of expression is simple : It's returns the value
It is also board covering the different types like string,numeric,and Boolean

In fact everything following the clause like (select,from,where) is an expression 

`SELECT (FIRSTNAME + ‘ ‘ + LASTNAME)`

`FROM ADDRESSBOOK;`

the phrase (FIRSTNAME + ‘ ‘ + LASTNAME) is an expression, returning the complete name
from ADDRESSBOOK.

A useful addition to this query would be
WHERE NAME = ‘BROWN’
which is more interesting. It contains the condition `NAME = BROWN` , which is an
example of a Boolean expression (NAME = ‘BROWN’ will be either true or false depending
upon the condition =).

# Conditions

If you want find a particular item or group items in your database.
We need one or more conditions.

If your problem was to find everyone in your organization who worked more than 100 hours
last month, you could type

`NUMBEROFHOURS > 100`

_In their most common form they are composed_
_of a variable, a constant, and a comparison operator._

**In the first example the variable is**
**NAME, the constant is ‘BROWN’, and the comparison operator is =. In the second example**
**the variable is NUMBEROFHOURS, the constant is 100, and the comparison operator is**

## WHERE Clause

The syntax of the WHERE clause is

`WHERE <SEARCH CONDITION>`

# Operators

_Operators are what you use inside the condition of an expression to articulate exactly what_
_you want out of the database._

Operators fall into roughly six groups: 
`arithmetic, `
`comparison,`
`character, `
`logical, `
`set, `
`miscellaneous.`

## Arithmetic Operators
The arithmetic operators are `plus (+)`, `minus (–)`,`divide (/)`, `multiply (*)`, and `modulo (%)`.

**The first four are self-explanatory.** _The last one, modulo, returns the integer remainder of a_
_division_

For example:

5 % 2 = 1

6 % 2 = 0

## The modulo operator does not work with data types that have decimals, like real or number

If you place several of these arithmetic operators in an expression without any parentheses,
they are resolved in this order:

` multiplication -> division -> modulo -> addition -> subtraction.`

## Comparison Operators
Comparison operators returns the 3 values

`TRUE,FALSE,Unknown.`

**What is Unknown?**

_To understand the Unknown ,need to know the concept of the NULL._

In database terms, NULL is the absence of data in a field. It does not mean a column has a zero or a blank in it.

A zero or a blank is a value.

_NULL means nothing is in that field_
**If you make a comparison like Field = 9, and Field is NULL, the comparison will come back Unknown.**

**most flavors of SQL change Unknown to FALSE and **
**provide a special operator IS NULL to test for a NULL condition.**

