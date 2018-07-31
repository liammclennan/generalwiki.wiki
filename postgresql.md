Create a read-only logon user
----------------------------

```
-- Create a group
CREATE ROLE readaccess;

-- Grant access to existing tables
grant connect on database sixtyclub to readaccess;
GRANT USAGE ON SCHEMA public TO readaccess;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readaccess;

-- Grant access to future tables
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO readaccess;

GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO readaccess;

-- Create a final user with password
CREATE USER club_reader WITH PASSWORD '????????';
GRANT readaccess TO club_reader;
```








Creating a table for postgres.doc. 

    create table "person" ( 
        id uuid NOT NULL PRIMARY KEY,
        data json NOT NULL 
    );


Postgres uses "" to escape identifiers. e.g.

    create table "user"

Escaped identifier become case sensitive.