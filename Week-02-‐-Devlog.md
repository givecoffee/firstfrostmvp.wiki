## Building the Schema

For demonstration purposes, I will be creating scratch tables that allow me to showcase results without it affecting the main FirstFrost tables. This week, we will be evolving the basic schema and doing some DDL cleanup without interfering with the main tables. I will include a demo of altering data with the scratch tables.

Creating scratch table:

```
CREATE TABLE scratch_demo (
  id    SERIAL PRIMARY KEY,
  name  TEXT
);

INSERT INTO scratch_demo (name)
VALUES ('tomato'), ('basil'), ('pepper');

SELECT * FROM scratch_demo;
```

Again, we will be running without RLS on so that we can configure that in later stages. After the table has been created, there are 3 rows returned - (ID:1, tomato), (ID:2, basil), and (ID:3, pepper).
We can alter the table to add on an additional column for the planted_date:

```
ALTER TABLE scratch_demo
ADD COLUMN planted_date DATE;

SELECT * FROM scratch_demo;
```

After confirming the column has been added to the scratch table (and hopefully not the others), we can "flush" the data or TRUNCATE so that the data is gone but the structure is still intact. Could use all kinds of metaphors like filing cabinets, or even toilets, but you get the picture. 

```
TRUNCATE TABLE scratch_demo;

SELECT * FROM scratch_demo;
```

We do get a warning that it can be a destructive query, since we are in deleting data in some form. However, the benefit of truncating is that we can just reuse the schema's structure but add new data. However, if we wanted to drop the table entirely, especially for demonstrative purposes, we would want to run this query:

```
DROP TABLE scratch_demo;

SELECT * FROM scratch_demo;
```

This gives an error because the second line is selecting from scratch_demo, which was JUST dropped in the line prior. DROP removed the table entirely, and all the data with it. 0 Rows returned. 

### Issues Worked On:

- https://github.com/givecoffee/firstfrostmvp/issues/4
- https://github.com/givecoffee/firstfrostmvp/issues/5

### Branches: 

- https://github.com/givecoffee/firstfrostmvp/tree/schema%2F4-evolution-demo
- https://github.com/givecoffee/firstfrostmvp/tree/5-seed-test-data

### Pull Requests:

- https://github.com/givecoffee/firstfrostmvp/pull/20
-  https://github.com/givecoffee/firstfrostmvp/pull/21
  
### Notes:

- TRUNCATE cleared the data, DROP removed the table entirely.
- The error code 42P01 is PostgreSQL saying there is a missing relation. 


### Verification/Screenshots: 

![Error 42P01](https://github.com/givecoffee/firstfrostmvp/blob/main/docs/ss/drop-table-error.png?raw=true)