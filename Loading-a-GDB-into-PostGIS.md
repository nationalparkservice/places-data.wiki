A number of times we have received geodatabases from parks too large for QGIS to handle, causing it to crash. One workaround for this is to load the `.gdb` into PostGIS and export individual shapefiles per feature type from there.

**In Terminal:**

- Create a database with PostGIS extension:
```
createdb db_name
psql -d db_name -c "create extension postgis;"
```

- Load the `.gdb`
```
ogr2ogr -f "PostgreSQL" PG:"dbname=db_name user=user_name" geodatabase_name.gdb
```

- View the tables in the database
```
psql -d db_name -c "\dt"
```

- Export relevant tables (typically organized by feature type)
```
pgsql2shp -f name_of_export.shp -k db_name "select * from table_name;"
```
*Note: "-k" in this function preserves identifier case type*
