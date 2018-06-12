# Welcome to the difference-between-mysql-and-sqlite wiki!
[Introduction to Mysql](https://www.javatpoint.com/mysql-tutorial)
MySQL is world's most popular open source relational database management system (RDBMS). It provides secure and effective way to manage your database applications. 
MySQL is developed and supported by Oracle. It is an important component of web application software stack known as LAMP (Linux, Apache, MySQL, PHP/Perl/Python).


## Some advantages of MySQL are as follows:
o	Open source –MySQL comes under open source license. So, it is free to use.
o	Cross-platform – It is compatible to run ondifferent operating systems.
o	Easy to use – It consists of simple and robust pre-defined commands.
o	Support Unicode – It supports Unicode standard to express world's most languages.
o	Cache query – It stores the cache data to serve future requests faster.


## Some disadvantages of MySQL are as follows:
o	Degradation of performance – The performance of MySQL degrades when it deals with large size data.
o	Stability issue – Still, MySQL is not capable to handle certain functions such as transactions and auditing.
o	Hard to scale – It faces problem to handle lot of operations simultaneously. 
Applications of MySQL


## Some applications that uses MySQL are as follows:
o	Joomla
o	YouTube
o	Google
o	Facebook
o	Twitter

## [Introduction to SQLite](https://www.javatpoint.com/sqlite-tutorial)
SQLite is a reliable and fully featured, SQL database engine. It is a light weight relational database management system in terms of setup and required resource.
It is an embedded database software that stores local/client in application software. Unlike other databases, SQLite doesn't require any configuration. Thus, it is a zero-configured database. 

## Advantages of SQLite
o	Serverless - It doesn't required server to access the database files.
o	Common table expression - SQLite supports common table expression that represents temporary named result set. 
o	Portable - It's applications can be used in all operating systems.
o	Light weight - It is light weight database, so it can be used easily with various devices.
o	Public Domain - The source code of SQLite is in public domain that puts down the claim of any copyright.

## Disadvantages of SQLite are as follow:
o	Limited access of database – In most cases, the size of database is restricted up to 2 GB.
o	Unsupportive for Multi-user application – The performance of SQLite degrades when same database is accessed by multiple clients simultaneously.  


## Some applications that uses SQLite are as follows:
o	Adobe
o	Apple
o	Bosch
o	McAfee
o	Skype

## Difference between MySQL and SQLite
## MySQL	
* MySQL is developed by David Axmark in 1995.
* It is a normal database.
* It is written in C and C++ language.
* It is a client-server database engine.
* It contains standalone processes with which application program communicates. 
* In MySQL, multiple clients can access the same database easily.
* It is less reliable as it cannot handle certain functions like auditing and transactions.
* It has separate server process.
* It uses triggers that maintain the integrity of information on database.

## SQLite
SQLite is developed by D. Richard Hipp in 2000.
It is a single file-based database.
It is written in C language.
It is not a client-server database engine.
It doesn't contain any standalone processes.
The performance of SQLite degrades if multiple clients access the same database.
It is more reliable than MySQL.
It does not have separate server process. Thus, it is server less.
It doesn't use any triggers.

