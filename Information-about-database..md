The database at this project is pretty simple and has four tables: users, user_roles, comments, and notes. 
Users table has many fields to store our users information. Notes is a table generally contain a link to the users table, header, and body. 
For the project we use MySQL and for testing, we use in-memory H2.
//TODO add diagram for it

There is a database setup file:
[setup](https://github.com/evgeniykiprenko/enotes/blob/master/dbSetUp.sql)