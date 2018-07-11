Welcome to the MySQL wiki!

1. Numeric Type:

M display the Maximum display width for integer type is 255.

**ZeroFill** ---->Select a column with _zerofill_ pads ,it display the value of the field with zeros up to width specified in the column field 


Example :

[Example of Zerofill](https://stackoverflow.com/questions/5256469/what-is-the-benefit-of-zerofill-in-mysql)

If specifies the zerofill to a numeric column Mysql automatically addds UNSIGNED attribute to the column.

**UNSIGNED** ---> Unsigned type can be used to permit only non negative numbers in a column or when you need a larger upper numeric range for the column
 
[UNSIGNED](https://stackoverflow.com/questions/3895692/what-does-unsigned-in-mysql-mean-and-when-to-use-it)

Numeric data types that permit the _UNSIGNED_ attribute also permit _SIGNED_ .

**SERIAL** is an alias for _BIGINT UNSIGNED NOT NULL AUTO_INCREMENT UNIQUE_ .

**SERIAL**  DEFAULT VALUE in the definition of an integer column is an alias for _NOT NULL AUTO_INCREMENT UNIQUE_ .

**Bit-Value Type - BIT:**

Is used to store the Bit values. M can range from 1 to 64
If assign a value to the BIT(M) column has less than M bits long,the value is padded on the left with zero's

Example:

Assign a value to b--'101'to a BIT(6)column,in effect the same as assigning b--'000101'

TINYINT(M):

Very small integer The signed range -128 to 127. The Unsigned range 0 to 255.

BOOL/BOOLEAN :

these types are synonyms for TINYINT(1)

0--->False
Non zero values --->True.

Example:

`select if(0,'true','false');`


`| false                  |`


`select if(1,'true','false');`


`| true                  |`


`select if(2,'true','false');`


`| true                  |`

However, the values TRUE and FALSE are merely aliases for 1 and 0, respectively, as shown here:

`SELECT IF(0 = FALSE, 'true', 'false');`

`| true                  |`

`SELECT IF(1 = TRUE, 'true', 'false');`

`| true                  |`


`SELECT IF(2 = TRUE, 'true', 'false');`

`| false                 |`


`SELECT IF(2 = FALSE, 'true', 'false');`

`| false                 |`

**SmallINT** :

A small integer. The signed range is -32768 to 32767. The unsigned range is 0 to 65535.

**MediumINT** :

A medium-sized integer. The signed range is -8388608 to 8388607. The unsigned range is 0 to 16777215.

**INT** :

A normal-size integer. The signed range is -2147483648 to 2147483647. The unsigned range is 0 to 4294967295.

**INTEGER** --- a type of synonym of INT.

