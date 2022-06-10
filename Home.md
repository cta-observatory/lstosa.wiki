Welcome to the lstosa wiki!

## How to access processing information in the osa database.

```
sqlite3 /path/to/osa.db
```

### To see the columns of processing table:
```
sqlite> .schema processing
CREATE TABLE processing`
            `(telescope, date, prod_id, start, end, is_finished);
```

### Content of the `processing` table
```
sqlite> select * from processing;
LST1|2022-06-05|v0.9|2022-06-09 19:58:03.124332|2022-06-09 21:10:10.637506|1
```