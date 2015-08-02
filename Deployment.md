Database

On Amazon RDS instance:

CREATE USER devel WITH PASSWORD 'sealion' CREATEDB;
GRANT devel to dogapp;

Repeat for each of the three users.