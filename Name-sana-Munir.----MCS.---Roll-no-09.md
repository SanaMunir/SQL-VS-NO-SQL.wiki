# Data Types#

##(i) Numeric datatypes##

(1) INT

(2) TINYINT

(3) SMALLINT

(4) MEDIUMINT

(5) BIGIN

(6) FLOAT  (M.D)

(7) DOUBLE (M.D)

(8) DECIMAL (M.D)

##(ii) Date and time types##
(1) DATA

(2) DATETIME

(3) TIMESTAMP

(4) TIME

(5) YEAR (M.D)
 
##(iii) String types##

(1) CHAR (M)

(2) VARCHAR (M)

(3) BLOB OR TEXT

(4) TINYBLOB or TINYIEXT

(5) MEDIUMBL or MEDIUMTEXT

(6) LONGBLOB or LONGTEXT

(7) ENUM

#DDL#

DDL stands for data definition language. DDL is a computer language that is used to define data structure. It has predefined syntax for defining data structure.ln database management system (DBMS), it is used to specify a database scheme as a set of definition. in SQL, the data definition language allows you to creat, alter and destroy database objects.The DBA and database designer use DDL to defined the conceptual and internal schemas.


#DML#

DML stands for data manipulation language. It is used to manipulate data base. In data manipulation, data is retrived, inserted, updated, and deleted from the database.For example, with SQL, it would be instruction such as insert, update, delete.

#DML VS DDL#

(1) Data manipulation language is used to manipulate the data. Data definition language is a computer language used to define data structure.

(2) Data manipulation language is used by computer programs to manipulate data in a database that is, insert, delete and update this data in the database. DLD was used within the scheme of the database in order to describe the record, fields, and 'sets' that made up the user data model.

(3) The most popular form of DML is the structured query language. this is a language used for database and is designed specifically for managing data in relational database management system. The DDL is used mainly to creat that is to make a new database, table, index or stored query. A CREATE statement in SQL literally creates an object inside any RDBMS.

(4) DML is a  computer language used by computer programs to manipulate data in a database. DDL is a computer language used specifically to define data structure.


# CHAR vs VARCHAR

(1) CHAR used to store character string value of fixed length. VARCHAR used to store variable length alphanumeric data.

(2) CHAR has maximum no of character the data type can hold is 255 character. VARCHAR has maximum this data type can hold is up to pre_MySQL 5.0.3 :: 255 characters shared for row.

(3) CHAR faster then VARCHAR. VARCHAR slower then CHAR.

(4) CHAR use static memory allocation. VARCHAR use dynamic memory allocation.                            