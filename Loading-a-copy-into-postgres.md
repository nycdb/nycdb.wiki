**Step 1** Download the database dump file

Find the latest link on [nycdb's readme](https://github.com/nycdb/nycdb/blob/master/README.md) and download it with any program you like. For instance:

``` sh
curl -L -O "https://nycdb.info/sql/nyc-db-2019-11-15.sql.bz2"
```
The file is about 3gb compressed and over 25gb uncompressed.

**Setup 2** Load the copy into postgres


``` sh
bzcat nyc-db-2019-11-15.sql.bz2 | psql -d database-name
```

You may have to iunclude other options to the `psql` command such as host or username depending on your database setup. The above command assumes that the database already exists.