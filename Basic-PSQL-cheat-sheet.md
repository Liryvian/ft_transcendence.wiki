### Grab top ten entries from table_name:
``` SQL
SELECT * FROM "table_name" LIMIT 10;
```

### Insert multiple values into table_name:
``` SQL
INSERT INTO "table_name"(column_1, column_2, ....)

VALUES

    ('col1_val, col2_val, ...'),

    ('col1_val, col2_val, ...'),

    ('col1_val, col2_val, ...'),

    ('col1_val, col2_val, ...'),
```


### Delete rows from a primary column to which a child table contains a foreign key
### Delete first from the child table and then from the parent table
``` SQL
DELETE FROM "child_table" WHERE "f_key_column"='val';
DELETE FROM "parent_table" WHERE "primary_key_column"='same_val_as_above';
```
