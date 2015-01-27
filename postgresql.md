Creating a table for postgres.doc. 

    create table "person" ( 
        id uuid NOT NULL PRIMARY KEY,
        data json NOT NULL 
    );


Postgres uses "" to escape identifiers. e.g.

    create table "user"

Escaped identifier become case sensitive.