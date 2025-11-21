Any meaningful information is data. 

Any place where data is stored is a database. Maximum of them are unstructured database. 

If the data is in row and column format then its a structured database. 

d is data. db is database. ms is management system. 

With a dbms we can't form relation between multiple database. 

So there came the concept of rdbms. 

Any application that follows 12 rules of cords can be called a rdbms. 

We use database for transaction like entering some values, retrieving some values. 

Each column is called field, each row is called record. 

Transactions can only be done through SQL. 

All transaction follows property of ACID :- 

A :- Atomicity:- Any transaction that begins must begin. In between if its interrupted is not a transaction. 

C :-  Consistency :- The volume of data before the transaction and after the transaction is the same. 

I :- Isolation:- All transactions are Isolated to each other. 

D :- Durability :- When I saved data into the database it will remain the same unless someone changes it. 

If the database is in server we can use a tool called SQL+ to connect to that database. To interact with the database we will use SQL. 

SQL :-  5 types

DDL : Data Definition Language 
DML : Data Manipulation Language 
DCL : Data Control Language
TCL : Transaction Control Language
DQL : Data Query Language


DDL               DML          DCL          TCL           DQL
Create          Insert        Grant     Commit  Select
Alter              Update     Revoke  Rollback
Drop              Delete
Truncate 

In a linux system there is a system directory etc. Inside there is a file oratab which contains information about databases. 
