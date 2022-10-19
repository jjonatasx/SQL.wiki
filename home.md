# # ## # # Wiki SQL

Syntax: CREATE DATABASE `databasename;`

Exemplo: CREATE DATABASE `testDB;`

Syntax: DROP DATABASE `databasename;`

Exemplo: DROP DATABASE `testDB;`

Syntax: CREATE TABLE

`table_name (`
    `column1 datatype,`
    `column2 datatype,`
    `column3 datatype,`
   `....`
`);`

Exemplo: CREATE TABLE

`Persons (`
    `PersonID int,`
    `LastName varchar(255),`
    `FirstName varchar(255),`
    `Address varchar(255),`
    `City varchar(255)`
`);`

Syntax: DROP TABLE `table_name;`

Exemplo: DROP TABLE `Shippers;`

Syntax: INSERT INTO `table_name (column1, column2, column3, ...)`

Syntax: VALUES `(value1, value2, value3, ...)`

Syntax: INSERT INTO `table_name`

Syntax: VALUES `(value1, value2, value3, ...);`

Exemplo: INSERT INTO `Customers (CustomerName, ContactName, Address, City, PostalCode, Country)`

Exemplo: VALUES `('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');`

Syntax: SELECT `column1, column2, ...`

Syntax: FROM `table_name;`

 Syntax: SELECT * FROM `table_name;`

Exemplo: SELECT `CustomerName, City` FROM `Customers;`

Exemplo: SELECT `*` FROM `Customers;`

Syntax: SELECT `column1, column2, ...`

Syntax: FROM `table_name`

Syntax: ORDER BY `column1, column2, ... ASC|DESC;`

Exemplo: SELECT `*` FROM `Customers`

Exemplo: ORDER BY `Country;`