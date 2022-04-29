This chapter narrates the decisions I have made concerning the design of the application.

## Why is the project in English?
Everyone should be able to understand this project, so I have done the entire project in English for convenience and to follow conventions.

## Why a Postgres database?
I have used Oracle and MySQL and I wanted to try a new database. I really liked it!

## Why an ORM (Object Relational Mapping), and not JDBC?
S-e-c-u-r-i-t-y.
It's a pity that the first option that always comes in Google is to use a JDBC driver to access to a database with Java, but that is not secure at all. I used JPA, an ORM for Java to mostly prevent SQL injections.

## Why Java 16?
I have used Java 7 and a little bit of 8 at work but I really wanted to try a newer Java version.

## Why Swagger and Postman?
I use these tools at work and I think they are very useful and powerful in what they do.