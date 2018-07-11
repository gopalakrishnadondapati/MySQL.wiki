To utilize the full power of RDBMS,need to communicate with it.

The communication something like .

_“Show me all the left-handed, brown-eyed, bean counters who_
_have worked for this company for at least 10 years.”_

We need a conventional way to getting data from RDBMS.

We gain this vital link through SQL's middle name--- _Query_

A sql query is not necessarily a question to the Database. It can be command to do one of following.


1. Build or delete a table
2. Insert, modify, or delete rows or fields
3. Search several tables for specific information and return the results in a specific order
4. Modify security information


**## General Rules of Syntax**

`SELECT NAME, STARTTERM, ENDTERM`

`FROM PRESIDENTS`

`WHERE NAME = ‘LINCOLN’;`


           
     
***

`select name, startterm, endterm`

`from presidents`

`where name = ‘LINCOLN’;`


***

Observe that except _LINCOLN_ Everything in capital and small.

Everything is Works.But being wrote the query in capital is much readable.

And also important to keep (;) to end of query. This tells the command line SQL program query is complete.

_**SELECT FROM WHERE**_

The above 3 are most usually using keywords.

`SQL> select * from table;`

The asterisk (*) tells the database to return all the columns associated with the given table
described in the FROM clause

## Changing the Order of the Columns

`SQL> SELECT payee, remarks, amount, check# from checks;`

Here using the (,) to seperate the column names.

## Selecting Individual Columns

Suppose want interested only single column than.

`SQL> SELECT CHECK#, amount from checks;`

## Queries with Distinction

`SQL> select DISTINCT amount from checks;`

Here _DISTINCT_ keyword shows the single instance of the duplicated data.


`_**SQL is also used from within a programming language. Embedded SQL is normally**_`
`_**a language extension, most commonly seen in COBOL, where SQL is**_`
`_**written inside of and compiled with the program. Microsoft has created an entire**_`
`_**Application Programming Interface (API) that enables the programmer to use SQL**_`
`_**from inside Visual Basic, C, or C++.**_`

