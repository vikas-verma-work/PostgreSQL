```
To add, update and delete column we have ALTER

to add column
ALTER TABLE table_name ADD colum_name datatype;

for eg.
ALTER TABLE cars ADD color VARCHAR(255);

to update column datatype
ALTER TABLE table_name ALTER COLUMN column_name TYPE datatype;

for eg.
ALTER TABLE cars ALTER COLUMN color TYPE VARCHAR(4);

Rename column name
ALTER TABLE table_name RENAME COLUMN column_old_name TO column_new_name;
ALTER TABLE cars RENAME COLUMN color TO shade;

Delete column
ALTER TABLE table_name DROP COLUMN column_name;

for eg.
ALTER TABLE cars DROP COLUMN color;

```
